# 02 - Run GitLab with Docker Compose

## Goal

Run GitLab CE in Docker and make it reachable only through Tailscale.

## Steps

On my laptop I wrote `docker-compose.yml` and `.env.example`, then pushed
them to GitHub. GitLab is served on port 8443, because Vaultwarden already
uses 443. See [decision 0002](../decisions/0002-port-layout.md).

On the home server:

```bash
git clone https://github.com/Denisergocmen924/homelab-gitlab.git
cd homelab-gitlab
cp .env.example .env                       # GITLAB_HOST=<server>.<tailnet>.ts.net
docker compose config | grep external_url  # check the variable is filled in
docker compose up -d
docker compose ps                          # wait for "healthy"
curl -I http://127.0.0.1:8929              # 302 redirect to the sign-in page
```

Publish GitLab on the Tailscale network:

```bash
tailscale serve --bg --https=8443 http://127.0.0.1:8929
tailscale serve --bg --tcp=2222 tcp://127.0.0.1:2222
tailscale serve status
```

## Problems and fixes

**I checked the wrong output.**
I used `cat docker-compose.yml` and saw `${GITLAB_HOST}` instead of the
address. `cat` shows the file as it is. `docker compose config` shows the
final config after the variables from `.env` are filled in.

**The redirect went to 127.0.0.1 instead of the Tailscale name.**
GitLab builds the redirect from the `Host` header of the request. My test
request went to `127.0.0.1:8929` directly. With the right header, the
redirect is correct:

```bash
curl -I -H "Host: <server>.<tailnet>.ts.net:8443" http://127.0.0.1:8929
```

**I broke Vaultwarden for a few minutes.**
I typed `--https=443` instead of `--https=8443`. Tailscale replaced the
Vaultwarden rule on port 443 with the GitLab rule. I saw it in
`tailscale serve status` and fixed it:

```bash
tailscale serve --bg --https=443 http://127.0.0.1:8080
tailscale serve --bg --https=8443 http://127.0.0.1:8929
```

## What I learned

- `.env` is read by Docker Compose and the values replace `${...}` in the
  compose file.
- Each container has its own ports. Port 80 inside GitLab and port 80
  inside Vaultwarden do not conflict. Only the host side of `ports:` can
  conflict.
- Binding ports to `127.0.0.1` keeps a service private to the server.
- After a change, check the result right away. Read commands that can
  change an existing service twice before pressing Enter.
