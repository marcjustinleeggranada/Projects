# Database Backups, Schema Design and Row Level Security

I'm moving into freelance database work, so I put together a crash course around what clients actually post: "back up my database", "turn my spreadsheet into a real database" and "make sure users can't see each other's data". These are the first three exercises. I did them on Dec 26 and 27, 2026, on my Windows laptop.

Everything ran in a hosted Supabase project I made just for practice. Running Supabase locally needs Docker and about a dozen containers, and my laptop has 7.7 GB of RAM (Random Access Memory), so I skipped that. The Free plan allows two active projects, so I paused my capstone POS (Point of Sale) project to free a slot. Supabase keeps a paused project restorable for 90 days.

**Stack:** PostgreSQL 17 command line tools (pg_dump, pg_restore), Supabase on the Free plan, Supabase CLI (Command Line Interface) 3.8.0, MySQL Server 8.4 and MySQL Workbench, Node.js 24 with supabase-js, Windows PowerShell

## Exercise 1: back up and restore

The goal was to back up a real database, restore it somewhere else, prove nothing was lost and clean up after. I used the database behind my [Home Bakery Ordering Site](Home%20Bakery%20Ordering%20Site.md). The Supabase Free plan has no automatic backups, so this was also the shop's first copy outside Supabase.

pg_dump only reads, so the live shop kept running the whole time:

```powershell
pg_dump "$env:BAKERY_DB" --schema=public --no-owner --no-privileges --format=custom --file=bakery-backup.dump
pg_restore --no-owner --no-privileges --dbname="$env:PRACTICE_DB" bakery-backup.dump
```

Both connection strings live in environment variables, so no password sits in a command or a script. The bakery one was set for that PowerShell window only.

The backup came out at about 11 KB. Checking it took more thought than making it. The shop stores all its products and orders in one JSON (JavaScript Object Notation) row, so a row count is 1 against 1 and proves nothing. I compared what's inside the row instead, in both projects:

```sql
select md5(doc::text) as checksum,
       jsonb_array_length(doc->'orders') as orders,
       jsonb_array_length(doc->'products') as products
from public.app_store;
```

The checksum is a fingerprint of the whole row, so one changed character would show. The checksum and both counts matched, and so did the image table's count.

Then I dropped the copy from practice, so the shop's customer data lives in one project only. The dump file went into a private backups folder outside every Git repo, because it holds real orders.

I did the same thing in MySQL with one of my coursework databases:

```powershell
mysqldump -u root -p --single-transaction --routines --result-file=coursework.sql retail_db
mysql -u root -p -e "create database coursework_copy"
mysql -u root -p coursework_copy -e "source coursework.sql"
```

After that I compared `select count(*)` on a few tables in retail_db and coursework_copy in Workbench. They matched.

### What broke

**Wrong password on the dump.** pg_dump connected fine but got "password authentication failed". I had the wrong password for the shop's database. Resetting it would have taken the live shop down until its host settings were updated, so I copied the real one from the host's database setting instead.

**Angle brackets in the connection string.** I wrapped the string in `<` and `>` like the placeholder in my notes. pg_restore ignored it and tried localhost, which refused the connection. That failure was lucky, because the string I'd pasted was the live shop's, not practice's. A restore there could have overwritten real orders. I reset practice's password and used practice's string in plain quotes.

**"schema public already exists".** pg_restore printed this as an error, then "errors ignored on restore: 1". It's harmless. Supabase creates the public schema in every project, so the restore's own create statement fails and it carries on.

**The cleanup drop failed.** `drop table` stopped with error 2BP01: view validation_sales depends on table app_store. The restore had copied a view that my capstone's validator reads. I dropped the view first, then the tables. I didn't use CASCADE, since it drops whatever depends on a table without asking, and in the live project the validator still needs that view.

**PowerShell and the `<` operator.** My first mysqldump had a `<database>` placeholder left in, and PowerShell refused it because `<` is a reserved operator there. PowerShell's `>` also writes UTF-16 (16-bit Unicode Transformation Format), which mysql can't read back. So the commands above use `--result-file` and `source` instead of redirects.

**mysql not recognized.** I added the MySQL Server 9.1 folder to Path and still got "not recognized". That folder turned out to be leftover settings from 2024. My server is MySQL 8.4, its tools weren't on Path, and its service was stopped. The 8.4 bin folder is on my user Path now. The MySQL84 service starts manually, so after a restart I run `Start-Service MySQL84` as administrator.

**count(*) on a whole database.** `select count(*) from retail_db` doesn't work, because count counts rows in a table. It has to be `retail_db.customers` or another table.

## Exercise 2: schema design and normalization

The classic post here is "my orders are in one big sheet, make it a real database". Normalizing means each fact lives in one place. A customer's phone is stored once, a product's name is stored once, and orders point at both.

The sample was a 7-row orders CSV (Comma-Separated Values) file with made-up customers. It's messy on purpose: a repeated row, two date formats, phone numbers in three styles, a blank price and a product name in lowercase. I left the mess alone, because exercise 4 is the cleanup. Once the spellings are fixed, it holds 3 customers, 3 products and 5 orders.

I split it into four tables. This went in as a migration, a SQL (Structured Query Language) file in `supabase\migrations` that I could replay on any database:

```sql
create table public.customers (
  id bigint generated always as identity primary key,
  name text not null,
  phone text unique
);
create table public.products (
  id bigint generated always as identity primary key,
  name text not null unique,
  unit_price numeric(10,2) not null check (unit_price >= 0)
);
create table public.orders (
  id bigint generated always as identity primary key,
  order_no int not null unique,
  customer_id bigint not null references public.customers (id),
  ordered_on date not null
);
create table public.order_items (
  order_id bigint not null references public.orders (id) on delete cascade,
  product_id bigint not null references public.products (id),
  qty int not null check (qty > 0),
  unit_price numeric(10,2) not null,
  primary key (order_id, product_id)
);
create index orders_customer_id_idx on public.orders (customer_id);
create index order_items_product_id_idx on public.order_items (product_id);
```

A few choices I had to explain to myself:

- There's no total column on orders. It can be added up from order_items, and a stored copy drifts out of date.
- order_items keeps its own unit_price, the price paid that day. A later price change shouldn't rewrite old sales.
- PostgreSQL doesn't index foreign key columns by itself, so the two indexes are added by hand.

```powershell
supabase migration new shop
supabase db push --remote
```

The four tables showed up in the Table Editor, empty until exercise 4.

### What broke

**No working folder.** I went to make the migration and had nowhere to run it. The one-time setup has a step to make a project folder and link it to practice, and exercise 1 never needed it, so I'd missed it. I made the folder, installed supabase-js with npm (Node Package Manager), logged in and linked it. `supabase init` said the config file already existed from an earlier setup, so I skipped `init --force` and just ran the link.

**Finding the migration file.** `supabase migration new shop` names the file with a timestamp, like `20261227011435_shop.sql`, so I couldn't just type it. This opens the newest one in Notepad:

```powershell
notepad (Get-ChildItem supabase\migrations\*_shop.sql | Sort-Object Name | Select-Object -Last 1).FullName
```

## Exercise 3: Row Level Security, Auth and Storage

Supabase security jobs ask you to prove that user B can't read or change user A's data. RLS (Row Level Security) is how Postgres enforces that, one row at a time. The usual mistakes are a policy without `to authenticated`, an update policy with no real check, and a public file bucket.

I made a notes table where each note belongs to one user, with four policies:

```sql
create table public.notes (
  id bigint generated always as identity primary key,
  user_id uuid not null default auth.uid() references auth.users (id) on delete cascade,
  body text not null,
  created_at timestamptz not null default now()
);
alter table public.notes enable row level security;

create policy "read own notes" on public.notes for select to authenticated
  using ((select auth.uid()) = user_id);
create policy "add own notes" on public.notes for insert to authenticated
  with check ((select auth.uid()) = user_id);
create policy "edit own notes" on public.notes for update to authenticated
  using ((select auth.uid()) = user_id)
  with check ((select auth.uid()) = user_id);
create policy "delete own notes" on public.notes for delete to authenticated
  using ((select auth.uid()) = user_id);

create index notes_user_id_idx on public.notes (user_id);
```

Wrapping `auth.uid()` in a select lets Postgres run it once per query instead of once per row.

Then I made two test users, A and B, in the dashboard with Auto Confirm on, and wrote Node scripts that sign in as each one using the project's publishable key. The publishable key is safe in client code because RLS still applies to it. The secret key skips every policy, so it never goes in a script.

The test script has each user add a note, then checks three things:

- B sees only B's own notes.
- B's update changes only B's own rows.
- A signed-out client sees 0 notes.

### Breaking it on purpose

I wanted to see what the hole actually looks like. My first idea was to delete the `with check` from the update policy, but Postgres reuses the `using` rule as the check when it's missing, so that changes nothing. The real hole is a check that allows anything:

```sql
drop policy "edit own notes" on public.notes;
create policy "edit own notes" on public.notes for update to authenticated
  using ((select auth.uid()) = user_id)
  with check (true);
```

With that in place, B updated its own note's user_id to A's id. The note moved into A's account, with no error. B can't read A's notes, but B can plant rows in A's account. With the proper check put back, the same update fails with "new row violates row-level security policy", and A holds 0 of B's notes.

### Storage

Leaked file links are the other common Supabase problem. I made a private bucket called recordings and two policies that keep each user inside a folder named after their own user id:

```sql
create policy "read own folder" on storage.objects for select to authenticated
  using (bucket_id = 'recordings'
         and (storage.foldername(name))[1] = (select auth.uid())::text);
create policy "upload to own folder" on storage.objects for insert to authenticated
  with check (bucket_id = 'recordings'
              and (storage.foldername(name))[1] = (select auth.uid())::text);
```

A uploaded a text file into A's folder. B's upload into A's folder was refused, and so was B's attempt to make a share link to A's file. A's own signed link opened the file and stopped working after 300 seconds. Running it a second time, A's upload says the file already exists, because there's no update policy to allow an overwrite.

### What broke

**"Invalid API key".** My test script still had a placeholder key. I put in practice's publishable key.

**"Identifier 'url' has already been declared".** I pasted new url and key lines on top of the ones already in the script, so there were two of each. I deleted mine and changed the values in place.

**"Cannot read properties of null (reading 'length')".** Sign-in worked now, but the query failed and the script read `.data` without checking `.error`. The real error was that the notes table didn't exist yet. The migration was only a file on my laptop. The scripts now print the error when a request fails instead of crashing.

**The push went to Docker.** `supabase db push` failed with ECONNREFUSED on 127.0.0.1:54322 and "Make sure Docker is running". In CLI version 3, database commands aim at a local stack unless you add `--remote`. `supabase db push --remote` sent it to practice.

**"Invalid API key" again, on the break test.** That script was an older copy that read the key from a SUPABASE_KEY environment variable I'd never set. I pasted in the current version, which has the key in it.

**"Assertion failed: !(handle->flags & UV_HANDLE_CLOSING)".** This shows up on the last line after any error. It's Node on Windows exiting messily, so it's harmless. The real error is always in the lines above it.

## Where it ended up

Practice now has the four shop tables, the notes table with all four policies back to the safe version, and the private recordings bucket with its two policies. Exercise 4, cleaning that messy CSV and loading it into the shop tables, is in [Database Data Cleanup and Imports](Database%20Data%20Cleanup%20and%20Imports.md).
