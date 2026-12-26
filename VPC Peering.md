<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# VPC Peering

**Project Link:** [View Project](http://nextwork.ai/projects/aws-networks-peering)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I built two separate VPCs (Virtual Private Clouds) on AWS (Amazon Web Services) and connected them privately, so a server in one could ping a server in the other without touching the internet. It took about 60 minutes.

I thought creating the peering connection would be enough. It wasn't. I also had to add routes on both sides and open the second server's security group before a ping got through.

## Two networks

I used the VPC wizard to make both:

- NextWork-1: `10.1.0.0/16`
- NextWork-2: `10.2.0.0/16`

The ranges can't overlap. If they did, AWS wouldn't know which network an address belongs to.

![Resource map of NextWork-2-vpc with one public subnet and an internet gateway](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-peering_11111111)

Then I launched an EC2 (Elastic Compute Cloud) server in each. I skipped key pairs since I was going to use EC2 Instance Connect, which handles the keys itself.

## Connecting them

VPC 1 sent the peering request, so it's the requester. VPC 2 is the accepter, and since I own both, I accepted my own request.

![Creating the peering connection VPC 1 <> VPC 2](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-peering_1cbb1b88)

![Accepting the peering request from NextWork-1-vpc to NextWork-2-vpc](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-peering_88727bef)

That only opens the path. Neither network knew to use it, so I added a route in each table, both targeting the peering connection:

| Route table | Destination |
|---|---|
| NextWork-1 | `10.2.0.0/16` |
| NextWork-2 | `10.1.0.0/16` |

![NextWork-2 public route table with 10.1.0.0/16 going to the peering connection](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-peering_4a9e8014)

## Getting into server 1

EC2 Instance Connect refused. I had left auto-assign public IP (Internet Protocol) off at launch, so the server only had a private address.

![Warning: No public IPv4 or IPv6 address assigned](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-peering_7685490c)

I fixed that with an Elastic IP, a fixed public address I could attach to the running server.

![Allocating an Elastic IP address in ap-southeast-1](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-peering_45663498)

There was one more block after that. The default security group doesn't accept traffic from outside the VPC, so I allowed SSH (Secure Shell) on port 22.

## The ping

My first ping, to `10.2.11.155`, lost all 287 packets.

Server 2's security group was dropping inbound ICMP (Internet Control Message Protocol), which is what ping uses. I added a rule for All ICMP - IPv4 from `10.1.0.0/16`, then pinged its private address:

```bash
ping 10.2.15.117
```

Replies came back in about a millisecond, over the peering connection.

![First ping with 100% packet loss, then replies from 10.2.15.117](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-peering_7a29d352)

---

*Project from [NextWork](http://nextwork.ai/projects/aws-networks-peering)*
