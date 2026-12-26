<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Set Up a Web App in the Cloud

**Project Link:** [View Project](http://nextwork.ai/projects/aws-devops-vscode)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I set up a server on AWS (Amazon Web Services), connected my code editor to it, and generated a basic Java web app there. It took about 2 hours, and a good part of that went to an SSH (Secure Shell) connection that kept timing out.

This is part one of my CI/CD (Continuous Integration and Continuous Delivery) series. Later parts build, test and deploy this app automatically.

## The server

I launched an EC2 (Elastic Compute Cloud) instance and made a key pair for it. AWS keeps the public half and I download the private half, `nextwork-keypair.pem`.

![nextwork-keypair.pem saved in my DevOps folder](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-vscode_7852fbf3)

I used VS Code (Visual Studio Code) as my editor and ran everything from its terminal.

![VS Code freshly installed with no folder open](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-vscode_53d05e68)

## Locking down the key

The key file has to be readable only by me. On Windows that's `icacls`:

```powershell
icacls "nextwork-keypair.pem" /reset
icacls "nextwork-keypair.pem" /grant:r "justin:R"
icacls "nextwork-keypair.pem" /inheritance:r
```

![The three icacls commands, each processing the file successfully](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-vscode_9328ada1)

## The timeout

SSH still timed out. My home internet changes its IP (Internet Protocol) address, and the security group only allowed the old one. I loosened the rule temporarily to get in.

I also learned that limiting SSH to my own IP blocks EC2 Instance Connect. That tool connects from AWS's servers, not from my laptop.

```bash
ssh -i "C:\Users\Justin\Desktop\DevOps\nextwork-keypair.pem" ec2-user@ec2-13-250-29-29.ap-southeast-1.compute.amazonaws.com
```

![Connected to the Amazon Linux 2023 server](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-vscode_e3069dca)

## Generating the app

I installed Amazon Corretto 8, which is a version of Java, and Apache Maven. Maven needs Java to run. It handles the builds and dependencies, and it can start a project from a template, so I ran `mvn archetype:generate` with `maven-archetype-webapp`.

![Maven finishing with BUILD SUCCESS in 13.490 seconds](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-vscode_2939cf01)

## Editing it from my laptop

The Remote - SSH extension opens the server's files in VS Code as if they were local. It needs a host name, a user and the path to the key.

![Project files on the server: src, webapp, index.jsp and pom.xml](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-vscode_45f91fd7)

`pom.xml` holds the build settings and `src/main/webapp` holds the pages. I changed `index.jsp` to greet me by name and saved it straight to the server.

![index.jsp edited to say Hello MARC!](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-vscode_7a1de541)

Next, I'm putting this code on GitHub.

---

*Project from [NextWork](http://nextwork.ai/projects/aws-devops-vscode)*
