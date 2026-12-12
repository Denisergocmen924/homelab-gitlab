# 01 - Preparation

## Goal

Check that the home server is ready for GitLab and create the project
repository.

## Steps

Checks on the home server:

```bash
docker compose version   # Docker Compose is installed
groups                   # my user is in the "docker" group
df -h /                  # free disk space (about 400 GB)
tailscale status --json  # "Self" > "DNSName" is the server's Tailscale name
```

In the Tailscale admin console, MagicDNS and HTTPS Certificates are on.

Then I created the repository on my laptop:

```bash
mkdir homelab-gitlab && cd homelab-gitlab
git init
# .gitignore: .env and data/
git add .gitignore
git commit -m "Add .gitignore for secrets and data"
git remote add origin <github-repo-url>
git push -u origin main
```

Workflow: I write and commit on my laptop, push to GitHub, and the home
server only pulls.

## Problems and fixes

**Push failed: "the receiving end does not support this repository's
hash algorithm".**
I created the GitHub repository with SHA-256 (public preview on GitHub),
but my local repository used SHA-1. The two formats cannot work together,
because the same commit gets a different ID in each format.
GitLab support for SHA-256 is still experimental, so I deleted the GitHub
repository and created it again with SHA-1.
See [decision 0001](../decisions/0001-use-sha1-hash.md).

## What I learned

- Users in the `docker` group can use Docker without `sudo`. This is
  almost the same as root access.
- Docker runs containers. Docker Compose keeps the container settings in
  a file and manages them together.
- Check the format and settings of a new repository before the first push.
