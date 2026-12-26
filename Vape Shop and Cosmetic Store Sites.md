# Vape Shop and Cosmetic Store Sites

Two small store websites from one codebase. Their tables match what my [validation site](<Sales Validation Site.md>) reads, so it has sales to check. The products and sales are all made up.

**Stack:** Node.js with no framework, PostgreSQL on Supabase

**Code:** private repo

## One codebase, two stores

A setting called `STORE_KEY` decides which store you get. Set it to `vape-shop` or `cosmetic-store` and the brand and products change with it.

Each store has its own part of the database:

- Vape shop: 10 products, 250 sales
- Cosmetic store: 8 products, 200 sales

That's 90 days of sample sales each. They're random, but with a fixed seed, so I get the same data every time I rebuild it.

## Orders

An order checks the stock, saves the sale, lowers the stock and writes a log entry, all in one database transaction. If you ask for more than there is, the whole order is cancelled and nothing changes.

There are 5 tests for this. They cover overselling, bad input, and trying to order the other store's products. They run on a small in-memory PostgreSQL, so I don't need a real database to run them.

## Keeping them apart

Each store has one login for its website and a read-only one for the validation site. Neither can see the other store.

I set it up to run on Vercel as well as Render, because Render's free plan goes to sleep and the first visit after that is slow.
