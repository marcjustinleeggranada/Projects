<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# VPC Monitoring with Flow Logs

**Project Link:** [View Project](http://nextwork.ai/projects/aws-networks-monitoring)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I wanted to see the actual traffic moving through my network, so I set up two VPCs (Virtual Private Clouds) on AWS (Amazon Web Services), sent pings between them and logged everything with VPC Flow Logs. It took about 60 minutes, mostly on permissions and waiting for the logs to show up.

I didn't expect one ping test to leave hundreds of records behind.

## The setup

Two VPCs, `10.1.0.0/16` and `10.2.0.0/16`, with an EC2 (Elastic Compute Cloud) server in each. The ranges are different because I planned to peer them later, and peering doesn't work with overlapping addresses.

I let both servers accept ICMP (Internet Control Message Protocol) from `0.0.0.0/0`, since ping needs it.

![VPC wizard creating NextWork-2 with 10.2.0.0/16](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-monitoring_e7fa8775)

## Turning on the logs

Flow logs can't write to CloudWatch without permission. That took two pieces in IAM (Identity and Access Management):

- A policy that allows creating log streams and uploading log events.
- A role to hold that policy, because a policy can't be attached to the service directly.

The role has a custom trust policy, so only the VPC Flow Logs service can use it.

![Custom trust policy that lets the VPC Flow Logs service assume the role](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-monitoring_4334d777)

With that in place I created the flow log on VPC 1. It captures all traffic and sends it to a CloudWatch log group.

![NextWorkVPCFlowLog active, capturing all traffic to CloudWatch Logs](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-monitoring_e8398869)

## The ping that went nowhere

I pinged server 2's private address from server 1 and got no replies.

![Ping to 10.2.1.117 with no replies](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-monitoring_99d4ba42)

Its public address answered fine. So the server was up and its security group was OK, but there was no private path. VPC 1's route table confirmed it: nothing told it where `10.2.0.0/16` was.

I created a peering connection and added a route to it on both sides.

![VPC 1 route table with 10.2.0.0/16 going to the peering connection](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-monitoring_7316a13d)

After that the private address replied, mostly in under a millisecond.

![Steady ping replies from 10.2.1.117](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-monitoring_4ec7821f)

## Reading the logs

Each record shows who talked to whom, how many packets and bytes, which protocol, and whether it was accepted or rejected.

![Flow log data in CloudWatch](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-monitoring_d116818e)

I ran the "Top 10 byte transfers by source and destination IP addresses" query in Logs Insights. It went through 807 records. My ping traffic was second on the list: 57,960 bytes from `10.1.9.200` to `10.2.1.117`, on private addresses the whole way.

![Logs Insights results: top 10 transfers from 807 records](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-monitoring_3e1e79a1)

---

*Project from [NextWork](http://nextwork.ai/projects/aws-networks-monitoring)*
