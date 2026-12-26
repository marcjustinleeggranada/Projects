<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Launching VPC Resources

**Project Link:** [View Project](http://nextwork.ai/projects/aws-networks-ec2)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I had a VPC (Virtual Private Cloud) on AWS (Amazon Web Services) with nothing running in it. I launched one server in the public subnet and one in the private subnet, then rebuilt the same kind of network with the VPC wizard to compare. About 60 minutes in total.

## The public server

I had to change the network settings before launching the EC2 (Elastic Compute Cloud) instance: my own VPC instead of the default one, the public subnet, and auto-assign public IP (Internet Protocol) switched on. EC2 Instance Connect needs that public address to reach the server.

![NextWork Public Server running in the public subnet with a public IPv4 address](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-ec2_88727bef)

Both servers are managed over SSH (Secure Shell) on port 22, using a key pair. AWS keeps the public half on the instance and I keep the private half, saved as a `.pem` (Privacy Enhanced Mail) file.

## The private server

This one got its own security group. The public server has to accept web traffic, and the private one shouldn't.

Its only inbound rule allows SSH, and the source is the public server's security group instead of an IP range. So the way in is through the public server, never straight from the internet. Auto-assign public IP is off too.

![Private server settings: public IP disabled, SSH allowed only from the public security group](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-ec2_4a9e8014)

## The faster way

Then I tried the "VPC and more" option. It creates the subnets, route tables and internet gateway in one go and draws a live map of how they connect. I didn't expect it to be this quick, and the map made the relationships much easier to see than when I set them up one by one.

![VPC wizard preview with 4 subnets and 3 route tables across two Availability Zones](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-ec2_1cbb1b88)

A few things I noticed:

- The new VPC could reuse `10.0.0.0/16` even though my first one has it. VPCs are isolated, so it only matters if I peer them later.
- With two Availability Zones, it only let me pick 0 or 2 public subnets. It wants one per zone, so one zone going down doesn't take out everything public.
- It offers NAT (Network Address Translation) gateways. Those let a private subnet reach out for updates without letting anyone in. An internet gateway works both ways.

![VPC wizard with 6 subnets and 5 route tables across two Availability Zones](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-ec2_8ee57662)

---

*Project from [NextWork](http://nextwork.ai/projects/aws-networks-ec2)*
