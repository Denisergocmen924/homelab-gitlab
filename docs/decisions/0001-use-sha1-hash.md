# 0001 - Use SHA-1 as the Git hash algorithm

Date: 2026-12-11
Status: Accepted

## Context

GitHub added SHA-256 repositories as a public preview in December 2026.
SHA-256 is a stronger algorithm than SHA-1.

This project mirrors GitHub repositories to a self-hosted GitLab server.
Both sides must use the same hash algorithm, because the same commit gets
a different ID with SHA-1 and SHA-256.

## Decision

Use SHA-1 for this repository and all mirrored repositories.

## Reason

SHA-256 support in GitLab is still experimental and not mature enough.
SHA-1 works on GitHub and GitLab without problems, so it is the more
sustainable choice for now.

## Future

Test SHA-256 again when GitLab and GitHub support it as a stable feature.
