<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Git Undo, Recovery, and Debugging

**Project Link:** [View Project](https://nextwork.ai/projects/2a174c0b-492b-472c-b8de-11c58f71253a)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I made mistakes in Git on purpose and then fixed them: bad commits, a deleted commit, and a bug hidden somewhere in the history. It took about 90 minutes. Getting the lost commit back was the best part.

## Something to break

I cloned my `git-learning-log` repo and added `undo-practice.md`.

![undo-practice.md on GitHub](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/2a174c0b-492b-472c-b8de-11c58f71253a_g1082umq)

Then I added four sections, one commit each. With small commits, I can undo one without touching the others.

![Log with a separate commit for each section](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/2a174c0b-492b-472c-b8de-11c58f71253a_rxiot185)

## Undoing a commit

There are two ways, and it depends on who has seen it.

- `git reset` moves the branch back as if the commit never happened. I used it on a commit I hadn't pushed.
- `git revert` adds a new commit that does the opposite. I used it on "Add incorrect workflow note", which was already on GitHub.

Using reset on something you've shared rewrites history other people already have.

![Log with the bad commit and its revert, both still there](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/2a174c0b-492b-472c-b8de-11c58f71253a_g4cvohgl)

## Losing a commit

I committed a new section, then deleted it with a hard reset. `git log` had no trace of it.

`git reflog` did. It records every place `HEAD` has been, including commits no branch points to anymore. Mine was `ffe3096`.

![git reflog still listing the deleted commit ffe3096](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/2a174c0b-492b-472c-b8de-11c58f71253a_k4mtf1ce)

I made a branch from it and merged that back:

```bash
git branch recover-bisect-section ffe3096
git merge recover-bisect-section
```

The push right after failed because it couldn't reach GitHub, but the commit was safe.

![The recovered section, the merge, and the failed push](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/2a174c0b-492b-472c-b8de-11c58f71253a_quljmadv)

## Taking one fix

My `feature/new-docs` branch had a typo fix stuck between two unfinished commits. Merging would have brought all of it. `git cherry-pick` copied only the fix to `main`.

![The feature branch, with the typo fix between two other commits](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/2a174c0b-492b-472c-b8de-11c58f71253a_glkgbt5x)

## Finding a bug

`git bisect` finds the commit that broke something. You give it a good commit and a bad one, and it keeps checking the middle. It pointed to "Add logging config" after a few tests.

## Tagging a version

Last, I tagged `v1.0`. An annotated tag saves who made it, when and why, so it's the one to use for releases. A lightweight tag is only a name for a commit.

![The v1.0 tag on GitHub](https://nextwork.ai/mischievous_gray_loyal_tuke/uploads/2a174c0b-492b-472c-b8de-11c58f71253a_2r1c7yrq)

Next up: Docker and CI/CD (Continuous Integration and Continuous Delivery).

---

*Project from [NextWork](https://nextwork.ai/projects/2a174c0b-492b-472c-b8de-11c58f71253a)*
