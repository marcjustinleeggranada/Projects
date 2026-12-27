# Database Indexes and Slow Queries

This is exercise 5 of my database crash course. The earlier ones are in [Database Backups, Schema Design and Row Level Security](Database%20Backups%2C%20Schema%20Design%20and%20Row%20Level%20Security.md) and [Database Data Cleanup and Imports](Database%20Data%20Cleanup%20and%20Imports.md). I did this one on Dec 27, 2026.

Slow-query jobs pay for one thing: how long the query took before the fix and after. Missing indexes on columns like user_id, created_at and status keep showing up in database audits. So the plan here was to make a query slow on purpose, measure it, fix it with one index and measure again. Then I did the same thing in MySQL.

**Stack:** Supabase (hosted practice project), the Supabase SQL editor, Supabase CLI (Command Line Interface) 3.8.0, MySQL Server 8.4 and MySQL Workbench

## Making a slow query

The notes table from exercise 3 only had a handful of rows, which is too small for anything to be slow. I filled it with 100,000 notes for test user A. I also dropped the user_id index I'd made in exercise 3, so there was a slow query to measure.

```sql
drop index if exists notes_user_id_idx;
insert into public.notes (user_id, body)
select (select id from auth.users where email = 'a@test.local'), 'filler ' || g
from generate_series(1, 100000) g;
```

The query I timed is a common app request: user B's 20 newest notes.

```sql
explain analyze
select * from public.notes
where user_id = (select id from auth.users where email = 'b@test.local')
order by created_at desc limit 20;
```

`explain analyze` runs the query and prints the plan PostgreSQL used, with real timings. Without an index the plan showed "Seq Scan on notes". That means it read all 100,000 rows to find B's few notes, then sorted them. The last line gives the execution time, which was my before number.

## The fix

One index that matches the query exactly:

```sql
create index notes_user_created_idx on public.notes (user_id, created_at desc);
```

user_id comes first because that's what the query filters on. created_at desc comes second because the query sorts newest first. With both in the index, PostgreSQL can jump straight to B's rows and read them already in order, so there's no sort step.

After the index the plan switched to "Index Scan using notes_user_created_idx", and the execution time dropped to a fraction of the before number. That before and after is the line I'd put in a proposal.

The new index also covers what the old user_id index did, since user_id is its first column. The RLS (Row Level Security) policies from exercise 3 filter on user_id, so they still get an index.

## Recording it as a migration

An index typed into the SQL editor only lives in that one database. I saved it as a migration too, so it sits in files I could replay on a client's database:

```powershell
supabase migration new notes_index
notepad (Get-ChildItem supabase\migrations\*_notes_index.sql | Sort-Object Name | Select-Object -Last 1).FullName
```

The file holds one line:

```sql
create index if not exists notes_user_created_idx on public.notes (user_id, created_at desc);
```

`if not exists` matters here, because the index was already there from the SQL editor. Then `supabase db push --remote`, and `supabase migration list --remote` showed notes_index in both the Local and Remote columns.

## Finding slow queries on a database you don't know

On a client job I won't know which query is slow. Supabase has pg_stat_statements, which tracks every query the database runs. I ran my exercise 3 test script a few times to make some traffic, then listed the slowest:

```sql
select calls, round(mean_exec_time::numeric, 2) as avg_ms, query
from extensions.pg_stat_statements
order by mean_exec_time desc
limit 10;
```

The 100,000-row insert sat near the top, as expected. On a real database, the top of this list is where I'd start.

Then I deleted the filler so practice stays small:

```sql
delete from public.notes where body like 'filler %';
```

## The same thing in MySQL

I built a small table just for this, so I didn't need anything from my coursework databases:

```sql
create database index_practice;
use index_practice;
create table people (id int auto_increment primary key, email varchar(100) not null);
set session cte_max_recursion_depth = 5000;
insert into people (email)
with recursive n (i) as (select 1 union all select i + 1 from n where i < 5000)
select concat('user', i, '@test.local') from n;
```

MySQL's recursive query stops at 1,000 levels by default, so `cte_max_recursion_depth` has to go up to 5000 first.

```sql
explain analyze select * from index_practice.people where email = 'user4321@test.local';
```

Before the index, the plan read:

```
-> Filter: (people.email = 'user4321@test.local')  (actual time=2.21..2.43 rows=1 loops=1)
    -> Table scan on people  (actual time=0.128..1.27 rows=5000 loops=1)
```

That's all 5,000 rows read to find one email, in about 2.4 ms. Then I added the index:

```sql
create index idx_email on index_practice.people (email);
```

The plan switched to "Index lookup on people using idx_email", so MySQL went straight to the one row. With only 5,000 rows both times are tiny. The change in the plan is the point. `drop database index_practice;` cleaned it all up.

An index isn't free, though. Each one slows inserts a little and takes space. On a client job I'd add the one index that matches the slow query, not one for every column.

## What broke

**Couldn't open the plan in Workbench.** MySQL returns the whole plan as one long cell. I right-clicked it to read it in full, but Open Value in Editor was greyed out, probably because the result is read-only. Copy Field still worked, so I copied the cell and pasted it into Notepad to read it.

Exercise 6, reporting queries, is in [Database Reporting Queries](Database%20Reporting%20Queries.md).
