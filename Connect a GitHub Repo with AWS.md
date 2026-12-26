<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Connect a GitHub Repo with AWS

**Project Link:** [View Project](http://nextwork.ai/projects/aws-devops-github)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

My web app only existed on one server, so I put it on GitHub. It took about 1.5 hours. Git was the easy part. Logging in was not.

This is part two of my CI/CD (Continuous Integration and Continuous Delivery) series.

## Installing Git

On the EC2 (Elastic Compute Cloud) server:

```bash
sudo yum update -y
sudo yum install git -y
```

![Git 2.50.1 installed on the server](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-github_dd9d254e)

I made an empty repo on GitHub called `nextwork-web-project`.

![The new, empty nextwork-web-project repo](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-github_efaadbf7)

Then I ran `git init` in the project folder to start tracking it.

![git init output, with master as the starting branch](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-github_7bf21bae)

## The first push

Three commands got the code from the server to GitHub:

- `git add .` stages the files for the next commit.
- `git commit -m "..."` saves a snapshot locally.
- `git push -u origin master` uploads it. With `-u`, Git remembers the branch, so later it's only `git push`.

## Why my password didn't work

GitHub rejected my password. It stopped accepting passwords for Git over HTTPS (Hypertext Transfer Protocol Secure), so I needed a PAT (Personal Access Token) instead. I made a classic one that expires in 7 days.

![Creating a classic personal access token with a 7-day expiration](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-github_fa11169d)

I still hit a 403 permission error and had to sort out the token's scopes. It needs `repo`.

## Who made this commit?

`git log` shows the commit, the date and the author. Mine said "EC2 Default User", because the server didn't know my name yet. Git takes the name and email from its own settings, not from GitHub.

![git log showing EC2 Default User as the author](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-github_9a27ee3b)

## A second change

I added a line to `index.jsp` and saved it, and nothing changed on GitHub. Saving only touches the copy on the server. After add, commit and push, it showed up.

![index.jsp on GitHub with the commit "Add new line to index.jsp"](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-devops-github_6becb2bc)

Next is CodeArtifact, for the app's dependencies.

---

*Project from [NextWork](http://nextwork.ai/projects/aws-devops-github)*
