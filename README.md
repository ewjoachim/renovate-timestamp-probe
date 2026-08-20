# renovate-timestamp-probe

Which dependency kinds can satisfy `minimumReleaseAge`, and which are frozen
forever by `minimumReleaseAgeBehaviour: timestamp-required`?

- `ubuntu-22.04` — github-runners datasource: hardcoded list, no timestamps
- `postgres:17`, `redis:7` — Docker Hub: `tag_last_pushed`, a *rolling* value
- `ghcr.io/...`, `quay.io/...` — non-Docker-Hub registries: no timestamps
- npm deps — real publish timestamps, the control group
