<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build Multi-Region Apps on AWS

**Project Link:** [View Project](http://nextwork.ai/projects/ai-disaster-recovery-multiregion)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I deployed the same small app to two AWS (Amazon Web Services) regions, so one can keep running if the other goes down. It took about 2 hours. The GitHub connections were the annoying part: I ran into errors with existing connection names, and the sign-in popup gave me problems.

## The app

It's a tiny Node.js Express app: `index.js` and `package.json`. I pushed it to GitHub so AWS could deploy from there.

![The multi-region-app repo with index.js and package.json](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-disaster-recovery-multiregion_s1b8m3p9)

## First region

I used App Runner in `us-east-1`. You point it at a repo and it handles the build, the public address, HTTPS (Hypertext Transfer Protocol Secure), load balancing and scaling. It also redeploys on every push.

Once the status said Running, I opened the address and got "Hello from AWS!".

![Hello from AWS! in the browser from us-east-1](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-disaster-recovery-multiregion_s1d6r9t4)

## Second region

Then the same thing in `us-west-2`. I expected to reuse my GitHub connection, but it wasn't there. AWS resources belong to one region, so `github-connection-east` doesn't exist in the west. I made `github-connection-west`.

![Both regions open side by side, each saying Hello from AWS!](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-disaster-recovery-multiregion_s2c5n2r8)

## Telling them apart

Both pages said the same thing, so I couldn't tell which region was answering. App Runner already sets an `AWS_REGION` environment variable, so I changed `index.js` to read it. One push updated both regions.

![Hello from us-east-1! and Hello from us-west-2! side by side](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-disaster-recovery-multiregion_s3c7n1p4)

I'll need this for failover. When traffic moves, the page tells me where it went.

## How far away are they?

I added a page that times a round trip to each region. From the Philippines:

- `us-east-1` (Virginia): 1.18 seconds
- `us-west-2` (Oregon): 223 ms (milliseconds)

Oregon is closer, so that run came out over 80% faster. It isn't always that clean. In the screenshot from another run, `us-west-2` took 9,973 ms from one page and 3,720 ms from the other.

![Latency pages from both regions with very different timings](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-disaster-recovery-multiregion_sm4r8t2w)

Next is CloudFront origin groups, so traffic switches regions by itself.

---

*Project from [NextWork](http://nextwork.ai/projects/ai-disaster-recovery-multiregion)*
