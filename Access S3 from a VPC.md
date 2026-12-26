<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Access S3 from a VPC

**Project Link:** [View Project](http://nextwork.ai/projects/aws-networks-s3)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I put a server in my own VPC (Virtual Private Cloud) on AWS (Amazon Web Services) and got it to read and write files in an S3 (Simple Storage Service) bucket. It took about 60 minutes.

I expected them to just talk to each other, since both are in my account. They don't. S3 lives outside the VPC, and the server has no access until you give it credentials.

## The setup

I made a VPC with one public subnet using the "VPC and more" wizard, and skipped the NAT (Network Address Translation) gateways because they cost money. Then I launched an EC2 (Elastic Compute Cloud) server in it.

For storage I created a bucket called `nextwork-vpc-project-marc` and uploaded two images from my laptop.

![S3 upload summary: mech1.jpg and mech2.jpg uploaded, 68.2 KB in total](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-s3_4334d777)

## First try: no credentials

I connected with EC2 Instance Connect. The AWS CLI (Command Line Interface) comes with Amazon Linux, so I could try it right away:

```bash
aws s3 ls
```

It came back with "Unable to locate credentials". So I ran `aws configure`, which asks for an access key ID, a secret access key, a default region and an output format. I left the format blank.

![aws s3 ls failing with Unable to locate credentials, then aws configure](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-s3_e7fa8776)

A secret access key works like a password. Anyone who has it can act as that user, so it should never end up in code or in a screenshot.

The better setup is an IAM (Identity and Access Management) role attached to the server. It gets temporary credentials that rotate by themselves, so there's no key to leak.

## Second try

With the keys in place, `aws s3 ls` listed my buckets, including `nextwork-vpc-project-marc`. I could look inside it too:

```bash
aws s3 ls s3://nextwork-vpc-project-marc
```

![mech1.jpg and mech2.jpg listed from the server](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-s3_4334d779)

## Uploading from the server

Last check was writing. I made an empty file and copied it over:

```bash
sudo touch /tmp/test.txt
aws s3 cp /tmp/test.txt s3://nextwork-vpc-project-marc
aws s3 ls s3://nextwork-vpc-project-marc
```

It showed up next to the two images at 0 bytes, so the server can both read and write.

![test.txt uploaded and listed at 0 bytes next to the two images](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-s3_3e1e79a2)

---

*Project from [NextWork](http://nextwork.ai/projects/aws-networks-s3)*
