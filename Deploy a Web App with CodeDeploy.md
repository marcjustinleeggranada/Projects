<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Deploy a Web App with CodeDeploy

**Project Link:** [View Project](http://nextwork.ai/projects/aws-devops-codedeploy-updated)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

My app was built and packaged, but it wasn't running anywhere people could see it. I used CodeDeploy on AWS (Amazon Web Services) to put it on a live server.

## A separate server

I wanted production to be separate from the server I develop on. I used a CloudFormation template to create it, along with its own VPC (Virtual Private Cloud), subnet, route table and internet gateway. If I want it gone, I delete the stack and everything in it goes too.

![CloudFormation stack with 10 resources, including the VPC, subnet and server role](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-codedeploy-updated_val-5)

## Three scripts

CodeDeploy copies the files. The scripts handle everything around that:

- `stop_server.sh` stops Apache and Tomcat. It checks with `pgrep` if they're running first, so it doesn't fail when there's nothing to stop.
- `install_dependencies.sh` installs what the app needs, including Tomcat.
- `start_server.sh` starts both, and sets them to start again if the server reboots.

## appspec.yml

This file tells CodeDeploy where to put the WAR (Web Application Archive) file and when to run each script.

![appspec.yml mapping the WAR file and the three scripts](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-codedeploy-updated_val-12)

I also had to update `buildspec.yml`, so CodeBuild adds `appspec.yml` and the scripts to the zip. CodeDeploy only sees what's in there.

## Telling it where to deploy

A deployment group decides which servers get the app. Mine finds them by tag, `role: webserver`, so I don't have to list any addresses. It matched one server.

![Deployment group showing 1 unique matched instance](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-codedeploy-updated_val-18)

CodeDeploy also needs:

- an IAM (Identity and Access Management) role, so it can work with my servers
- an agent on the server, which checks for new deployments and runs them

![CodeDeploy Agent set to install now and update every 14 days](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-codedeploy-updated_val-20)

I used `CodeDeployDefault.AllAtOnce`, which updates every server at the same time. It's the fastest option and the riskiest, since a bad release hits all of them. I only have one server.

## Going live

I pointed the deployment at the zip in my S3 (Simple Storage Service) bucket and ran it. Then I opened the server's public address, and there was my page.

![The live page saying Hello marc! This is my NextWork web application working!](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-codedeploy-updated_val-27)

---

*Project from [NextWork](http://nextwork.ai/projects/aws-devops-codedeploy-updated)*
