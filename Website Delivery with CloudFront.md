<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Website Delivery with CloudFront

**Project Link:** [View Project](http://nextwork.ai/projects/aws-networks-cloudfront)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I put a small website in an S3 (Simple Storage Service) bucket on AWS (Amazon Web Services) and served it two ways: through CloudFront, and straight from S3. It took about 60 minutes, and both of them greeted me with "Access Denied".

## The site

Three files: `index.html`, `style.css` and `script.js`. I opened the page on my laptop first to check it worked, then uploaded everything.

![index.html, style.css and script.js uploaded to the bucket](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-cloudfront_qgo7wcd3)

## Adding CloudFront

CloudFront is a CDN (Content Delivery Network). It keeps copies of the site in locations around the world and serves each visitor from the nearest one. It doesn't store the originals, so my bucket is the origin it pulls from.

I set `index.html` as the default root object, so the bare address opens the page.

![CloudFront distribution review page with the S3 bucket as its origin](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-cloudfront_qgo7wcdt)

## Access denied, part one

I opened the CloudFront address and got this:

![AccessDenied error in the browser](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-cloudfront_egrhntyu)

My origin access was set to Public, which sounds like it should work. It doesn't change the bucket, though, and S3 objects are private by default. CloudFront wasn't allowed to read them.

I didn't want to make the bucket public, so I set up OAC (Origin Access Control). It lets CloudFront identify itself to S3 while the bucket stays private. OAC doesn't grant access alone, so I also copied the policy CloudFront gave me into the bucket. It only allows requests from my distribution.

![Bucket policy allowing only my CloudFront distribution to read objects](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-cloudfront_eg98ntyu)

Then the page loaded.

![The site loading, with a User Information form](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-cloudfront_1dddddwe)

## Access denied, part two

For comparison I turned on S3 static website hosting and got denied again. This one needs the files to be public.

I added a public read policy to the bucket. Still denied. Turns out Block Public Access was on, and it overrides the bucket policy. I turned it off and the site loaded.

## Which one I'd use

CloudFront. With S3 hosting I had to open the bucket to everyone. With CloudFront it stays private.

CloudFront was also faster, since S3 only serves from the one region the bucket is in. My CloudFront page loaded in 145 ms (milliseconds).

![Browser network tab showing the CloudFront page loading in 145 ms](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-networks-cloudfront_12verpuh)

---

*Project from [NextWork](http://nextwork.ai/projects/aws-networks-cloudfront)*
