# Database Data Cleanup and Imports

This is exercise 4 of my database crash course. Exercises 1 to 3 are in [Database Backups, Schema Design and Row Level Security](Database%20Backups%2C%20Schema%20Design%20and%20Row%20Level%20Security.md). I did this one on Dec 27, 2026.

A lot of freelance posts boil down to "here's my messy spreadsheet, get it into the database". The pattern I practiced: load the raw file into a staging table where every column is text, clean it with SQL (Structured Query Language), then copy it into the real tables. The real tables are the four I designed in exercise 2: customers, products, orders and order_items.

**Stack:** Supabase (hosted practice project), psql from the PostgreSQL 17 command line tools, Windows PowerShell

## The messy file

The sample is a 7-row orders CSV (Comma-Separated Values) file with made-up customers. I left every problem in it on purpose back in exercise 2:

- one order row repeated
- one date written as 12/02/2026 while the rest are 2026-12-01
- phone numbers in three styles: `0917 000 0001`, `09170000001` and `+63 918 000 0002`
- a customer name in lowercase with a trailing space
- a product name in lowercase
- one blank price and one blank phone

Once cleaned it should come out as 3 customers, 3 products, 5 orders and 6 order lines.

## Staging and loading

The staging table takes everything as text, so no messy row can fail the load:

```sql
create table public.staging_orders (
  order_no text, order_date text, customer_name text, customer_phone text,
  item text, qty text, unit_price text
);
```

Then I loaded the file from my laptop with psql's `\copy`. It reads the file on my side and sends it over the connection, so the server never needs access to my folders.

```powershell
psql "$env:PRACTICE_DB" -c "\copy public.staging_orders from 'orders.csv' with (format csv, header true)"
```

It printed `COPY 7`. That took a few tries, which are under What broke.

## Cleaning in a view

I did the cleanup in a view so the raw rows stay exactly as they came. If a number looks wrong later, I can always go back and compare.

```sql
create view public.clean_orders as
select distinct
  order_no::int as order_no,
  case when order_date ~ '^\d{4}-' then order_date::date
       else to_date(order_date, 'MM/DD/YYYY') end as ordered_on,
  initcap(trim(customer_name)) as customer_name,
  nullif(regexp_replace(regexp_replace(customer_phone, '\D', '', 'g'), '^63', '0'), '') as phone,
  initcap(trim(item)) as item,
  qty::int as qty,
  nullif(unit_price, '')::numeric as unit_price
from public.staging_orders;
```

Here's what each line fixes:

- `select distinct` drops the repeated row, so 7 rows become 6.
- The `case` reads both date formats into real dates.
- `initcap(trim(...))` evens out capitals and strips stray spaces, so the lowercase name and the proper one become one customer.
- The phone line strips everything that isn't a digit, then swaps a leading 63 for 0. All three styles end up as 11 digits starting with 09.
- `nullif(..., '')` turns blanks into real nulls instead of empty strings.

## Into the real tables

Order matters because of the foreign keys. Customers and products go in first, then orders, then order lines:

```sql
insert into public.customers (name, phone)
select customer_name, max(phone) from public.clean_orders group by customer_name;

insert into public.products (name, unit_price)
select item, max(unit_price) from public.clean_orders group by item;

insert into public.orders (order_no, customer_id, ordered_on)
select distinct c.order_no, cu.id, c.ordered_on
from public.clean_orders c join public.customers cu on cu.name = c.customer_name;

insert into public.order_items (order_id, product_id, qty, unit_price)
select o.id, p.id, c.qty, coalesce(c.unit_price, p.unit_price)
from public.clean_orders c
join public.orders o using (order_no)
join public.products p on p.name = c.item;
```

`max(phone)` picks the customer's one real phone over the blank. `coalesce` fills the blank price from the product's price, which is 90.

## Checking it

One query checks every count and the money:

```sql
select (select count(*) from public.staging_orders) as raw_rows,
       (select count(*) from public.clean_orders) as clean_rows,
       (select count(*) from public.customers) as customers,
       (select count(*) from public.products) as products,
       (select count(*) from public.orders) as orders,
       (select count(*) from public.order_items) as order_lines,
       (select sum(qty * unit_price) from public.order_items) as grand_total;
```

I got 7 raw rows, 6 clean rows, 3 customers, 3 products, 5 orders, 6 order lines and a total of 2,340.00. Every number matched what I expected before I started, so nothing was lost or counted twice.

On a client job I'd hand over a list of every change the cleanup made. For this file that's two lines: the repeated row was dropped, and the missing price was filled from 90.

Last, I dropped the view and the staging table. They aren't part of my migration files, and a finished database shouldn't keep raw import leftovers around.

```sql
drop view public.clean_orders;
drop table public.staging_orders;
```

## What broke

**psql went to localhost.** My first `\copy` failed with "connection to server at localhost, port 5432 failed: Connection refused". I'd opened a new PowerShell window and PRACTICE_DB wasn't set in it. psql got an empty connection string and fell back to a database on my own laptop, which doesn't exist. Nothing loaded and nothing broke.

**Setting it every window got old.** I saved the connection string as a Windows user environment variable instead, so every new window has it:

```powershell
[Environment]::SetEnvironmentVariable("PRACTICE_DB", "postgresql://postgres.<project-ref>:<password>@<pooler-host>:5432/postgres", "User")
```

It only shows up in windows opened after you run it. I only do this for the practice project, never for a live database.

**Password authentication failed.** This time psql reached Supabase, but the password in the saved string didn't match. To check the string without printing the password, I masked it:

```powershell
$env:PRACTICE_DB -replace ':[^:@/]+@', ':****@'
```

The shape was right, so the password itself was wrong. Nothing else uses the practice password, so I reset it in the dashboard to letters and numbers only. Symbols like @ or # break connection strings. Then I saved the string again with the new password, opened a fresh window, and the `\copy` printed `COPY 7`.

Exercise 5, indexes and slow queries, is in [Database Indexes and Slow Queries](Database%20Indexes%20and%20Slow%20Queries.md).
