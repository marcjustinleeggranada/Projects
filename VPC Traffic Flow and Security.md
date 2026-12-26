<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# VPC Traffic Flow and Security

**Project Link:** [View Project](http://nextwork.ai/projects/aws-networks-security)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

My VPC (Virtual Private Cloud) on AWS (Amazon Web Services) had a subnet and an internet gateway, but nothing decided where traffic went or what was allowed in. This time I added a route table, a security group and a network ACL (Access Control List). It took about 45 minutes.

The surprise was the network ACL. I expected a custom one to allow outbound traffic by default, like a security group does. It blocks everything, both ways, until you add rules.

## Route table

The route table is what makes a subnet public. Mine has two routes:

- `10.0.0.0/16` goes to `local`, so traffic inside the VPC stays inside.
- `0.0.0.0/0` goes to my internet gateway, `igw-05e9d23d4d2f0e725`, so everything else heads out.

The screenshot is from while I was still editing the second route.

![Edit routes page with the local route and a second route targeting the internet gateway](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-security_0a07b191)

## Security group

A security group protects a single resource. I allowed inbound HTTP (Hypertext Transfer Protocol) on port 80 from anywhere (`0.0.0.0/0`), since the point is a website the public can open. I left outbound on its default, which allows everything.

![NextWork Security Group created with one inbound rule](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-security_92b0b0b4)

## Network ACL

The network ACL protects the whole subnet, so it checks traffic before it gets anywhere near a server. It's also stateless. A security group remembers a request and lets the reply through, but a network ACL needs a rule for each direction.

The VPC's default ACL allows all traffic. A custom one starts with only a `*` rule that denies everything, so I added rule 100 to allow it.

![NextWork Network ACL inbound rules: rule 100 allows all traffic, the * rule denies the rest](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-security_4faeb056)

---

*Project from [NextWork](http://nextwork.ai/projects/aws-networks-security)*
