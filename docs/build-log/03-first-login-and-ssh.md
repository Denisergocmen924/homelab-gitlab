# 03 - First login and SSH access

## Goal

Secure the new GitLab, create my own user and push code over SSH.

## Steps

First login:

```bash
sudo cat data/config/initial_root_password   # deleted after 24 hours
```

1. Logged in as `root` and changed the password. Saved it in Vaultwarden.
2. Created my own user for daily work: Admin > Users > New user.
   GitLab cannot send emails yet, so I set a temporary password with
   Edit. GitLab asked for a new password at my first login.
3. Turned off sign-ups: Admin > Settings > General >
   New user account restrictions > clear "Allow new user accounts".
4. Turned off the Web IDE single origin fallback: Admin > Settings >
   General > Web IDE > clear "Enable single origin fallback".

SSH key on my laptop, in its own folder:

```bash
mkdir -p ~/.ssh/gitlab-homeserver
chmod 700 ~/.ssh/gitlab-homeserver
ssh-keygen -t ed25519 -C "denis-laptop-homelab-gitlab" \
  -f ~/.ssh/gitlab-homeserver/id_ed25519
```

I added the public key (`.pub`) in GitLab: Edit profile > SSH Keys.

```
# ~/.ssh/config
Host homelab-gitlab
    HostName <server>.<tailnet>.ts.net
    Port 2222
    User git
    IdentityFile ~/.ssh/gitlab-homeserver/id_ed25519
    IdentitiesOnly yes
```

```bash
ssh -T homelab-gitlab   # Welcome to GitLab, @denis!
```

Test project:

```bash
mkdir ~/playground && cd ~/playground
git init
echo "# Playground" > README.md
git add README.md
git commit -m "Add README"
git remote add origin homelab-gitlab:denis/playground.git
git push -u origin master
```

I also opened the Web IDE in this project to check that it works without
the single origin fallback.

## Problems and fixes

**Push failed: "failed to push some refs".**
My local branch was `master`, but I tried to push `main`. I pushed
`master` instead. To use `main` in new repositories:

```bash
git config --global init.defaultBranch main
```

## What I learned

- `root` in Linux and `root` in GitLab are two different accounts.
- An admin can still create users when sign-ups are off.
- An SSH key has two parts. The private key stays on my laptop. The
  public key goes to GitLab.
- `Host` in `~/.ssh/config` is a short name. `HostName` is the real
  address. I use a short name, so my normal SSH login to the server is
  not affected.
- `~/.ssh/config` says how to connect to a server, for all repositories.
  Each repository keeps its own remote address in `.git/config`.
