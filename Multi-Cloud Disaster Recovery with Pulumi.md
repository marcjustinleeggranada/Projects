<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Multi-Cloud Disaster Recovery with Pulumi

**Project Link:** [View Project](http://nextwork.ai/projects/ai-disaster-recovery-pulumi)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

My app could survive losing an AWS (Amazon Web Services) region, but not losing AWS. So I added a backup on GCP (Google Cloud Platform) and moved the whole setup into code with Pulumi.

## Bringing in what already existed

I started a TypeScript project with a stack called `dev`:

```bash
pulumi new aws-typescript
```

![Creating the multi-region-app-infra project with a dev stack](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-disaster-recovery-pulumi_k5j9m2v7)

My App Runner services were already live and I didn't want to rebuild them. `pulumi import` adopts them instead: give it a service's ARN (Amazon Resource Name) and it generates the code, which I pasted into `index.ts`.

`pulumi preview` shows whether the code matches what's running. This one didn't match completely. It wanted to update the source configuration on my second App Runner service.

![pulumi preview showing 1 resource to update and 3 unchanged](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-disaster-recovery-pulumi_x4c7z1y9)

## Adding Google Cloud

I deployed the same app to Cloud Run, Google's version of App Runner, using `gcloud run deploy` with `--source`. It builds the container from the code, so I didn't have to.

The app checks for `K_SERVICE`, a variable Cloud Run sets, to know where it is. `/api/region` answered "Hello from GCP Cloud Run!".

![Hello from GCP Cloud Run! in the browser](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-disaster-recovery-pulumi_q3r7t1u5)

I imported that into Pulumi too. Now one `index.ts` covers both App Runner services, the CloudFront distribution and Cloud Run. This preview was clean: 5 unchanged.

![pulumi preview showing 5 resources unchanged](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-disaster-recovery-pulumi_a1b5c8e3)

## Failing over to another cloud

In the CloudFront origin group, I kept `us-east-1` as the primary and made Cloud Run the secondary. It fails over on 404, 500, 502, 503 and 504.

![Origin group with us-east-1 first and gcp-cloud-run second](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-disaster-recovery-pulumi_g5h8j3k7)

I paused `us-east-1` and opened the same CloudFront address. It said "Hello from GCP Cloud Run!". Same link, different cloud provider.

![The CloudFront address answering from GCP Cloud Run](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-disaster-recovery-pulumi_r2s5t8u1)

## A dashboard

Last, I added a CloudWatch dashboard to keep an eye on it. The Pulumi code for it was generated, and I deployed it with `pulumi up`. The screenshot shows active instances over a 3-hour window.

![CloudWatch dashboard with an ActiveInstances graph](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-disaster-recovery-pulumi_j8k2l5m9)

---

*Project from [NextWork](http://nextwork.ai/projects/ai-disaster-recovery-pulumi)*
