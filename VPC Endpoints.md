<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# VPC Endpoints

**Project Link:** [View Project](http://nextwork.ai/projects/aws-networks-endpoints)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

My server could already reach my S3 (Simple Storage Service) bucket, but the traffic went over the public internet. I set up a VPC (Virtual Private Cloud) endpoint on AWS (Amazon Web Services) so it stays inside the AWS network, then locked the bucket so nothing else could get in. It took about 45 minutes.

Locking the bucket also locked me out of it. More on that below.

## Starting point

One VPC with a public subnet, one EC2 (Elastic Compute Cloud) server, and a bucket called `nextwork-vpc-project-marc` with two images in it.

![Bucket with mech1.jpg and mech2.jpg](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-endpoints_4334d777)

My first `aws s3 ls` from the server failed with "Unable to locate credentials". I ran `aws configure` with an access key, a secret key and my region, and the same command then listed my buckets.

An IAM (Identity and Access Management) role on the server would be the better option. It hands out temporary credentials, so there's no long-lived key sitting on the machine.

I checked I could read the bucket:

```bash
aws s3 ls s3://nextwork-vpc-project-marc
```

![The bucket's two images listed from the server](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-endpoints_4334d779)

And write to it:

```bash
sudo touch /tmp/nextwork.txt
aws s3 cp /tmp/nextwork.txt s3://nextwork-vpc-project-marc
```

The empty file showed up at 0 bytes. Everything worked, over the public internet.

![nextwork.txt uploaded and listed at 0 bytes](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-endpoints_3e1e79a2)

## Adding the endpoint

I created a gateway endpoint for S3. It works through the route table: S3 traffic gets sent to the endpoint instead of the internet gateway.

![NextWork VPC Endpoint created as a Gateway type for S3](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-endpoints_09bcaa8a)

## Locking the bucket

To prove the traffic really used the endpoint, I gave the bucket a policy that denies everything unless the request comes from that endpoint.

![Bucket policy denying all S3 actions unless sourceVpce matches the endpoint](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-endpoints_7316a13d)

The moment I saved it, the bucket's page in the console filled up with "Access denied". My browser wasn't coming through the endpoint, so the policy blocked me too. I didn't expect it to be that immediate.

![Access denied errors in the S3 console right after saving the policy](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-endpoints_4ec7821f)

The server needed one more fix. The endpoint wasn't linked to my public subnet's route table yet, so I added it through "Manage route tables". Then the server could list the bucket again, this time privately.

![Public route table with an S3 prefix list route going to the endpoint](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-endpoints_d116818e)

## Shutting it off from the other end

Endpoints have their own policy. I changed `Allow` to `Deny` in it and ran the list command again. Access denied, straight away. That's a quick way to cut off S3 for the whole network without touching any user's permissions.

![AccessDenied error: explicit deny in a VPC endpoint policy](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-endpoints_3e1e79a3)

---

*Project from [NextWork](http://nextwork.ai/projects/aws-networks-endpoints)*
