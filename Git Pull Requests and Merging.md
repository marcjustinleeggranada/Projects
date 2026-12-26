<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Git Pull Requests and Merging

**Project Link:** [View Project](https://nextwork.ai/projects/3ac00a14-cbfc-476a-9a2f-2d9b678880b9)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I took two small changes through the full GitHub flow: issue, branch, PR (pull request), merge, cleanup. I merged each one a different way to compare them. It took about 90 minutes, and the merge strategies were the hardest part to get straight.

## Starting with an issue

I synced my local repo first, then opened Issue #2: add a Resources section to `learning-log.md`.

![Issue #2, Add a Resources section to learning-log.md](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/3ac00a14-cbfc-476a-9a2f-2d9b678880b9_uqfpmygx)

## The first PR

I made a branch for the issue, added the section, pushed it and opened a PR.

![The PR diff for learning-log.md with the new Resources section](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/3ac00a14-cbfc-476a-9a2f-2d9b678880b9_680ahudm)

I put "Closes #2" in the PR body. That links it to the issue, and GitHub closes the issue once the PR is merged.

I used the default merge commit, and Issue #2 closed by itself. Then I pulled the changes and deleted the branch both locally and on GitHub.

![Issue #2 in the closed list](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/3ac00a14-cbfc-476a-9a2f-2d9b678880b9_hh6gr5ka)

## The second PR, squashed

Next was Issue #4, adding a Next Steps section.

![Issue #4, Add Next Steps section to learning log](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/3ac00a14-cbfc-476a-9a2f-2d9b678880b9_lwk6giz0)

This time I made several small commits on the branch and used a squash merge, which turns them all into one commit on `main`. The history is a lot easier to read.

![Local branches after the merge, back on main](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/3ac00a14-cbfc-476a-9a2f-2d9b678880b9_0vuuamlc)

## A template for every PR

I also added a PR template, so each new PR starts with a description, the related issue, the type of change and a checklist.

![New PR pre-filled with the template](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/3ac00a14-cbfc-476a-9a2f-2d9b678880b9_03nvz0yg)

It has to be on the default branch, because that's the only place GitHub looks for it. On an unmerged branch, the template does nothing.

Next I want to learn CI/CD (Continuous Integration and Continuous Delivery), so merging can kick off a deployment.

---

*Project from [NextWork](https://nextwork.ai/projects/3ac00a14-cbfc-476a-9a2f-2d9b678880b9)*
