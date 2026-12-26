# EVER Integration Layer

When a supermarket has several branches, the sales from every cashier have to reach the main system, once each, even when the internet goes down. I built a working prototype of the piece in the middle.

It's for a Systems Integration (INTE 301) case study on three EVER Supermarket branches. It connects their POS (Point of Sale) systems to an ERP (Enterprise Resource Planning) system.

**Stack:** Node.js 20, nothing else to install

**Code:** [ever-integration-layer](https://github.com/marcjustinleeggranada/ever-integration-layer)

## Getting every sale across once

- **Duplicates:** each sale is identified by its branch, terminal and invoice number. Send the same one 3 times and it posts once.
- **Outages:** failed sales wait and try again, from 5 seconds up to 30 minutes apart. After 5 failed tries, a sale is set aside for a person to look at.
- **Too many failures:** it stops calling the ERP for a while so it can recover. This is called a circuit breaker.

## The odd cases

**Weighed items.** The barcode on a pack of pork has the price in it, not the weight. ₱135.00 at ₱450.00 per kilo means 0.30 kg, and that's what comes off the stock.

**Midnight.** A sale within a minute of 12:00 AM could belong to either day. It doesn't guess. It holds the sale until someone picks.

**Unknown codes.** If a branch sends a product code it hasn't seen, it suggests a match and waits. Once you accept, it remembers.

At the end of the day it compares each branch's file with what was posted, and lists the reason for anything missing.

## Testing it

There are 16 checks covering 7 test cases from the case study, and all 16 pass. One of them holds 500 sales during an outage and makes sure each arrives once, within 5 minutes.

```
npm start
npm test
```

## What's not real

The ERP is a stand-in I made for SAP Business One, with six items. The queue is kept in memory, so it resets when the app restarts. The case study's actual design uses MuleSoft, and this runs the same flows without needing a license.
