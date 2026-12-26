<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Continuous Integration with CodeBuild

**Project Link:** [View Project](http://nextwork.ai/projects/aws-devops-codebuild-updated)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I got AWS (Amazon Web Services) to build my Java app for me with CodeBuild, so I don't have to do it by hand on a server. It took about two hours, two failed builds and one change of region.

This is part four of my CI/CD (Continuous Integration and Continuous Delivery) series.

## Changing regions

I started in Singapore and ran into the queue limits there, so I moved everything to `us-east-1`. That was the most annoying part of the project.

![The CodeBuild projects page before I created mine](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-codebuild-updated_fewgrhte)

## The build project

The code comes from my GitHub repo. I connected it with the GitHub App option, which goes through AWS CodeConnections, so there's no token for me to store or rotate.

![GitHub connected through an AWS managed GitHub App](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-codebuild-updated_a7c98e2d)

The rest of the setup:

- Amazon Linux with Java Corretto 8, on a build server that only runs when needed
- output saved as a zip in an S3 (Simple Storage Service) bucket, `nextwork-devops-cicd-marc`
- logs sent to CloudWatch

What comes out is a WAR (Web Application Archive) file, which is the whole app in one package.

## Build one: failed

`YAML_FILE_ERROR`. CodeBuild looks for a `buildspec.yml` in the repo, and I didn't have one. That's the file that tells it what to do, so I added it:

- `install`: set up Java
- `pre_build`: get a CodeArtifact token
- `build`: run `mvn clean install -s settings.xml`
- `post_build`: run `mvn package -s settings.xml`

![buildspec.yml with its four phases and the WAR file as the artifact](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-codebuild-updated_35588a47)

## Build two: also failed

This time it got to the build phase, then couldn't get my packages. My server had permission to read from CodeArtifact, but CodeBuild uses its own role, and that one didn't. I attached `codeartifact-nextwork-consumer-policy` to it.

## Build three

Succeeded.

![Build number 3 with the status Succeeded](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-codebuild-updated_d9cc6191)

`nextwork-devops-cicd-marc.zip` was in the bucket. Next, CodeDeploy puts it on a server.

---

*Project from [NextWork](http://nextwork.ai/projects/aws-devops-codebuild-updated)*
