# Changelog

All notable changes to this project are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Versions describe **this wrapper**, not the Project Zomboid version it runs.

## [Unreleased]

## [2.1.0] - 2026-12-23

### Added

- **The newest release is refreshed weekly.** Each release froze the base
  packages of its build day, and the nightly scan of `latest` kept turning red
  on Debian or Ubuntu CVEs that were already fixed. It has been red since
  2026-11-23 on krb5 and zstd, which only a rebuild fixes. Until now, every such
  case needed a patch release. The release workflow now rebuilds the newest
  release tag every Monday, and `scan-published.yml` starts the same rebuild on
  any night its scan fails. A refresh passes the same Trivy gate, signature and
  `verify-published` boot as a release and moves `latest`, `weekly` and that
  release's `<major>.<minor>` and `<major>`. Each refresh also gets a frozen
  `<version>-<YYYYMMDD>` tag. The exact `<version>` tag is never rebuilt, a
  date tag that already exists is not rebuilt either, and a refresh that a newer
  release overtook while it was building does not push.

### Fixed

- **All three images are built with Go 1.27.5.** The `rcon` binary in the server
  and backup images and the exporter were compiled with Go 1.27.4. The nightly
  scan of the published images has been red since 2026-12-17 on six HIGH
  findings in its standard library (CVE-2026-97044, CVE-2026-97047 to
  CVE-2026-97050, CVE-2026-97053), and govulncheck fails every lint run on
  GO-2026-7038 and GO-2026-7052. The refresh cannot clear this: it rebuilds the
  release tag, whose Go is pinned by digest. The rebuild also picks up the
  patched shadow-utils (CVE-2026-150246) in the server and backup images.
- **Renovate no longer moves the SteamCMD jobs to `ubuntu-26.04`.** It treated
  the `ubuntu-24.04` pin from 2.0.5 as an outdated runner and proposed the
  major update, which would have broken the smoke tests again. A package rule
  holds the runner until the 26.04 image ships Docker 29.4.3 or later; it goes
  together with the pins.
- **The README's verification commands work as written.** It did not say that
  `cosign verify` needs cosign v3: the pipeline signs with v3, and cosign v2
  reports `no signatures found` for every signed release from 2.0.0 on. Its
  `cosign download attestation` line never returned the SBOM, because BuildKit
  attaches the SBOM and provenance, not cosign; with v2 the command fails, and
  with v3 it returns only the signature. The README now reads both through
  `docker buildx imagetools inspect`.

## [2.0.5] - 2026-11-19

### Fixed

- **All three images are built with Go 1.27.4.** The `rcon` binary in the server
  and backup images and the exporter were compiled with Go 1.27.3, and
  govulncheck has failed every lint run since 2026-11-11 on GO-2026-6859 in
  `net/http`. The rebuild also picks up the patched apt (CVE-2026-109518, both
  images) and zlib (CVE-2026-76844, CVE-2026-85091, backup image) through the
  build-time `apt-get upgrade`; the nightly scan of the published images has
  been red since 2026-11-05 on the apt finding, and later on zlib as well. A new
  release is what clears the published `:latest`.
- **The smoke tests run on `ubuntu-24.04` again.** `ubuntu-latest` moved to the
  Ubuntu 26.04 runner image, which ships Docker 29.4.2. Its default seccomp
  profile blocks the 32-bit `socketcall(2)`, so SteamCMD could not open a socket
  and every smoke run since 2026-11-05 ended in "Steamcmd needs to be online to
  update". The image itself is unaffected; a host on Docker 29.4.2 hits the same
  wall, and the README troubleshooting table now says so.
- **The documented govulncheck command now moves with CI.** Renovate tracked the
  govulncheck version only in `lint.yml`, so its update to v1.9.0 would have left
  the commands in `CLAUDE.md` and `CONTRIBUTING.md` on v1.7.0, and a local run
  would have checked with a different version than CI. The same regex manager
  now covers both files.

## [2.0.4] - 2026-10-24

### Fixed

- **All three images are built with Go 1.27.3.** The `rcon` binary in the server
  and backup images and the exporter itself were compiled with Go 1.27.2, and the
  nightly scan of the published images has been red since 2026-10-21 on a HIGH
  finding in its `crypto/x509` package (CVE-2026-111943). The backup image's
  rebuild also picks up the patched brotli (CVE-2026-111497) through its
  build-time `apt-get upgrade`. A new release is what clears the published
  `:latest`.

## [2.0.3] - 2026-10-16

### Fixed

- **All three images are built with Go 1.27.2.** The `rcon` binary in the server
  and backup images and the exporter itself were compiled with Go 1.27.1, and the
  nightly scan of the published images has been red since 2026-10-09 on three
  HIGH findings in its standard library (CVE-2026-78667, CVE-2026-78669,
  CVE-2026-97031). The backup image's rebuild also picks up the patched curl
  (CVE-2026-8286, CVE-2026-8927, CVE-2026-92392) through its build-time
  `apt-get upgrade`. A new release is what clears the published `:latest`.
- **govulncheck in CI now uses the same Go as the build.** The golang image in
  `lint.yml`, `test.yml` and the commands in `CLAUDE.md` and `CONTRIBUTING.md`
  was a plain string Renovate never looked at, so it could only fall behind the
  Dockerfiles. It stayed on 1.27.1 and failed every pull request on five
  standard-library advisories. A regex manager now tracks it, in the same group
  as the Dockerfiles.

## [2.0.2] - 2026-10-05

### Fixed

- **The server image now patches its base packages at build time.** The backup
  image already did; the server image did not, so a rebuild carried the same
  `libssl3t64` and `openssl` as the pinned Ubuntu snapshot. The nightly scan of
  the published images has been red since 2026-09-30 on fixable OpenSSL findings
  (CVE-2026-75804, CVE-2026-84782) and, in the backup image, pcre2
  (CVE-2026-103111). The published `:latest` predates those fixes; a new release
  is what clears them.

## [2.0.1] - 2026-09-14

### Fixed

- **Backups left out the account database.** `db/<SERVER_NAME>.db` holds the user
  accounts, and it was not among the backed-up directories, so a restored world
  was one nobody could log into: the entrypoint finds no world database, treats
  the start as a first boot, recreates the admin from `ADMIN_PASSWORD`, and every
  other player has to register again. Characters survive either way — they live
  in `Saves/players.db` — but they are keyed by account name, so whoever claims a
  name first inherits that name's character. `db/` is now backed up when it
  exists.

  Found by running the restore rather than reading about it. The documentation
  said the procedure had never been tried; it has now, on a real deployment, and
  this is what it turned up.

### Changed

- `docs/backup-restore.md` documents the restore for bind mounts as well. It
  described only the named-volume case, so anyone who mapped host directories —
  which is what the borgmatic section recommends — had to translate the commands
  while restoring, which is the worst moment to be improvising.

## [2.0.0] - 2026-09-13

### Upgrading

**If you use the bundled `docker-compose.yml` and have raised `PZ_MAX_RAM`, set
`PZ_MEM_LIMIT` with it.** The Compose file now caps the server container at
`PZ_MEM_LIMIT`, `7g` by default, and the entrypoint refuses to start when that
limit cannot hold the heap plus the roughly 3 GB Build 42 uses outside it. The
message names both numbers:

```
[pz] ERROR: This container may use 7 GiB, but PZ_MAX_RAM=8g needs about 11 GiB …
```

Rule of thumb: `PZ_MEM_LIMIT` = `PZ_MAX_RAM` + 3 GB.

The same applies if you run your own Compose file and already set a memory limit
there that is tighter than that sum. If you set no limit at all, nothing
changes: with nothing to compare against, the check does nothing.

Everything else in this release is backwards compatible. Deployments that only
want the security fix and not this behaviour can stay on `:1`, which now points
at 1.2.1.

### Added

- **Published images carry build provenance, an SBOM and a signature.** Until
  now nobody pulling `ghcr.io/swatpeacekeeper/zomboid-server-docker:1` could
  verify it was built by this repository's pipeline from the commit it claims:
  the OCI labels record `source` and `revision`, but a label is a string anybody
  can write. The build now attaches SLSA provenance (`mode=max`) and an SPDX
  SBOM, and the release workflow signs each image by digest with keyless cosign,
  so the signature is bound to this repository's workflow identity and recorded
  in the public transparency log. The README's Images and versioning section has
  the `cosign verify` command.
- **The server container has a memory limit**, `PZ_MEM_LIMIT`, defaulting to
  `7g` — the default heap plus the roughly 3 GB Build 42 uses outside it. Until
  now a JVM configured larger than the host could supply took the *host* down
  rather than the container, because the OOM killer picks its own victim.

  Raising `PZ_MAX_RAM` without raising the limit is refused at startup: the
  entrypoint compares the container's actual cgroup limit against the heap plus
  that headroom and stops before anything is downloaded, naming both numbers and
  the fix. A silent break is the thing worth avoiding here — otherwise the server
  runs for an hour and is then killed mid-session, which reads like a crash.

  Deployments that do not use the Compose file, or hosts that report no limit,
  are unaffected: with nothing to compare against, the check does nothing.

- **The published images are scanned again every night.** Trivy ran once, at
  publish time, and never looked at the image afterwards, so a vulnerability
  disclosed the week after a release stayed invisible for as long as that
  release was the current one. A separate `Scan published` workflow now pulls
  each `latest` tag from the registry and scans what is actually there. Its own
  workflow and badge on purpose: a red `Test` means the game broke the image, a
  red `Scan published` means a package in a shipped image grew a CVE.
- **`govulncheck` runs on every pull request**, through the same pinned Go
  toolchain as the release build. It is reachability-aware, so it reports a
  vulnerability only when the affected symbol can actually be called from this
  code. Trivy finds a vulnerable standard library in the built image as well,
  but later and without naming the call that makes it matter.
- `tests/check-lint-versions.sh` fails when a linter version in
  `.pre-commit-config.yaml` and its counterpart in the `env:` block of
  `.github/workflows/lint.yml` disagree. Both files said they were kept in step
  and nothing checked it, while Renovate only ever updates the pre-commit side —
  so its next hook update would have moved one and left the other behind, which
  is exactly the drift the rule exists to prevent. It also fails on a pin in the
  workflow it has not been told about, so a tool added to CI cannot quietly
  escape the comparison. Runs in CI and as a pre-commit hook.

### Changed

- **The scheduled end-to-end test runs weekly instead of nightly**, Monday
  mornings. It downloads roughly 7 GB and holds a runner for up to an hour;
  doing that seven times a week only pays off if somebody acts on the result the
  next morning. A game update that breaks the image is still caught well before
  the next release, and `workflow_dispatch` covers wanting an answer now. The
  nightly vulnerability scan of the published images is unchanged: it costs a
  minute, and the delay between a CVE being disclosed and being noticed is the
  entire point of it.
- The server's console FIFO is created with mode 0600 instead of the image's
  default 0644. Anything able to write to it issues console commands on the
  server; only uid 1000 exists in the container, so this closes an intent gap
  rather than a hole.
- The bats runner image runs as an unprivileged user. It is never published, so
  the misconfiguration it carried was not an exposure — it was simply the one
  finding standing between `trivy config .` and a clean run, and a scanner with
  a permanently expected failure is one people stop reading.

### Fixed

- **The backup sidecar shipped 13 fixable HIGH/CRITICAL vulnerabilities**, in
  `perl-base`, `gzip`, `libsqlite3-0`, `libpcre2-8-0` and `libssh2-1t64`. The
  nightly scan of the published images found them on 2026-09-13 — the first real
  catch since that job was added. They live in the pinned `debian:13-slim`
  snapshot, and Debian had published fixes for all of them without the `13-slim`
  tag being rebuilt, so there was no newer digest to move to and a plain rebuild
  produced the same 13 findings. The runtime stage now runs `apt-get upgrade`
  before installing anything, which takes the base's own packages to the
  archive's current state.
- **The stack test could report a metric as missing while printing it.**
  `printf '%s' "${body}" | grep -q PATTERN` under `set -o pipefail` returns
  failure when the pattern is found early: `grep -q` exits at the first match,
  `printf` dies with EPIPE on its next write, and `pipefail` promotes that to
  the pipeline's status. It needs a body larger than one write to trigger, so it
  stayed hidden until the JMX output grew — the scheduled run then failed with
  "No jvm heap metrics" while listing `jvm_memory_used_bytes` in its own
  diagnostics. Every such check is now a here-string, and the pipelines fed by a
  command let `grep` read to the end instead of using `-q`.
- **The monitoring overlay put RCON on the shared monitoring network.**
  `docker-compose.monitoring.yml` joined `pz-server` to that network
  unconditionally, so port 27015 — full administration of the game server — and
  the two UDP game ports were reachable from every container in the monitoring
  stack, whether or not the JVM metrics were switched on. `docker-compose.yml`
  promises the opposite in as many words. Only the exporter joins now; the
  server does so through the new `docker-compose.monitoring-jvm.yml`, which is
  what `PZ_JMX_METRICS=true` actually needs, and which says what it costs.
- **Renovate never saw anything under `tests/`.** `config:best-practices`
  inherits `:ignoreModulesAndTests`, whose `ignorePaths` excludes `**/tests/**`,
  so `tests/Dockerfile` — and with it `bats/bats`, the image the entire test
  suite runs in — was invisible to every update Renovate has proposed. It showed
  up as a dependency-pinning pull request that touched three of the four
  Dockerfiles. `ignorePaths` is now set here rather than inherited: generated
  trees stay ignored, tests do not.
- **CI's shellcheck and shfmt runs skipped the bats suite.** Both matched
  `*.sh`, while the pre-commit hooks match shell by type and have always covered
  `tests/unit/*.bats`. A local hook stricter than CI is the same problem as a
  local hook on a different version: which run you believe depends on which one
  you happened to trigger. Both now include `*.bats`.
- **A failed ntfy notification did not say why.** `curl`'s own error text was
  discarded, so a rejected token and an unreachable host logged the same
  sentence. The warning now carries it. The authorization header is built as an
  array while here, like every other command line in this codebase, which
  retires a `shellcheck disable`; the word splitting that suppression covered
  turned out not to happen — bash honours the quotes inside `${VAR:+...}`, so a
  token containing a space or a star was never split or globbed.
- **Workflow runs were not serialised.** Two pushes to `main` in quick
  succession started two releases that raced for the `edge` tag, and the winner
  was whichever finished last rather than whichever was newer. Re-pushing to a
  pull request branch also paid for the 7 GB smoke test twice for one answer.
  Lint and Test now cancel a superseded run. Release queues instead of
  cancelling, because a publish killed between two of its three matrix jobs
  would leave the images at different commits.
- **CI never linted `Dockerfile.exporter`.** The hadolint step worked from a
  hand-written list that the file was never added to, so the exporter image
  definition could be changed without hadolint ever seeing it. The local
  pre-commit hook did cover it, which is why the gap stayed quiet: the two never
  disagreed out loud. The list is now derived from the working tree, and every
  Dockerfile is linted before the step fails.
- **The stack test reported a truncated metrics fetch as a broken JMX agent.**
  `curl` streams to stdout, so a transfer that dies part way through leaves a
  partial body behind; the test discarded curl's exit status, so that body looked
  complete. `jvm_memory_used_bytes` sits in the last 6% of the agent's output, so
  a cut-off response kept every earlier `jvm_` family and lost exactly the one
  being asserted — which reads precisely like an agent that never loaded. That is
  how an unchanged commit went from green to red overnight. Both metrics fetches
  now check the exit status and retry a slow scrape, and the failure message says
  which of the two problems actually occurred.

## [1.2.1] - 2026-09-13

Released from `release/1.2.x` and containing only one change: the backup image's
base packages are patched at build time, which clears the 13 fixable
HIGH/CRITICAL findings described under 2.0.0. It exists so that deployments
pinned to `:1` or `:1.2` can take that fix without the behaviour changes in
2.0.0.

## [1.2.0] - 2026-09-06

### Added

- A metrics exporter, published as
  `ghcr.io/swatpeacekeeper/zomboid-server-docker-exporter`, built `FROM scratch`
  so it carries no packages and therefore no package vulnerabilities. It reports players
  online, backup health, server reachability and the installed Steam build id on
  port 9401. It only reads: RCON queries plus two read-only volume mounts.
  Container CPU and memory are deliberately not exported, because cAdvisor
  already produces them and two sources for one number disagree eventually.
- Optional JVM metrics through the Prometheus JMX agent, enabled with
  `PZ_JMX_METRICS=true`. Off by default: it loads third-party code into the
  game's JVM and opens a listener.
- A Grafana dashboard in `grafana/pz-dashboard.json` and a
  `docker-compose.monitoring.yml` overlay for attaching to an existing monitoring
  network.
- The backup sidecar writes `${BACKUP_DIR}/.status` after every run, recording
  `ok`, `failed` or `skipped`. Without it a failed backup was invisible from
  outside the container: files show what exists, not what is missing.

### Fixed

- **The stack test was verifying released images instead of the code under
  test.** The services carry both `image:` and `build:`, and Compose's default
  pull policy prefers the published image, so `docker compose up -d` ran the last
  release. Every previous stack run proved less than it appeared to. The test now
  forces `--build`.
- The README claimed Compose builds locally on first run, which was wrong for the
  same reason, and told people to use `--build` only after editing. It now says
  to use it whenever you intend to change anything.

## [1.1.1] - 2026-09-06

### Fixed

- **The Compose stack could not install the server at all.** `pz-internal` was
  declared `internal: true`, which has no route out, so SteamCMD died with
  "Steamcmd needs to be online to update" and the documented quick start never
  worked. RCON is kept off the internet by not publishing its port, which is what
  was already happening — cutting the containers off from the network as well was
  both unnecessary and fatal.
- A fresh deployment no longer opens with an error. The startup backup ran before
  the server had created a world and reported "Startup backup failed", which was
  alarming and wrong. Having nothing to back up yet is now reported as a skip;
  real failures are unchanged.

### Added

- `tests/compose-network.sh`, run in CI, starts a container on the Compose
  network and checks it can reach the internet. The image smoke test structurally
  cannot catch this: it uses `docker run` on the default bridge and never touches
  the Compose network.

### Changed

- The README is now a complete guide: requirements, two ways to start, what the
  first boot looks like, how players connect, admin access, day-to-day
  operations, editing sandbox settings, running several servers, and
  troubleshooting.

## [1.1.0] - 2026-09-06

### Added

- The release workflow now pulls the image it just pushed and runs the full
  end-to-end smoke test against it. Until now the smoke test only ever ran
  against a locally rebuilt image: same source, different build, so the artefact
  people actually pull had never been started by CI.
- `tests/smoke.sh` accepts `SMOKE_SKIP_BUILD=true`, which pulls `SMOKE_IMAGE`
  instead of building it and prints the digest under test.

### Changed

- `latest` now moves only when a version is tagged. It was previously applied on
  every push to `main`, which made it a second name for `edge` and contradicted
  what the README promised it meant.
- Workflow permissions in the release pipeline are granted per job. `packages:
  write` is limited to the publishing job; the verification job only reads.

## [1.0.0] - 2026-09-05

First stable release. The container and Compose stack are complete and verified
end to end: the smoke test starts a real server, waits for it to accept players,
saves over RCON and stops it cleanly, and it runs on every pull request and
nightly.

### Added

- Server image based on `steamcmd/steamcmd:ubuntu-24`, pinned by digest, running
  as uid/gid 1000. Steam app `380870` is installed into a volume on first start
  rather than baked into the image, so the game branch is switchable at runtime
  and no Steam content is redistributed.
- Graceful shutdown: the server's stdin is a FIFO, `SIGTERM` writes `quit` into it
  and waits for the world to be saved.
- Hybrid configuration: a fixed set of operational keys is patched into
  `<SERVER_NAME>.ini` on every start; every other key, and all of
  `SandboxVars.lua`, is left untouched.
- Runtime branch selection through `PZ_BRANCH` (`public` for Build 42,
  `legacy41` for Build 41).
- JVM heap configured through `PZ_MAX_RAM`, written only into
  `ProjectZomboid64.json`.
- Workshop mod configuration through `MOD_IDS` and `WORKSHOP_IDS`, with a warning
  when Build 42 mod ids are missing their leading backslash.
- Healthcheck that queries the server over RCON, with a process and socket
  fallback when RCON is not configured.
- Backup sidecar with scheduled, on-start and manual backups, `tar` and
  borg-friendly `dir` modes, rotation, and optional ntfy notification.
- Compose stack that keeps RCON on an internal network and publishes only the two
  UDP game ports.
- CI: bats unit tests, an end-to-end smoke test that starts a real server, a
  nightly run, linting at versions identical to the pre-commit hooks, Trivy
  scanning and publication to GHCR.

### Security

- `rcon-cli` is compiled from its tagged source with a current Go toolchain
  instead of being taken from the upstream release tarball. That tarball was
  built in 2023, and the Go standard library baked into it carries 41
  HIGH/CRITICAL advisories that no base image update can remove. Both images now
  scan clean.

[Unreleased]: https://github.com/SWATPeaceKeeper/zomboid-server-docker/compare/v2.1.0...HEAD
[2.1.0]: https://github.com/SWATPeaceKeeper/zomboid-server-docker/compare/v2.0.5...v2.1.0
[2.0.5]: https://github.com/SWATPeaceKeeper/zomboid-server-docker/compare/v2.0.4...v2.0.5
[2.0.4]: https://github.com/SWATPeaceKeeper/zomboid-server-docker/compare/v2.0.3...v2.0.4
[2.0.3]: https://github.com/SWATPeaceKeeper/zomboid-server-docker/compare/v2.0.2...v2.0.3
[2.0.2]: https://github.com/SWATPeaceKeeper/zomboid-server-docker/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/SWATPeaceKeeper/zomboid-server-docker/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/SWATPeaceKeeper/zomboid-server-docker/compare/v1.2.1...v2.0.0
[1.2.1]: https://github.com/SWATPeaceKeeper/zomboid-server-docker/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/SWATPeaceKeeper/zomboid-server-docker/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/SWATPeaceKeeper/zomboid-server-docker/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/SWATPeaceKeeper/zomboid-server-docker/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/SWATPeaceKeeper/zomboid-server-docker/releases/tag/v1.0.0
