<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Git Branching and Rebasing

**Project Link:** [View Project](https://nextwork.ai/projects/91663bbf-e290-4b23-a79a-b5ecb09d033a)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I practiced the parts of Git that usually go wrong: conflicts, rebasing, and cleaning up messy commits. It took about 2 hours. At one point I lost a commit during an interactive rebase and had to get it back with `git reflog`.

## A conflict on purpose

I added `conflict-practice.md` on `main` first, so both branches would start from the same file.

![Pushing conflict-practice.md to main](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/91663bbf-e290-4b23-a79a-b5ecb09d033a_41zr0tj6)

Then I made `branch-a` and `branch-b`, changed the same line in both, and merged them. Git marks a conflict like this:

- `<<<<<<<` starts my version
- `=======` separates the two
- `>>>>>>>` ends the incoming version

I kept both sections, workflow and tools.

![Log showing the resolved conflict between branch-a and branch-b](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/91663bbf-e290-4b23-a79a-b5ecb09d033a_n45dts6x)

## Rebase

A merge joins two branches with an extra commit. A rebase takes my commits and replays them on top of the latest `main`, so the history stays in one straight line.

I made a feature branch, added commits to `main` as if a teammate had pushed them, then rebased and merged. It was a fast-forward, with no merge commit.

![Pushing main after the rebase](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/91663bbf-e290-4b23-a79a-b5ecb09d033a_wycjar4n)

I'd rebase my own branch before sharing it.

## Cleaning up commits

Interactive rebase lets you edit your commits before anyone sees them. I used two commands:

- `reword` changes the message and keeps the changes.
- `squash` folds a commit into the one before it.

After that, a normal push gets rejected, because my history no longer matches GitHub's. I used `--force-with-lease`. It overwrites the remote branch, but only if nobody else has pushed to it in the meantime.

![Diff of conflict-practice.md with new lines about interactive rebase and stash](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/91663bbf-e290-4b23-a79a-b5ecb09d033a_prbtm81h)

## Stash

`git stash` puts unfinished work aside so you can switch branches without committing it. `git stash pop` brings it back.

I ran `git add .` afterwards and a stray file called `tash list` went into the commit with it. You can see it in the output.

![Commit output listing the stray "tash list" file](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/91663bbf-e290-4b23-a79a-b5ecb09d033a_otnu1qbf)

Next I want to connect these branches to a CI/CD (Continuous Integration and Continuous Delivery) pipeline.

---

*Project from [NextWork](https://nextwork.ai/projects/91663bbf-e290-4b23-a79a-b5ecb09d033a)*
