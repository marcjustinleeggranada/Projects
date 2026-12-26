# Laboratory Equipment Borrowing System

A database and web demo for lending out lab equipment. It was a group project for Database Administration (COMP 018), and the database is the star here. The website is mostly there to show it working.

**Stack:** MySQL 8, Node.js 20, Docker, Render

**Code:** [lab-borrowing-demo](https://github.com/marcjustinleeggranada/lab-borrowing-demo)

## How borrowing works

A borrower files a request. The lab head approves or rejects it. The custodian hands the item over, takes it back, and records any damage.

You can switch between those people with "Acting as", and every action shows the SQL (Structured Query Language) it ran.

## The database says no

There are 8 tables and 5 triggers. A trigger is a rule the database checks by itself, so you can't get around it by going past the website. Ours cover these:

- Only a lab head can approve or reject.
- An item can't be returned if it was never released, or before the day it was released.
- A damage report needs a return marked as damaged.
- A release needs both a date and the person who released it. This one takes two triggers, for new rows and for edits.

Try approving a request as a borrower. The button works. The database refuses.

## What I had to fix

An item should only be on one open request at a time. The app checked that when the item was released, which was too late, because two people could already have asked for it. Now it checks when the request is filed.

That rule lives in the app and not in a trigger, which is a known limit.

## Fitting it on a free server

MySQL and the website run in the same container, on a plan with 512 MB (megabytes) of memory. I turned MySQL's memory settings way down to fit. The data resets on every restart, which is fine for a demo.

```
docker build -t lab-demo .
docker run -p 10000:10000 lab-demo
```
