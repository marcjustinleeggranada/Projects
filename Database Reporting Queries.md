# Database Reporting Queries

This is exercise 6 of my database crash course. Exercise 5 is in [Database Indexes and Slow Queries](Database%20Indexes%20and%20Slow%20Queries.md). I did this one on Dec 27, 2026.

Report jobs ask for the numbers a shop owner actually reads: sales per day, top products, a running total and repeat customers. Most of those need `group by`. The rest need a window function, which works like a total but keeps every row in the output instead of collapsing them. I ran everything on the four shop tables I cleaned and loaded in exercise 4.

**Stack:** Supabase (hosted practice project), the Supabase SQL editor

## Doing it by hand first

Before writing any SQL (Structured Query Language), I worked out sales per day by hand from the original orders CSV (Comma-Separated Values) file. I counted the repeated order once and used 90 for the missing price, same as the cleanup did. That way I knew the right answer before any query handed me one.

- Dec 1: 2 Ube Cookie Boxes at 350 plus 1 Ensaymada at 120 is 820.
- Dec 2: 1 Ube Cookie Box at 350 plus 6 Ensaymada at 120 is 1,070.
- Dec 3: 3 Choco Crinkles plus 2 more, all at 90, is 450.

That adds up to 2,340, the same grand total exercise 4 ended on.

## Sales per day

```sql
select o.ordered_on, sum(oi.qty * oi.unit_price) as revenue
from public.orders o join public.order_items oi on oi.order_id = o.id
group by o.ordered_on order by o.ordered_on;
```

820, 1,070 and 450. It matched my hand count.

## Top products and their share

```sql
select p.name, sum(oi.qty * oi.unit_price) as revenue,
  round(100 * sum(oi.qty * oi.unit_price) / sum(sum(oi.qty * oi.unit_price)) over (), 1) as pct
from public.order_items oi join public.products p on p.id = oi.product_id
group by p.name order by revenue desc;
```

The `sum(sum(...)) over ()` part looked wrong to me at first. The inner sum is each product's revenue from the group by. The outer one, with `over ()`, adds those up across every row of the result without collapsing them. So each row can divide its own revenue by the grand total.

| Product | Revenue | Share |
| --- | --- | --- |
| Ube Cookie Box | 1,050 | 44.9% |
| Ensaymada | 840 | 35.9% |
| Choco Crinkles | 450 | 19.2% |

## Running total by day

```sql
select ordered_on, revenue, sum(revenue) over (order by ordered_on) as running_total
from (
  select o.ordered_on, sum(oi.qty * oi.unit_price) as revenue
  from public.orders o join public.order_items oi on oi.order_id = o.id
  group by o.ordered_on
) d;
```

The inner query is the daily report from before. `sum(...) over (order by ordered_on)` adds each day onto the ones before it, so the running total went 820, 1,890, 2,340.

## Repeat customers

```sql
select c.name, count(*) as orders, min(o.ordered_on) as first_order
from public.customers c join public.orders o on o.customer_id = c.id
group by c.name having count(*) > 1;
```

`having` filters after the grouping, which `where` can't do. Two of the three made-up customers came back with 2 orders each. One first ordered on Dec 1 and the other on Dec 3.

## By month

The most common ask from clients is monthly, not daily:

```sql
select date_trunc('month', o.ordered_on)::date as month, sum(oi.qty * oi.unit_price) as revenue
from public.orders o join public.order_items oi on oi.order_id = o.id
group by 1 order by 1;
```

All the sample orders are from December 2026, so it came back as one row with 2,340.00.

## Saving the daily report as a view

A dashboard or a spreadsheet can read a view like a table, so the owner never has to touch the SQL:

```sql
create view public.daily_sales with (security_invoker = true) as
select o.ordered_on, sum(oi.qty * oi.unit_price) as revenue
from public.orders o join public.order_items oi on oi.order_id = o.id
group by o.ordered_on;
```

`select * from public.daily_sales order by ordered_on;` gave the same three days as the first query.

`security_invoker = true` is the part I'd point out to a client. By default, a view in Postgres reads data as its owner, so it skips the RLS (Row Level Security) rules of whoever is reading it. Supabase's Security Advisor flags views like that. With security invoker on, the view follows the reader's own rules.

## What's left

The course has a stretch step: run the same four reports on my capstone POS (Point of Sale) project's real sales data, where things like cancelled sales or refunds would show up. That project is paused right now to free a slot on the Supabase Free plan, so the stretch waits until I restore it.

Nothing broke this time, and every result matched what I'd worked out. I'll take that after exercise 4.

Exercise 7, moving a database from MySQL to PostgreSQL, is in [Database Migration from MySQL to PostgreSQL](Database%20Migration%20from%20MySQL%20to%20PostgreSQL.md).
