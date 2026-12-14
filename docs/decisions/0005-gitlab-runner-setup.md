# 0005 - GitLab Runner setup

Date: 2026-12-14
Status: Accepted

## Context

GitLab does not run pipeline jobs by itself. It only keeps a list of jobs
that must run. A separate program, GitLab Runner, asks GitLab for jobs,
runs them and reports the result. Without a runner, every job stays in
the "pending" state forever.

GitLab.com has shared runners for everyone. A self-hosted GitLab has
none, so I must set up my own.

I need a runner for my goals:

- one shared pipeline for all projects (step 6)
- an automatic sync from GitHub to GitLab, as a scheduled job (steps 7 and 8)

## Options

### Where does the runner run?

A) Install the runner directly on the server with `apt`.
B) Run the runner as a container, in the same Docker Compose file as
   GitLab.

### Where do the jobs run? (executor)

C) Shell executor: jobs run directly on the server.
D) Docker executor: each job runs in a new, clean container.

### Which projects can use the runner?

E) Project or group runner: only some projects.
F) Instance runner: all projects on the server.

## Decision

Use B, D and F:

```yaml
  gitlab-runner:
    image: gitlab/gitlab-runner:v19.6.2
    container_name: gitlab-runner
    restart: unless-stopped
    depends_on:
      - gitlab
    volumes:
      - ./data/runner:/etc/gitlab-runner
      - /var/run/docker.sock:/var/run/docker.sock

networks:
  default:
    name: gitlab-net
```

Registration:

```bash
read -s RUNNER_TOKEN
docker compose exec gitlab-runner gitlab-runner register \
  --non-interactive \
  --url "http://gitlab" \
  --token "$RUNNER_TOKEN" \
  --name "home-server-docker" \
  --executor "docker" \
  --docker-image "alpine:latest" \
  --docker-network-mode "gitlab-net" \
  --clone-url "http://gitlab"
```

| Setting | Value | Why |
|---|---|---|
| Runner type | Instance runner | One shared pipeline for all projects |
| Tags | None, run untagged jobs | There is only one runner |
| Executor | Docker | Clean container for every job |
| Default image | `alpine:latest` | Very small, fast to download |
| GitLab URL | `http://gitlab` | Same Docker network, no Tailscale needed |
| Clone URL | `http://gitlab` | Jobs download the code over the same network |
| Job network | `gitlab-net` | Jobs can reach GitLab by name |
| Version | v19.6.x | Same minor version as GitLab (19.6) |

## Reason

**Runner as a container (B):**
- GitLab already runs in a container, so both are set up and managed in
  the same way.
- Nothing is installed on the server itself. Removing the runner means
  removing a container.
- The version is one line in the Compose file, and every update is a
  commit.
- In the same Compose file, `docker compose up -d` starts both, and they
  share one network.

**Docker executor (D):**
- Every job starts in the same clean environment. One job cannot change
  the environment of the next job.
- Each job can use the image it needs (for example Python or Node)
  without installing anything on the server.
- The shell executor would run jobs directly on the server, so a job
  could change or break the server.

**Instance runner (F):**
- The shared pipeline and the sync job must run in many projects.
- I am the only user of this server, so I do not need to limit the
  runner to some projects.

**Internal network instead of Tailscale:**
GitLab ports are bound to `127.0.0.1`, so the runner cannot reach GitLab
through the host ports. In the same Docker network, the runner and the
job containers reach GitLab directly with the name `gitlab`. This is why
the network has a fixed name (`gitlab-net`): the runner must know the
name to connect the job containers to it.

## Security trade-off

The runner needs `/var/run/docker.sock` to start job containers. Access
to this file is almost the same as root access on the server: a job
could start a container that reads every file on the host.

I accept this because:

- I am the only user, and the runner only runs my own code.
- GitLab is reachable only through my Tailscale network.
- Sign-ups are turned off, so nobody else can create projects.

Rules that follow from this:

- Do not run code from people I do not trust on this runner.
- Do not open GitLab to the internet while this setup is in use.

## Secrets

- The runner token is a secret. It is stored in Vaultwarden and in
  `data/runner/config.toml`, which is ignored by Git.
- I read the token with `read -s` so it does not appear on the screen or
  in the shell history.

## Future

- Confirm this setup with the first pipeline (step 5.6 and 5.7).
- Check this decision again if other people get access to this GitLab,
  or if jobs need to build Docker images.