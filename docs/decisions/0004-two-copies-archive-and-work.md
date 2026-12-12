# 0004 - Keep two copies of each GitHub repository

Date: 2026-12-12
Status: Accepted

## Context

GitHub is my main place for code and my public showcase. I want my home
GitLab to help me in two different situations:

1. **I lose something on GitHub by mistake.** For example, I delete a
   branch or overwrite history with a force push. I want to get the old
   version back.
2. **GitHub is down.** I want to keep working on an up-to-date copy of
   my code.

These two needs pull in different directions. A backup must never lose
anything, so it must not copy deletions. A working copy must be the same
as GitHub, so it must copy deletions too.

## Options

A) One copy, made with `git push --mirror`.
   It is the same as GitHub, but if I delete something on GitHub, it is
   deleted in the copy too. It is not a real backup.

B) One copy, made with a normal push (`--all` and `--tags`).
   It never deletes anything, but deleted branches stay forever, so it is
   not the same as GitHub. Working on it would be confusing.

C) Two copies, each with one job.

## Decision

Use option C. Each GitHub repository has two projects on GitLab:

| GitLab group     | Job                        | How it is updated                      |
|------------------|----------------------------|----------------------------------------|
| `github-archive` | Backup. Never deletes.     | `git push --all` and `git push --tags` |
| `github-work`    | Same as GitHub. For work.  | `git push --mirror`                    |

## Reason

- With one job for each copy, each copy can follow simple rules.
- A normal push only adds and moves forward. It never deletes branches
  that are missing on the source, and it refuses to overwrite history.
  This is exactly what a backup needs.
- `git push --mirror` makes the target the same as the source: it adds,
  overwrites and deletes. This is exactly what a working copy needs.
- I tested both in step 4. When I deleted a branch on GitHub, it was
  deleted in `github-work` and it stayed in `github-archive`.
  See [build log 04](../build-log/04-mirror-and-archive-copies.md).

## Open problems

These must be solved before the sync is automatic (step 7):

1. **Force push and the archive.** If a branch on GitHub gets a force
   push, a normal push to the archive is rejected. The old version is
   safe, but this branch is never updated in the archive again.
   Idea: save the old version under a backup name first, then update the
   branch.

2. **Work done while GitHub is down.** If I commit to `github-work`
   while GitHub is down, the next `git push --mirror` from GitHub will
   overwrite these commits. The sync must send my work back to GitHub
   first, before it mirrors GitHub again.

## Future

Check this decision again when the sync script is written, and update it
with the solutions for the open problems.
