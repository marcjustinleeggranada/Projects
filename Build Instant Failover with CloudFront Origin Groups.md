<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build Instant Failover with CloudFront Origin Groups

**Project Link:** [View Project](http://nextwork.ai/projects/ai-disaster-recovery-failover)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

My app already ran in two AWS (Amazon Web Services) regions, but if one died, nothing would send people to the other. I used CloudFront to do that automatically, then paused a region to see if it worked. It took about 2 days in total, and the alarm at the end gave me more trouble than the failover.

## The starting point

From the [multi-region project](<Build Multi-Region Apps on AWS.md>), I had the same app on App Runner in `us-east-1` and `us-west-2`. I created a CloudFront distribution at `dnl8qyld5hvcd.cloudfront.net` with `us-east-1` as its origin. It's set to HTTPS (Hypertext Transfer Protocol Secure) only, because that's all App Runner accepts.

![CloudFront distributions list with the new distribution selected](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-disaster-recovery-failover_n4p8r2t6)

## The origin group

I added `us-west-2` as a second origin and put both in an origin group. CloudFront tries the first one, and if it gets an error from my list, it asks the second.

My list is 404, 500, 502, 503 and 504. The 404 is easy to miss. A paused App Runner service returns a 404, not a 5xx, so without it CloudFront would never fail over in my test.

![Origin group with two App Runner origins and failover on 404, 500, 502, 503 and 504](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-disaster-recovery-failover_e7f3g9h1)

## Breaking it on purpose

The page shows the round-trip time to each region in ms (milliseconds):

| | us-west-2 | us-east-1 |
|---|---|---|
| Both running | 975.3 | 1050.3 |
| `us-east-1` paused | 739.1 | ERROR (Failed to fetch) |
| `us-east-1` resumed | 777.3 | 1024.6 |

I paused `us-east-1`, and within about 30 seconds the site was being served without it.

![Latency page still loading while us-east-1 shows Failed to fetch](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-disaster-recovery-failover_x3y7z1a5)

When I resumed it, CloudFront picked it up again in about 30 to 60 seconds. I didn't touch any settings either way, and there was no DNS (Domain Name System) change to wait for.

![Latency page after us-east-1 was resumed](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-disaster-recovery-failover_f6g1h5i9)

## Getting told about it

If failover works, nobody notices, including me. So I set a CloudWatch alarm on `4xxErrorRate` above 5% over 5 minutes, with SNS (Simple Notification Service) sending me an email.

![CloudFront-Origin-Failover-Alert alarm in the CloudWatch list](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-disaster-recovery-failover_sm2j7n4r)

It wouldn't fire, for two reasons:

- I had attached the email to the "OK" state instead of "In alarm".
- The origin group was doing its job. Visitors never saw an error, so there was nothing to count.

I fixed the first one, then paused both regions so there was nothing left to fail over to. About 5 minutes later the email arrived: 12.12% against a threshold of 5%.

![Alarm email saying the threshold of 5.0 was crossed at 12.12](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-disaster-recovery-failover_sm4g5l6w)

That also shows the limit of this alarm. It tells me when both regions are failing, not when one quietly fails over.

Next up is the same idea across two cloud providers, using Pulumi.

---

*Project from [NextWork](http://nextwork.ai/projects/ai-disaster-recovery-failover)*
