<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Testing VPC Connectivity

**Project Link:** [View Project](http://nextwork.ai/projects/aws-networks-connectivity)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I built a VPC (Virtual Private Cloud) on AWS (Amazon Web Services) with a public and a private subnet and put an EC2 (Elastic Compute Cloud) server in each. Then I tried three things: log in to the public server, ping the private one from it, and reach the internet.

Logging in failed. The first ping hung. The whole thing took about 60 minutes, finishing at 2:30 PM UTC (Coordinated Universal Time), and most of that was me working out what was blocking traffic.

![Terminal on the public server showing an nslookup of google.com and curl -I https://example.com returning HTTP/2 200](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-connectivity_8ee57662)

---

## The setup

The public subnet goes out through an Internet Gateway. The private subnet holds the second server.

There are two firewalls to get past. Security groups sit on the server and are stateful: if a request is allowed, the reply is too. Network ACLs (Access Control Lists) sit on the subnet and are stateless, so replies need their own rule. That one got me later.

---

## Logging in to the public server

I used EC2 Instance Connect because it opens an SSH (Secure Shell) session in the browser and handles the keys for me. First try:

![Red error banner: Failed to connect to your instance. Error establishing SSH connection to your instance. Try again later.](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-connectivity_1cbb1b88)

Turns out two things were missing. The public subnet's route table had no route to the Internet Gateway, so it wasn't really public. The security group also had no inbound rule for SSH on port 22.

I added a `0.0.0.0/0` route to the Internet Gateway, allowed port 22 from `0.0.0.0/0`, and got my terminal.

![Amazon Linux 2023 terminal logged in as ec2-user on ip-10-0-0-86](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-connectivity_88727bef)

---

## Pinging the private server

From the public server, I pinged the private one's IP (Internet Protocol) address:

```bash
ping 10.0.1.248
```

I got one line, then nothing:

```
PING 10.0.1.248 (10.0.1.248) 56(84) bytes of data.
```

![Ping to 10.0.1.248 hanging after the first line of output](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-connectivity_defghijk)

That line only means ping started sending. Something was dropping the ICMP (Internet Control Message Protocol) traffic ping uses: either the private server's security group or a network ACL.

I left it running. The first reply showed up at `icmp_seq=2407`, so over 2,400 pings went unanswered first. After that they kept coming, mostly 1 to 2 ms each.

![Ping replies from 10.0.1.248 starting at icmp_seq=2407](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-connectivity_4a9e8014)

---

## Reaching the internet

Ping only tells me a machine answers. I wanted to see the server load a real page, so I used curl, which sends an actual HTTP (Hypertext Transfer Protocol) request:

```bash
curl example.com
```

Back came the page's raw HTML (HyperText Markup Language), `<!doctype html>` and all. I also ran `nslookup google.com` to check DNS (Domain Name System), and `curl -I https://example.com`, which returned `HTTP/2 200`. Both are in the screenshot at the top.

---

## What caught me off guard

A network ACL can kill a curl request and not tell you. My outbound access and security groups were fine, but the ACL was dropping DNS queries on UDP (User Datagram Protocol) port 53 and the replies coming back on ephemeral ports. Stateless means both have to be allowed explicitly.

---

*Project from [NextWork](http://nextwork.ai/projects/aws-networks-connectivity)*
