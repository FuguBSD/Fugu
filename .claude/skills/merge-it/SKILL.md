---
name: merge-it
description:
  Merge the current branch to main without a pull request. Use for a patch-level
  change such as a fix, a chore, a tooling update, or maintenance.
---

<!--
The org pack of FuguBSD/Tooling owns this file. Do not edit a synced
copy. Edit the canonical copy in FuguBSD/Tooling.
-->

# Merge it

Merge a patch-level change to `main` without a pull request.

## Procedure

1. Run `git fetch origin`. Rebase the branch onto `origin/main`.
2. Squash the branch into one commit. Write one Conventional Commit message.
3. Run `make check </dev/null`. It must pass.
4. Push the commit: `git push origin HEAD:main`.
5. Do not delete the branch. `aude remove` owns the branch of a place.
6. When CI runs on `main`, watch it. Fix a failure immediately.
