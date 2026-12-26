# Home Bakery Ordering Site

I built an ordering site for a real home bakery. Customers order cookies, brownies, cheese rolls and donuts, pay by QR (Quick Response) code, and track the order. The seller runs everything from one admin page.

**Stack:** Node.js 22 with no framework, plain HTML, CSS (Cascading Style Sheets) and JavaScript, PostgreSQL on Supabase, Vercel

**Code:** [bakery-store](https://github.com/marcjustinleeggranada/bakery-store)

## Can we actually bake this?

The site knows each recipe and how much of every ingredient is left. Paid orders reserve ingredients, oldest first, and the seller sees which orders are fine and which are short, and by how much.

An order that can't be made reserves nothing, so a smaller one behind it can still go ahead.

## Boxes and pieces

Cookies come in boxes of 4 for ₱140, or ₱35 a piece. At first, everything after the first box was charged per piece. The seller wanted every full box at the box price, so now 9 pieces are 2 boxes and 1 piece, or ₱315.

## Ordering

Customers scan the QR code, place the order and send their payment screenshot on Messenger. The seller checks it and marks the order as paid.

Each order gets a reference number for tracking. I left out 0, O, 1 and I because they're easy to mix up. The tracking page never shows the customer's name or number.

There's also a walk-in screen for sales made in person, and a sales page with graphs and a yearly projection.

## What broke

**The seller added a product and it disappeared.** The likely cause: logins were kept in the server's memory, and the free host restarts it after 15 quiet minutes. The save failed because the login was gone, and logging back in reloaded the old menu. Logins now survive a restart, and unsaved changes stay in the browser.

**It was slow to wake up.** That same sleep meant about 30 seconds of waiting, so I set it up on Vercel. There, several copies of the site can run at once, so each change now locks the data until it's saved. I tested it with 40 orders at the same time on two copies. All 40 were saved, each with its own number.

## Running it

```
npm install
node server.js
```

The shop is at `http://localhost:3000` and the seller's page is at `/admin`.
