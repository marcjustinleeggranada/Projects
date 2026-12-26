# Sales Validation Site

I took the sales checking out of my [POS (Point of Sale) project](<POS with Validated Sales Insights.md>) and made it its own website. You pick a store, it runs the statistics, and it shows the suggestions that passed.

**Stack:** Node.js functions on Vercel, plain HTML and JavaScript, Python with Flask and SciPy

**Code:** private repo

## Reading three stores

It works with a vape shop, a cosmetic store and a home bakery. The first two have normal sales tables. The bakery keeps everything in one big JSON (JavaScript Object Notation) document, so it needed its own code to turn that into the same kind of numbers.

The site can only read. Each store has its own login that can't change anything, and the bakery's only sees a view with the customer details taken out.

## What broke

**Every bakery suggestion failed.** The bakery uses words like `brownies` as product ids, and the checker only accepts numbers. Each product now gets a number for that run.

**It could run out of time.** A run can take up to 4 rounds, and the host stops it at 300 seconds. It now stops starting new rounds near 240 seconds and returns what has passed so far.

**The checker returned 404 after its first deploy.** An old rewrite rule was sending every path to the wrong place. I removed it.

## Measuring it

Each run also reports how many suggestions were made and how many passed, round by round. It keeps the first round's unchecked suggestions too, so I have something to compare against for my paper.

The bakery has no cost data, so its profit numbers stay blank.
