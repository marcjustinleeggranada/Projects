<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Cloud Security with AWS IAM

**Project Link:** [View Project](http://nextwork.ai/projects/aws-security-iam)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

The setup: a new intern needs to work on the development server but must not touch production. I used IAM (Identity and Access Management) on AWS (Amazon Web Services) to enforce that, then logged in as the intern and tried to break it.

It took about an hour. The tricky part was the policy condition that limits actions by tag. The best part was watching production refuse to stop.

## Two servers, two tags

I launched two EC2 (Elastic Compute Cloud) instances and tagged each one:

| Name | Env |
|---|---|
| `nextwork-dev-Granada` | `development` |
| `nextwork-prod-Granada` | `production` |

The `Env` tag is what the policy checks, so it's doing the real work here.

![Launching the nextwork-dev-Granada instance in the EC2 console](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-security-iam_2e0e5a5d?v=2)

## The policy

I wrote it in JSON (JavaScript Object Notation) instead of using the visual editor, starting from a policy document I could paste in and check line by line. It has three statements:

- Allow every EC2 action, but only on resources tagged `Env = development`.
- Allow `ec2:Describe*` on everything, so the intern can see all the instances.
- Deny `ec2:CreateTags` and `ec2:DeleteTags` everywhere.

The last one closes a loophole. Without it, the intern could retag the production server as development and get full access.

![The JSON policy with its two Allow statements and one Deny statement](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-security-iam_1c864649?v=2)

## The intern's login

I gave the account an alias so the sign-in link isn't built on a 12-digit account ID. That took about 2 minutes. The link is now `https://nextwork-alias-granada.signin.aws.amazon.com/console/`.

![Banner confirming the alias nextwork-alias-granada was created](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-security-iam_0eb4439b?v=2)

Then I made a user group called `nextwork-dev-group`, attached the policy to the group, and added the user `nextworkdevgranada` to it. The next intern just gets added to the group.

![New IAM user created, with its console sign-in details](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-security-iam_6f2ab446?v=2)

## Trying to break it

I signed in as the intern in a private browser window. Several dashboard panels said "Access denied" right away, which makes sense since the policy only covers EC2.

Stopping production failed. The error says no identity-based policy allows `ec2:StopInstances` on that instance.

![Red banner: Failed to stop the instance, not authorized to perform ec2:StopInstances](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-security-iam_0e7a9d6a?v=2)

Stopping development worked.

![Green banner: Successfully initiated stopping of the development instance](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-security-iam_1811801c?v=2)

## Checking without logging in

I also tried the IAM Policy Simulator, which tests permissions without touching a live server. I had to add the `Env` tag to the simulation's context first, because the policy depends on it. After that, stopping instances came back allowed for development and denied for production.

The screenshot is from the setup, before I hit Run Simulation.

![IAM Policy Simulator set up for nextworkdevgranada with StopInstances and DeleteTags selected](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-security-iam_069d8a621?v=2)

---

*Project from [NextWork](http://nextwork.ai/projects/aws-security-iam)*
