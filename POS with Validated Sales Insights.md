# POS with Validated Sales Insights

This is my capstone project: a web POS (Point of Sale) for small shops that also suggests what to restock, promote or bundle. It checks every suggestion against the shop's own sales before showing it.

**Stack:** Next.js 14, React 18, PostgreSQL on Supabase, Python with Flask and SciPy, Vercel

**Code:** [pos-system](https://github.com/marcjustinleeggranada/pos-system)

## Why check the suggestions

Small shops usually have a POS that records sales and stops there. AI (Artificial Intelligence) can read those sales and give advice, but it can also sound sure about something the numbers don't support.

So there are two steps. Google's Gemini API (Application Programming Interface) suggests, then a separate Python service tests:

- Restock, promote and discontinue ideas get a Mann-Whitney U test, which compares recent daily sales with earlier ones.
- Bundles get a chi-square test on how often two products are bought together.

A suggestion needs a p-value below 0.05 to pass. The ones that fail go back to the AI with the reason, for up to 4 rounds. The owner only sees what passed.

## The shop side

There's a sales screen with a cart and receipts, plus products, prices, costs and past transactions. On a phone the cart sits at the bottom and slides up.

Several shops share one database. Every query filters by the shop in your login, never by something the browser sends.

A sale is all or nothing. It locks the products, checks stock, saves the sale and lowers the stock together. If one part fails, nothing is saved.

## What broke

- **Slow starts.** On free hosting the Python service went to sleep, and the first analysis failed with a 502 error. The app now wakes it first and retries.
- **A busy AI.** The free tier sometimes says it's under high demand. Now it retries, then tries other models.
- **One bad suggestion ruined the batch.** A missing product id crashed the whole check. Now only that suggestion fails.
- **A full stop.** One pasted database address ended with an extra ".", so the app looked for a database that didn't exist. It trims that now.

## Where it is now

I added a third shop, a bakery, that copies its sales from a separate site. Pilot testing is still going. I haven't done the comparison of results with and without the AI suggestions yet.
