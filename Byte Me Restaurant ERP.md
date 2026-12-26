# Byte Me Restaurant ERP

I built an ERP (Enterprise Resource Planning) system for a restaurant. It watches the stock, asks to reorder when something runs low, and follows the order until it's delivered. All the data in it is made up.

**Stack:** Python, Flask, SQLAlchemy, SQLite on my computer, PostgreSQL online

## Three portals

- Staff check stock, receive deliveries and adjust counts.
- The manager approves purchases and handles staff accounts.
- Suppliers accept orders, ship them and keep their prices updated.

Each one has its own login, notifications and activity log.

## How an order moves

1. Every item has a reorder level. When stock drops to that level, the app creates a purchase request by itself. It asks for twice the reorder level, or 50 if that's higher.
2. The manager approves it, and it becomes a purchase order.
3. The supplier accepts it and generates a QR (Quick Response) code for the delivery.
4. Staff scan the code when it arrives and check it against the order.
5. If something's wrong, staff can reject it. The supplier then settles it, for example with a redelivery or a replacement.

Step 5 took the most fixing. After a rejection, suppliers couldn't always pick how to settle it, and staff couldn't check the second delivery. I also had to lock the supplier's choice once it was submitted.

## What broke

Plenty. One commit is called "Fix 22 inventory, auth, supplier, and procurement bugs", and another round came two days later.

- The notification dropdown opened on its own, then showed up behind the dashboard cards. That took a few tries.
- User data didn't survive a restart. Now the database stays in one fixed place, and demo data only loads when it's empty.
- Online, the app crashed on startup when it connected to PostgreSQL. It now retries, and uses SSL (Secure Sockets Layer) when the host needs it.

The portals check for changes every 8 seconds, so updates show up without a refresh.

## Running it

```
pip install -r requirements.txt
cp .env.example .env
python app.py
```
