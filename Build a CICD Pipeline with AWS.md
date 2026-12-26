<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build a CI/CD Pipeline with AWS

**Project Link:** [View Project](http://nextwork.ai/projects/aws-devops-codepipeline-updated)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I had all the pieces: code on GitHub, builds in CodeBuild, deployments in CodeDeploy. I was still starting each one myself. CodePipeline on AWS (Amazon Web Services) connects them, so now one push does everything. It took about 3 hours.

This is what the CI/CD (Continuous Integration and Continuous Delivery) series was building up to.

![The CodePipeline start page](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-codepipeline-updated_gdnhtm)

## How it handles two pushes at once

I picked Superseded mode. If I push again while an older run is still going, the newer one takes over. The other modes put runs in a queue or run them side by side.

## Three stages

Source watches the `master` branch of my repo. GitHub sends a webhook on every push, so the pipeline doesn't have to keep checking.

![Source stage connected to nextwork-web-project on master](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-codepipeline-updated_sergt)

Build passes that code to my existing CodeBuild project, `nextwork-devops-cicd`.

![Build stage using CodeBuild with SourceArtifact as its input](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-codepipeline-updated_j1k2l3m4)

Deploy gives the result to CodeDeploy. I turned on automatic rollback, so a failed deployment goes back to the last version that worked.

![Deploy stage using CodeDeploy with automatic rollback on](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-codepipeline-updated_m4n5o6p7)

![The pipeline running, with Source done and Build in progress](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-codepipeline-updated_fbdetger)

## What went wrong

The CodeDeploy agent. I had trouble installing it on the server, and my deployment was also targeting the wrong EC2 (Elastic Compute Cloud) instance. I knew it was fixed when the agent's logs showed it polling with a 200 status code.

## The test

I added a line to `index.jsp`, pushed it to `master` and didn't touch anything else. The pipeline started by itself, and my commit message showed up on each stage as it moved along.

Then I refreshed the page, and the new line was there.

![The live page with the new line deployed by CodePipeline](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-codepipeline-updated_e1f2g3h4)

---

*Project from [NextWork](http://nextwork.ai/projects/aws-devops-codepipeline-updated)*
