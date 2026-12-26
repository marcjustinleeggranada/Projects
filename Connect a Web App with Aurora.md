<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Connect a Web App with Aurora

**Project Link:** [View Project](http://nextwork.ai/projects/aws-databases-webapp)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I had an Aurora database and a server from the last project, but nothing using them. So I put a small PHP web app on the server that saves whatever you type into the database. It took about an hour. The app was the easy part. Finding the cluster's writer endpoint in the AWS (Amazon Web Services) console took some digging.

## Getting the server ready

I connected to the EC2 (Elastic Compute Cloud) server over SSH (Secure Shell) with my key file:

```bash
ssh -i NextWorkAuroraApp.pem ec2-user@54.174.79.138
```

![Logged in to the Amazon Linux 2023 server over SSH](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-databases-webapp_b7999168)

Then I updated the packages and installed Apache, PHP and the PHP database connector. Apache serves whatever is in `/var/www/html`.

## Connecting it to Aurora

I made an `inc` folder with a file called `dbinfo.inc`. It holds the writer endpoint, username, password and database name, and the PHP page reads its connection details from there. I left that screenshot out since it shows the password.

The writer endpoint matters because the app has to save data, not only read it.

## The app

It's one page: a form for a name and an address, and a table under it with everything saved so far.

![Sample page with an empty form and an empty table](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-databases-webapp_2709b25b)

I added myself as the first entry, and it showed up in the table.

![Sample page with one saved row: Marc, Bacoor](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-databases-webapp_1709b26b)

## Checking the database

The page could have been showing me anything, so I logged in to Aurora from the server with the MySQL command line and looked:

```sql
SELECT * FROM EMPLOYEES;
```

Same row: 1, Marc, Bacoor.

![MySQL output showing the EMPLOYEES table and the saved row](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-databases-webapp_1409z22b)

---

*Project from [NextWork](http://nextwork.ai/projects/aws-databases-webapp)*
