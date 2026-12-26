<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Infrastructure as Code with CloudFormation

**Project Link:** [View Project](http://nextwork.ai/projects/aws-devops-cloudformation-updated)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I had set up all my CI/CD (Continuous Integration and Continuous Delivery) resources by clicking around AWS (Amazon Web Services). I turned them into one CloudFormation template, deleted the originals and tried to rebuild everything from the file. It took about 2 hours and three tries.

This is part six of the series.

## Getting a template

I didn't write it from scratch. CloudFormation has an IaC (Infrastructure as Code) generator that scans your account and writes a template from what it finds.

![Generated nextwork-devops-cicd template](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-cloudformation-updated_0495b046)

It couldn't include everything. My CodeBuild project and my CodeDeploy deployment group were left out.

## First try: rolled back

I deleted my original resources first, because names would clash. Then I deployed the template, and it failed and undid itself.

![First deployment timeline, with resources failing and rolling back](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-cloudformation-updated_f56730fd)

The problem was order. My IAM (Identity and Access Management) policies attach to roles, and CloudFormation was creating them before the roles existed.

`DependsOn` fixes that by making one resource wait for another. I added it to four policies.

![A CodeBuild policy with a DependsOn line pointing to its role](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-cloudformation-updated_f0df8018)

## Second try: going in circles

It failed again, this time with a circular dependency. My role listed its policies, and now those policies were waiting for the role. Neither could go first.

![Second deployment failing and rolling back](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-cloudformation-updated_e6fd85ed)

I had caused half of that myself by adding `DependsOn`. I deleted the five lines under `ManagedPolicyArns` in the role. The policies already know which role they attach to, so the role doesn't need to list them.

## Third try

It worked. The Resources tab listed 12 resources, all created from the template.

![NextWorkDevOpsProject3 stack with 12 resources](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-cloudformation-updated_bd8b836b)

Next, I connect all the pieces with CodePipeline.

---

*Project from [NextWork](http://nextwork.ai/projects/aws-devops-cloudformation-updated)*
