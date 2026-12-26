<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Learn Git Fundamentals

**Project Link:** [View Project](https://nextwork.ai/projects/8bf3bcb5-a70d-418a-9c76-251365f69028)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I learned Git by using it on a small markdown file: commits, branches, a merge conflict I caused on purpose, and a push to GitHub. It took about 45 minutes, and the conflict was the hardest part.

## Setup

I installed Git and checked it from the terminal in my code editor.

![git --version showing 2.47.1 on Windows](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/8bf3bcb5-a70d-418a-9c76-251365f69028_ryyzlsf8)

Then I set my name and email. I used `--global` so it applies to every repo on my computer, and the same email as my GitHub account so my commits get linked to my profile.

The project is one folder, `git-learning-log`, with one file in it.

![The git-learning-log folder and learning-log.md](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/8bf3bcb5-a70d-418a-9c76-251365f69028_d6lm2bxt)

## First commits

`git add` picks what goes into the next snapshot. `git commit` saves it. I made two.

![Clean git status and a log with two commits](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/8bf3bcb5-a70d-418a-9c76-251365f69028_blkivqea)

## Breaking it on purpose

I made a branch called `add-resources` and changed the same lines there and on the main branch.

![Log for the add-resources branch, two commits ahead of master](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/8bf3bcb5-a70d-418a-9c76-251365f69028_drz4zcda)

When I merged them, Git stopped. Both versions had changed the same line and it couldn't pick one. It marks the spot in the file: my current branch under `HEAD`, the incoming one below it.

I read through both, kept what I wanted, deleted the markers and committed.

![Log with the merge commit on top](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/8bf3bcb5-a70d-418a-9c76-251365f69028_0e34g9cu)

## On GitHub

I made a public repo, added it as the remote so Git knew where to send things, and pushed.

![All five commits on GitHub](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/8bf3bcb5-a70d-418a-9c76-251365f69028_l5jsusg6)

I also made a profile README with the same three commands: add, commit, push.

![My GitHub profile README](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/8bf3bcb5-a70d-418a-9c76-251365f69028_5y2qcn3e)

Next I want to try Docker and CI/CD (Continuous Integration and Continuous Delivery).

---

*Project from [NextWork](https://nextwork.ai/projects/8bf3bcb5-a70d-418a-9c76-251365f69028)*
