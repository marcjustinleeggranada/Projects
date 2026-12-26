<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Aurora Database with EC2

**Project Link:** [View Project](http://nextwork.ai/projects/aws-databases-aurora)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I set up an Aurora database cluster on AWS (Amazon Web Services) and linked it to an EC2 (Elastic Compute Cloud) server that will run a web app. It took about an hour, and most of that was waiting for the cluster to come up.

I expected to spend the time writing security group rules so the two could talk. AWS did that part for me.

## Starting the database

I picked Aurora with MySQL compatibility, the Dev/Test template and the serverless option.

![Create database form with Aurora MySQL, Dev/Test and Aurora serverless selected](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-databases-aurora_44443546)

Aurora makes sense for apps that can't go down. It runs as a cluster: one writer instance handles changes and read replicas can take the queries. If the writer fails, Aurora promotes a replica.

## Then I had to stop

Halfway through the form, there's an option to connect the database to an EC2 server. I didn't have one yet, so I left the database and launched the server first.

![EC2 launch summary: one t2.micro instance running Amazon Linux 2023](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-databases-aurora_91b9fd1g)

I made a new key pair for it, since that's how I log in over SSH (Secure Shell). I also noted the server's public DNS (Domain Name System) name. I need both to connect.

## Back to the database

With the server running, I chose "Connect to an EC2 compute resource" and picked it from the list. AWS added the security groups to both sides by itself.

![Connectivity settings linking the database to the nextwork-ec2-instance-web-server instance](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-databases-aurora_1fddb0b5)

---

*Project from [NextWork](http://nextwork.ai/projects/aws-databases-aurora)*
