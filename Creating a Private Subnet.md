<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Creating a Private Subnet

**Project Link:** [View Project](http://nextwork.ai/projects/aws-networks-private)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I added a private subnet to my VPC (Virtual Private Cloud) on AWS (Amazon Web Services). It's meant for things like databases that should never be reachable from the internet. It took about 45 minutes, mostly on the route table and the network ACL (Access Control List).

## The subnet

The VPC uses `10.0.0.0/16` and the public subnet already had its own range, so the private one got `10.0.1.0/24`. Two subnets in the same VPC can't overlap, or traffic wouldn't know which one to go to.

![Creating NextWork Private Subnet with the CIDR block 10.0.1.0/24](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-private_afe1fdbd)

## Its own route table

The VPC's default route table already had a route to the internet gateway. Using it would have made this subnet public too, so I made a separate one with a single route: `local`. Resources can talk to the rest of the VPC, and that's it.

![NextWork Private Route Table associated with the private subnet](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-private_b4b904b5)

## Its own network ACL

The new subnet also picked up the VPC's default network ACL, which allows all traffic in and out. If something in the public subnet got compromised, that would leave an open path to the private side.

So I made a custom one. I didn't expect it to deny everything from the start, but it does: one inbound rule and one outbound rule, both marked `*`, both set to deny. Nothing gets through until I write a rule for it.

![NextWork Private NACL with a single inbound rule denying all traffic](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-private_1ed2cb07)

---

*Project from [NextWork](http://nextwork.ai/projects/aws-networks-private)*
