<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build a Virtual Private Cloud

**Project Link:** [View Project](http://nextwork.ai/projects/aws-networks-vpc)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I built a VPC (Virtual Private Cloud) on AWS (Amazon Web Services) by hand: the network, one public subnet and an internet gateway. It took about 60 minutes, mostly on getting the subnet and the gateway to work together.

What surprised me was how little you get for free. AWS puts a default VPC in every region, already wired up so you can launch things right away. In my own VPC, making a subnet didn't connect it to anything. The gateway, the route table and public IP (Internet Protocol) addresses were all on me.

## The network

I picked "VPC only" and gave it the IPv4 CIDR (Classless Inter-Domain Routing) block `10.0.0.0/16`. That's the pool of private addresses for the whole network. The `/16` means the first 16 bits are fixed and the rest are mine to hand out.

![Create VPC form with the name NextWork VPC and the IPv4 CIDR 10.0.0.0/16](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-vpc_2facf927)

## The public subnet

A subnet is a slice of that pool. Mine is `Public 1`, using `10.0.0.0/24`, which leaves 251 usable addresses.

I also turned on auto-assign public IPv4, so any server I launch there gets a public address without me adding one each time.

![Subnet Public 1 with auto-assign public IPv4 address just enabled](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-vpc_157c4219)

Calling it "Public 1" doesn't make it public, though. That depends on its route table sending traffic to an internet gateway.

## The internet gateway

I created `NextWork IG` and attached it to the VPC. Without it, nothing inside could download updates and nobody outside could reach a site hosted there.

![Internet gateway NextWork IG attached to NextWork VPC](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-vpc_4ae90410)

---

*Project from [NextWork](http://nextwork.ai/projects/aws-networks-vpc)*
