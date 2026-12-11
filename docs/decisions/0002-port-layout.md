# 0002 - Port layout and serving GitLab on port 8443

Date: 2026-12-11
Status: Accepted

## Context

The home server already runs Vaultwarden. Tailscale Serve publishes it on
the default HTTPS port (443) of the server's Tailscale name.
Only one service can use port 443 on the same name.

GitLab must not be reachable from the local network or the internet.
It must be reachable only through the Tailscale network.

## Options

A) Use the same Tailscale name with a different HTTPS port (8443).
B) Give GitLab its own Tailscale name with a Tailscale sidecar container.

## Decision

Use option A. GitLab is served on port 8443 of the server's Tailscale name.

| Port | Where             | Used for                                           |
|------|-------------------|----------------------------------------------------|
| 8443 | Tailscale network | HTTPS access to GitLab (443 is used by Vaultwarden) |
| 2222 | Tailscale network | Git over SSH (22 is used by the server's own SSH)   |
| 8929 | 127.0.0.1 only    | GitLab web inside the server, used by Tailscale Serve |
| 2222 | 127.0.0.1 only    | GitLab SSH inside the server, used by Tailscale Serve |

All GitLab ports are bound to 127.0.0.1, so only Tailscale Serve can
reach them.

## Reason

Option A is simple and does not change the Vaultwarden setup.
8443 is a common alternative port for HTTPS, so it is easy to remember.
The focus of this project is learning GitLab, not Tailscale.

## Future

Move to option B if a clean address without a port is needed.
