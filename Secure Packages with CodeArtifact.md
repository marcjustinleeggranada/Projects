<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Secure Packages with CodeArtifact

**Project Link:** [View Project](http://nextwork.ai/projects/aws-devops-codeartifact-updated)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

My Java app pulls its packages from the public internet. I put a private repository in between, using CodeArtifact on AWS (Amazon Web Services), so the packages come from a place I control. It took about two hours. The hardest part was understanding how Maven logs in to it.

This is part three of my CI/CD (Continuous Integration and Continuous Delivery) series.

## The repository

I created `nextwork-devops-cicd` inside a domain called `nextwork`. A domain groups repositories so they can share packages and rules.

Its upstream is Maven Central. If my repository doesn't have a package, it gets it from there and keeps a copy.

![Package flow from Maven Central to nextwork-devops-cicd](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-codeartifact-updated_n4o5p6q7)

## The token error

Maven needs a temporary token to get in. I asked for one from my EC2 (Elastic Compute Cloud) server and got an error, because a new server isn't allowed to use any other AWS service.

I fixed it with an IAM (Identity and Access Management) policy, attached to a role, attached to the server. The policy lets it:

- get a token
- find the repository's address
- read packages

The role's credentials are temporary and rotate by themselves, so no keys are saved on the server.

![IAM policy allowing token, endpoint and read access to CodeArtifact](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-codeartifact-updated_23rp7q8r9)

## Pointing Maven at it

`settings.xml` tells Maven to use my repository for everything. The token isn't written in the file. Maven reads it from an environment variable, `CODEARTIFACT_AUTH_TOKEN`.

![settings.xml with the CodeArtifact address and the token variable](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-codeartifact-updated_c17eace8)

## Did it work?

I compiled the app with those settings, then opened the repository in the console. It had been empty before. Now it was full of Maven packages like `junit` and `log4j`, pulled in from Maven Central during the build.

![CodeArtifact listing the cached Maven packages](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-codeartifact-updated_1d79e699)

Next up, CodeBuild does the building.

---

*Project from [NextWork](http://nextwork.ai/projects/aws-devops-codeartifact-updated)*
