# 0003 - Keep a build log

Date: 2026-12-12
Status: Accepted

## Context

Decision records explain why I made a choice. They do not explain how I
built the setup step by step, or what went wrong on the way.

Some setup steps are not in the repository files, for example Tailscale
Serve rules, GitLab admin settings and the SSH config on my laptop.
Without notes, it is hard to remember them or to set up the server again.

## Options

A) Write everything in the README.
B) Keep a build log with one file for each step in `docs/build-log/`.
C) Keep personal notes outside the repository.

## Decision

Use option B. Each file has the same parts: Goal, Steps, Problems and
fixes, What I learned.

## Reason

Small files for each step are easier to write and read than one long
README. The log also shows the problems I had and how I fixed them, so it
is useful for my portfolio. Personal notes outside the repository can get
lost and other people cannot see them.

The README will be written later, when the project is more complete.

## Future

Check again when the project is complete. Parts of the log may move into
the README as setup instructions.
