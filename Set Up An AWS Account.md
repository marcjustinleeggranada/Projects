<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Set Up An AWS Account

**Project Link:** [View Project](http://nextwork.ai/projects/aws-account-setup)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I set up my own AWS (Amazon Web Services) account, with billing alerts and MFA (Multi-Factor Authentication) turned on before building anything in it. It took about 20 minutes. The hardest part was finding my way between the different sections of the console.

![AWS Console Home showing $120.00 in credits, 181 days remaining and $0.00 spent this month](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-account-setup_r6s1t7u3)

## Creating the account

Signing up meant verifying my Gmail address, setting a password, picking an account plan and adding a payment method. AWS asks for payment details up front to check there's a real person behind the account. I went with the Basic support plan, which covers the documentation, forums and Trusted Advisor checks.

The first login is the root user, and it can do anything in the account. If someone gets that password, they have the master key, so I gave it a strong one.

## Billing alerts

I didn't want a practice project to turn into a bill. I turned on Free Tier alerts, which email me at 85% of a limit, so I have time to shut something down before I get charged.

As a second safety net I made a CloudWatch alarm on estimated charges. It goes off once they reach 1.

![CloudWatch alarm in the OK state with the condition EstimatedCharges >= 1 for 1 datapoint within 6 hours](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-account-setup_j6k1l7m3)

## MFA on the root user

I paired the root user with Google Authenticator. Logging in now needs the password plus a 6-digit code that keeps changing, so a leaked password isn't enough by itself.

The IAM (Identity and Access Management) dashboard shows no open security recommendations: the root user has MFA and no active access keys.

![IAM dashboard with green checks for root user MFA and no active root access keys](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-account-setup_e3f7g2h8)

---

*Project from [NextWork](http://nextwork.ai/projects/aws-account-setup)*
