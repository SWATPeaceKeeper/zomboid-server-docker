# Project Zomboid Dedicated Server

[![Lint](https://github.com/SWATPeaceKeeper/zomboid-server-docker/actions/workflows/lint.yml/badge.svg)](https://github.com/SWATPeaceKeeper/zomboid-server-docker/actions/workflows/lint.yml)
[![Test](https://github.com/SWATPeaceKeeper/zomboid-server-docker/actions/workflows/test.yml/badge.svg)](https://github.com/SWATPeaceKeeper/zomboid-server-docker/actions/workflows/test.yml)
[![Release](https://github.com/SWATPeaceKeeper/zomboid-server-docker/actions/workflows/release.yml/badge.svg)](https://github.com/SWATPeaceKeeper/zomboid-server-docker/actions/workflows/release.yml)
[![Scan published](https://github.com/SWATPeaceKeeper/zomboid-server-docker/actions/workflows/scan-published.yml/badge.svg)](https://github.com/SWATPeaceKeeper/zomboid-server-docker/actions/workflows/scan-published.yml)
[![Licence: GPL-3.0-or-later](https://img.shields.io/badge/licence-GPL--3.0--or--later-blue.svg)](LICENSE)

Run a [Project Zomboid](https://projectzomboid.com/) dedicated server in Docker,
with scheduled backups and a shutdown that does not eat your world.

Three things set this apart from the other images:

- **The game is not baked into the image.** It installs into a volume on first
  start, so you can switch between Build 42 and Build 41 by changing one
  environment variable, and updating the game never means pulling a new image.
- **Shutdown saves the world.** `docker stop` makes the entrypoint send `quit` to
  the server console and wait for the save to finish. Letting Docker kill the JVM
  instead is how Project Zomboid worlds get corrupted.
- **CI starts a real server.** On every change, and once a week on a schedule, a
  server is installed, booted, saved over RCON and stopped, and the published
  image is pulled back and booted again. A red `Test` badge means the game broke
  the image — before your next deploy finds out.

## Contents

- [Requirements](#requirements)
- [Getting started](#getting-started)
- [What the first start does](#what-the-first-start-does)
- [Letting people in](#letting-people-in)
- [Becoming admin](#becoming-admin)
- [Running it day to day](#running-it-day-to-day)
- [Configuration](#configuration)
- [Choosing a game version](#choosing-a-game-version)
- [Mods](#mods)
- [Memory](#memory)
- [Backups](#backups)
- [Metrics](#metrics)
- [Troubleshooting](#troubleshooting)
- [Images and versioning](#images-and-versioning)
- [Contributing](#contributing)
- [AI assistance](#ai-assistance)

## Requirements

| | |
|---|---|
| **Docker** | Engine 20.10+ with the Compose v2 plugin (`docker compose`, not `docker-compose`) |
| **Disk** | ~10 GB for Build 42: the install is about 7 GB, plus the world and backups |
| **RAM** | 8 GB host minimum for Build 42, 6 GB for Build 41. See [Memory](#memory) |
| **Ports** | `16261/udp` and `16262/udp` reachable, if people are joining from outside your network |
| **Platform** | linux/amd64. The Project Zomboid server has no arm64 build, so this does not run on a Raspberry Pi or Apple Silicon without emulation |

You do **not** need to own Project Zomboid to run the server: it is a separate
free Steam application and installs anonymously. Everyone who joins needs the
game, of course.

## Getting started

### Option A — just run it

You do not need this repository. Create a directory, put this
`docker-compose.yml` in it, and you are done:

```yaml
name: zomboid

services:
  pz-server:
    image: ghcr.io/swatpeacekeeper/zomboid-server-docker:2
    container_name: pz-server
    restart: unless-stopped
    stop_grace_period: 180s
    # Heap plus the ~3 GB Build 42 uses outside it. Raise both together, or the
    # container refuses to start and says which number to change.
    mem_limit: "9g"
    environment:
      SERVER_NAME: "myserver"
      PUBLIC_NAME: "Our Apocalypse"
      MAX_PLAYERS: "8"
      PZ_MAX_RAM: "6g"
      ADMIN_PASSWORD: "${PZ_ADMIN_PASSWORD:?set PZ_ADMIN_PASSWORD in .env}"
      RCON_PASSWORD: "${PZ_RCON_PASSWORD:?set PZ_RCON_PASSWORD in .env}"
      SERVER_PASSWORD: "${PZ_SERVER_PASSWORD:-}"
      TZ: "Europe/Berlin"
    ports:
      - "16261:16261/udp"
      - "16262:16262/udp"
    volumes:
      - pz-server:/data/server
      - pz-zomboid:/data/zomboid
    networks: [pz]
    security_opt: [no-new-privileges:true]

  pz-backup:
    image: ghcr.io/swatpeacekeeper/zomboid-server-docker-backup:2
    container_name: pz-backup
    restart: unless-stopped
    depends_on: [pz-server]
    environment:
      RCON_HOST: "pz-server"
      RCON_PASSWORD: "${PZ_RCON_PASSWORD:?set PZ_RCON_PASSWORD in .env}"
      BACKUP_INTERVAL: "6h"
      BACKUP_KEEP: "14"
      TZ: "Europe/Berlin"
    volumes:
      - pz-zomboid:/data/zomboid:ro
      - pz-backups:/data/backups
    networks: [pz]
    security_opt: [no-new-privileges:true]

volumes:
  pz-server:
  pz-zomboid:
  pz-backups:

networks:
  pz:
```

Next to it, create a file called `.env`:

```bash
PZ_ADMIN_PASSWORD=pick-something-long-and-not-reused
PZ_RCON_PASSWORD=a-different-long-one
# Optional: a password players need in order to join at all
PZ_SERVER_PASSWORD=
```

Then start it:

```bash
docker compose up -d
docker compose logs -f pz-server
```

Both passwords are mandatory. Compose refuses to start without them, rather than
quietly bringing up a server that anyone who finds it can administer.

### Option B — clone the repository

Do this if you want to build the image yourself, change the scripts, or keep the
whole thing under version control:

```bash
git clone https://github.com/SWATPeaceKeeper/zomboid-server-docker.git
cd zomboid-server-docker

cat > .env <<'EOF'
PZ_ADMIN_PASSWORD=pick-something-long-and-not-reused
PZ_RCON_PASSWORD=a-different-long-one
EOF

docker compose up -d
docker compose logs -f pz-server
```

**If you intend to change anything, always use `docker compose up -d --build`.**

The bundled `docker-compose.yml` carries both an `image:` and a `build:` section.
Compose's default pull policy prefers the published image over your local source,
so a plain `docker compose up -d` runs the last release and quietly ignores every
edit you made. `--build` is what makes it build what you actually have.

## What the first start does

The first start is slow and mostly silent. It is worth knowing what to expect so
you do not kill it halfway through.

**1. SteamCMD installs the server** — roughly 7 GB on Build 42, a few minutes on
a decent connection:

```
[pz] INFO: No installation found in /data/server, installing now.
[pz] INFO: The first start downloads roughly 7 GB on Build 42 and then
           generates the world, which together takes 10-20 minutes.
 Update state (0x61) downloading, progress: 42.01 (3029756106 / 7212532083)
```

If Steam has a bad day, you will see `SteamCMD attempt 1 failed` and it will try
again. Three attempts, then the container gives up and says so.

**2. The world is generated.** This is the long, quiet part. The log fills with
`LOADING ASSETS`, JVM messages and occasional stack traces from the map loader.
Those are normal and come from the game itself.

```
LOG  : General     > Router detection/configuration starting.
LOG  : General     > If the server hangs here, set UPnP=false.
LOG  : General     > LOADING ASSETS: START
```

The UPnP line is worth remembering — see [Troubleshooting](#troubleshooting).

**3. The server is ready.** The reliable signal is not a log line, it is the
container's health status, which only turns healthy once the server answers RCON:

```bash
docker compose ps
# NAME        STATUS
# pz-server   Up 12 minutes (healthy)
```

Watch it turn over with:

```bash
until [ "$(docker inspect -f '{{.State.Health.Status}}' pz-server)" = healthy ]; do
  sleep 10; echo "still starting..."
done; echo "ready"
```

Meanwhile the backup sidecar reports that there is nothing to save yet. That is
expected on a fresh install and not an error:

```
[pz] INFO: Startup backup skipped: the server has no world yet
```

## Letting people in

### On your own network

Give people the Docker host's LAN address and the port. In Project Zomboid:
**Join → Favorites → Add server**, then enter `192.168.1.50` and `16261`. The
server password, if you set one, goes in the same dialog.

### Over the internet

Forward **UDP 16261 and UDP 16262** on your router to the Docker host. Nothing
else. Project Zomboid speaks its own UDP protocol, so a reverse proxy such as
Traefik or nginx does not apply here — there is no HTTP to proxy.

Then give people your public address and port `16261`.

To have the server appear in the in-game public browser instead:

```yaml
environment:
  PUBLIC: "true"
  PUBLIC_NAME: "Our Apocalypse"
```

Leave `PUBLIC` at `false` and hand out the address directly if you would rather
not be found by strangers.

**Do not forward port 27015.** That is RCON, which is full remote administration
of your server. This stack keeps it on the internal Docker network on purpose.

## Becoming admin

The `ADMIN_PASSWORD` you set creates an in-game account called `admin` on the
very first boot. Join the server, log in with that name and password, and you get
the admin panel and console commands.

The password is passed to the server **only on that first boot**. Project Zomboid
writes its whole command line into the log in clear text on every start, so
passing it every time would copy your password into every log file for no
benefit. After the first boot it lives in the world database.

To change it later, use `/changepwd` in-game — changing the environment variable
afterwards has no effect on an existing world.

## Running it day to day

```bash
docker compose ps                       # what is running, and is it healthy
docker compose logs -f pz-server        # follow the server log
docker compose logs -f pz-backup        # follow backup activity
docker compose restart pz-server        # saves the world first, then restarts
docker compose stop                     # clean shutdown, world saved
docker compose up -d                    # start again
```

`docker compose stop` and `restart` are safe: the container gets 180 seconds to
send `quit` and let the server write everything out. You will see it happen:

```
[pz] INFO: Shutdown requested, sending 'quit' to the server console
[pz] INFO: Server stopped cleanly with exit code 0
```

### Updating the game

With the default `UPDATE_ON_START=true`, SteamCMD runs on every start, so an
update is just a restart:

```bash
docker compose restart pz-server
```

Take a backup first if you run mods — a game update can break them:

```bash
docker compose exec pz-backup backup-now
```

### Talking to the running server

RCON is available inside the containers:

```bash
docker compose exec pz-server rcon -a 127.0.0.1:27015 -p "$PZ_RCON_PASSWORD" players
docker compose exec pz-server rcon -a 127.0.0.1:27015 -p "$PZ_RCON_PASSWORD" save
```

`players` and `save` are the two you will use most; the healthcheck and the
backup sidecar rely on them. Everything else comes from Project Zomboid's own
console, not from this image, so the available commands depend on your build —
ask the server itself:

```bash
docker compose exec pz-server rcon -a 127.0.0.1:27015 -p "$PZ_RCON_PASSWORD" help
```

A civilised restart, announced first (`servermsg` is a stock Project Zomboid
command; check `help` if your build disagrees):

```bash
PW="$PZ_RCON_PASSWORD"
docker compose exec pz-server rcon -a 127.0.0.1:27015 -p "$PW" \
  'servermsg "Server restarts in 5 minutes"'
sleep 300
docker compose restart pz-server
```

## Configuration

Configuration is split deliberately:

- **The environment owns operational values** — passwords, ports, player limit,
  server name, mods, heap size. These are patched into the server's INI on every
  start, so the Compose file stays the single source of truth for them.
- **The INI owns everything else.** Every other key in `<SERVER_NAME>.ini`, and
  all of `<SERVER_NAME>_SandboxVars.lua`, is yours. Comments, ordering and
  settings this image has never heard of all survive untouched — which matters,
  because Project Zomboid adds INI keys between builds.

Concretely, on a stock Build 42 server the INI is 420 lines with 134 comment
lines. After a start, the nine managed keys have been replaced **where they
already were** — `DefaultPort` on line 58, `RCONPassword` on line 167,
`WorkshopItems` on line 210 — and every comment is still there. Nothing is
appended, reordered or dropped.

Full variable reference: [`docs/configuration.md`](docs/configuration.md).

### Editing the sandbox settings

Zombie population, loot rarity, day length and everything else in that class live
in `<SERVER_NAME>_SandboxVars.lua`, inside the `pz-zomboid` volume. The server
reads it at start, so it has to be stopped:

```bash
docker compose stop pz-server

docker run --rm -it \
  -v zomboid-server-docker_pz-zomboid:/data/zomboid \
  -w /data/zomboid/Server \
  alpine sh -c 'apk add --no-cache nano >/dev/null && nano myserver_SandboxVars.lua'

docker compose start pz-server
```

Replace `myserver` with your `SERVER_NAME`, and the volume prefix with your
Compose project name if you changed it. `docker volume ls` shows the real names.

The same applies to `<SERVER_NAME>.ini` for the settings not managed through the
environment.

### Running more than one server

The Compose file sets `container_name`, which is convenient but global. To run a
second, independent server on the same host, give it its own project name and
override the container names:

```yaml
# second-server/docker-compose.override.yml
services:
  pz-server:
    container_name: pz-server-two
    ports:
      - "16271:16261/udp"
      - "16272:16262/udp"
  pz-backup:
    container_name: pz-backup-two
```

```bash
docker compose -p zomboid-two up -d
```

## Choosing a game version

```yaml
environment:
  PZ_BRANCH: "public"     # Build 42, the current stable branch (default)
  PZ_BRANCH: "legacy41"   # Build 41
```

Recreate the container and SteamCMD switches the installation in the volume. No
rebuild, no new image.

**A Build 41 save cannot be loaded by Build 42, or the other way round.** If you
want to keep both, give each branch its own set of volumes rather than switching
back and forth on one world.

## Mods

Two settings, and they are not interchangeable:

```ini
WorkshopItems=2392709985;2882031973    # numeric Steam Workshop IDs: what to download
Mods=\ModIdOne;\ModIdTwo               # internal mod ids: what to load
```

- `WorkshopItems` takes the numeric id from the Workshop URL. The server
  downloads these itself on start; there is no separate download step.
- `Mods` takes the `id=` value from each mod's `mod.info` — not the Workshop
  title, not the folder name. One Workshop item can contain several mods, and
  then all of their ids belong here.
- **On Build 42, every entry in `Mods` needs a leading backslash** (`\ModId`).
  Build 41 does not. A missing backslash is the single most common reason mods
  download successfully and then quietly do not load.

Set them through the environment:

```yaml
environment:
  WORKSHOP_IDS: "2392709985;2882031973"
  MOD_IDS: "\\ModIdOne;\\ModIdTwo"
```

The container warns in the log when it sees a Build 42 mod id without a
backslash, and deliberately does not correct it — silently rewriting your
configuration would be worse than a warning you can act on.

If you would rather manage the mod lines by hand in the INI, set
`SELF_MANAGED_MODS=true` and the container will leave both alone.

Mods update when the server restarts, because that is when it re-checks the
Workshop. That is also the most common way a working server suddenly breaks, so
back up before a restart if your list is long.

## Memory

The default `PZ_MAX_RAM` is `4g`. That is a conservative default, not a
recommendation:

| Setup | Suggested heap | Host RAM needed |
|---|---|---|
| Build 41, up to 8 players | 3–4 GB | 6–7 GB |
| Build 42, 2–3 players | 4–6 GB | 8–9 GB |
| Build 42, real group with mods | 6–8 GB | 10–12 GB |

Build 42 streams the map using memory **outside** the Java heap, so the host
needs roughly 3 GB of headroom on top of whatever you set. A heap larger than the
machine can actually supply shows up as a container that restarts before it ever
becomes healthy.

The value is written into `ProjectZomboid64.json` and nowhere else, so there is
only ever one number to look at.

The Compose file caps the container at `PZ_MEM_LIMIT`, `7g` by default — the
default heap plus that headroom. The cap exists so an oversized heap takes down
the container instead of the host, where the OOM killer would pick a victim of
its own choosing. **Raise both together:**

```dotenv
PZ_MAX_RAM=6g
PZ_MEM_LIMIT=9g
```

Raising only the heap is refused at startup, before the download, with a message
naming both numbers. That is deliberate: the alternative is a server that runs
for an hour and is then killed mid-session.

## Backups

The sidecar takes a backup when it starts, then every `BACKUP_INTERVAL` (6 hours
by default), keeping `BACKUP_KEEP` generations (14). It asks the server to save
over RCON first, so the archive is consistent.

```bash
docker compose exec pz-backup backup-now      # take one right now
docker run --rm -v zomboid-server-docker_pz-backups:/b alpine ls -lh /b
```

`BACKUP_MODE=tar` (default) writes self-contained `.tar.zst` archives.
`BACKUP_MODE=dir` writes a plain directory copy instead, which deduplicating
tools such as Borg and restic handle far better — use that one if borgmatic or
similar already covers the directory.

**Read [`docs/backup-restore.md`](docs/backup-restore.md) and try the restore
once before you need it.** A restore procedure nobody has run is a guess.

## Metrics

A third container exports Prometheus metrics on port `9401`. It only reads: RCON
queries plus two read-only volume mounts, so it cannot change the server or the
backups.

**Container CPU, memory and uptime are deliberately not exported.** cAdvisor
already produces those for every container, and a second source for the same
number is a source of disagreement. What is exported is what cAdvisor cannot see.

| Metric | Meaning |
|---|---|
| `pz_up` | 1 when the server answered RCON on the last scrape |
| `pz_players_online` | Players connected |
| `pz_player_info{name}` | One series per connected player |
| `pz_server_info{build_id}` | The installed Steam build id |
| `pz_backup_last_run_timestamp_seconds` | When a backup was last attempted |
| `pz_backup_last_success_timestamp_seconds` | When one last succeeded |
| `pz_backup_last_size_bytes` | Size of the newest archive |
| `pz_backup_count` | Generations kept |
| `pz_scrape_errors_total{source}` | Failed collections, by source |

When the server is unreachable the player metrics are **omitted rather than set
to zero**. A server that is down is not a server with nobody on it, and a
dashboard must not make an outage look like a quiet evening.

`pz_player_info` carries player names as labels. On a busy public server the
series count grows with every player who has ever joined, so set
`PZ_EXPORT_PLAYER_NAMES=false` there.

### Scraping it

The port is not published. Put Prometheus on the same Docker network:

```bash
docker network create monitoring
docker compose -f docker-compose.yml -f docker-compose.monitoring.yml up -d
```

```yaml
scrape_configs:
  - job_name: project-zomboid
    static_configs:
      - targets: ["pz-exporter:9401"]
```

### JVM metrics

Off by default, because it loads third-party code into the game's JVM and opens
another listener. To turn it on:

```yaml
environment:
  PZ_JMX_METRICS: "true"
```

The server then serves `jvm_*` on port `9404` through the Prometheus JMX agent:
heap by area, garbage collection, threads.

To let Prometheus reach that port, add the second overlay:

```bash
docker compose -f docker-compose.yml \
  -f docker-compose.monitoring.yml \
  -f docker-compose.monitoring-jvm.yml up -d
```

```yaml
scrape_configs:
  - job_name: project-zomboid-jvm
    static_configs:
      - targets: ["pz-server:9404"]
```

It is a separate file because it is a separate decision: it joins `pz-server` to
the shared monitoring network, which makes RCON on port 27015 reachable from
every other container on that network. An attacker still needs the RCON
password, but the set of places one can be attempted from grows from this stack
to your whole monitoring stack. The plain monitoring overlay puts only the
exporter on that network and leaves the server where it was.

The useful one is `jvm_memory_used_bytes{area="heap"}` against
`jvm_memory_max_bytes{area="heap"}` — that pair is what actually tells you
whether `PZ_MAX_RAM` is too small.

### Dashboard

Import [`grafana/pz-dashboard.json`](grafana/pz-dashboard.json) and pick your
Prometheus when prompted. It shows server availability, players, backup age
against thresholds, backup size, the game build and — when enabled — heap against
its ceiling.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Container restarts before ever becoming healthy | Heap bigger than the host can supply | Lower `PZ_MAX_RAM`; check `free -g` |
| `This container may use N GiB, but PZ_MAX_RAM needs about M GiB` | `PZ_MAX_RAM` was raised without `PZ_MEM_LIMIT` | Set `PZ_MEM_LIMIT` to at least the M in the message |
| `... is not writable by uid 1000` | Bind mount owned by someone else | `sudo chown -R 1000:1000 <host directory>` |
| Mods download but never load | Missing backslash in `Mods` on Build 42, or a Workshop title used as a mod id | Use the `id=` from `mod.info`, prefix each with `\` |
| Friends cannot connect from outside | UDP ports not forwarded | Forward `16261/udp` and `16262/udp`; do not forward 27015 |
| Hangs at `Router detection/configuration starting` | UPnP probing, useless in a container | Set `UPnP=false` in `<SERVER_NAME>.ini`, restart |
| World reverted after a crash | Container was killed instead of stopped | Check `stop_grace_period` is 180s; restore a backup |
| `Steamcmd needs to be online to update` | The container has no route out | Check the network is not `internal: true`, and that the host has DNS |
| The same, plus `CreateBoundSocket: failed to create socket ... (38)`, while `curl` in the container works | Docker Engine 29.4.2 blocks the 32-bit socket call SteamCMD uses | `docker version --format '{{.Server.Version}}'`; upgrade Docker to 29.4.3 or later. Do not use `seccomp=unconfined` |
| Never turns healthy, but the log says it started | `RCON_PASSWORD` differs from `RCONPassword` in the INI | Make them match and restart |

More, with commands: [`docs/runbook.md`](docs/runbook.md).

## Images and versioning

| Image | Contents |
|---|---|
| `ghcr.io/swatpeacekeeper/zomboid-server-docker` | The server |
| `ghcr.io/swatpeacekeeper/zomboid-server-docker-backup` | The backup sidecar |
| `ghcr.io/swatpeacekeeper/zomboid-server-docker-exporter` | The metrics exporter |

| Tag | Meaning | Use it when |
|---|---|---|
| `2.0.1` | An exact release, as built on release day | You want a specific version and no surprises |
| `2.0.1-20261130` | That release, rebuilt on that date with the base packages of the day | You want security fixes, pinned |
| `2.0` | Newest patch of that minor, refreshed weekly while it is the newest minor | You want fixes but no new behaviour |
| `2` | Newest release of that major, refreshed weekly while it is the newest major | You accept new features, not breaking changes |
| `latest` | Newest release, refreshed weekly | You want the current version |
| `weekly` | Same image as `latest` | You want a name that says it moves |
| `edge` | Current `main` | You are testing unreleased changes |
| `sha-<commit>` | One exact commit | You need to pin something down precisely |

**Refreshes.** A release freezes the Debian and Ubuntu packages of the day it
was built, and fixes for those keep arriving afterwards. Every Monday, and on
any night the scan of `latest` fails, the newest release is rebuilt from its own
tag and passes the same scan, signature and end-to-end check as a release. The
rebuild moves `latest`, `weekly` and that release's `2.0` and `2`, and gets a
dated tag of its own. It never touches the exact version tag, so `2.0.1` stays
the image of release day. Only the newest release is refreshed: once 2.1.0
exists, `2.0` stays where its last refresh left it. A refresh changes packages,
never what this wrapper does, which is why it gets no CHANGELOG entry. A fix in
the Go standard library still needs a release, because Go is pinned in the
source.

Versions follow [semantic versioning](https://semver.org/), applied to **this
wrapper**, not to Project Zomboid:

- **Major** — a change that needs action from you: a renamed or removed variable,
  a changed volume layout, a different default that alters behaviour.
- **Minor** — new variables or features; existing setups keep working untouched.
- **Patch** — fixes only.

A version tag records what this wrapper does; it does not freeze the Project
Zomboid version. With `UPDATE_ON_START=true` the game updates itself from Steam
regardless. To pin a running instance completely, keep both the image digest and
the volume.

See [CHANGELOG.md](CHANGELOG.md) for what changed between versions.

### Verifying an image

Images published by the release workflow are signed and carry build provenance
and an SBOM. The signature is keyless: it is bound to this repository's workflow
identity and recorded in the public transparency log, which is why the command
below asks who signed rather than for a key.

It needs **cosign v3 or later.** The pipeline signs with cosign v3, which stores
the signature in a format cosign v2 does not look for, so cosign v2 answers
`no signatures found` even for a correctly signed image.

```bash
cosign verify ghcr.io/swatpeacekeeper/zomboid-server-docker:latest \
  --certificate-identity-regexp '^https://github\.com/SWATPeaceKeeper/zomboid-server-docker/' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

**Which images carry it:** everything from 2.0.0 onwards, plus `edge`,
`sha-<commit>` and every refresh. Releases before that — 1.2.1 and older — were
built by a pipeline that did not sign, so `cosign verify` on those answers
`no signatures found`, because there is nothing to find rather than because
something is wrong.

The SBOM (SPDX) and the build provenance (SLSA) are attached by BuildKit, not
by cosign, so `cosign download attestation` does not return them. Read them from
the registry instead:

```bash
docker buildx imagetools inspect ghcr.io/swatpeacekeeper/zomboid-server-docker:latest \
  --format '{{ json .SBOM }}'
docker buildx imagetools inspect ghcr.io/swatpeacekeeper/zomboid-server-docker:latest \
  --format '{{ json .Provenance }}'
```

They need no signature of their own: the signed digest is that of the image
index, and the index names the attestation manifest by its digest, so a valid
signature covers both.

None of this is required in order to run the images. It is here so that "it
comes from this repository" is something the registry can prove rather than
something this README asserts.

### How this is tested

- **Unit tests** (`bats`) cover the shell libraries as behaviour: INI patching
  keeps comments and unrelated keys, mod-list validation, branch selection,
  argument construction, backup rotation.
- **A Compose network check** proves a container on the stack's network can reach
  the internet, because an unreachable Steam is a silent, total failure.
- **An end-to-end smoke test** installs a real server, waits for healthy, saves
  over RCON, stops it and asserts a clean exit with a written world.
- **The release pipeline pulls back the image it just pushed** and runs that same
  smoke test against it, so the artefact you download is the one proven to boot.
- **It all runs weekly**, so a Project Zomboid update that breaks the image
  shows up on the badge instead of in your deployment. The published images are
  scanned for new vulnerabilities every night, which is cheap; booting a real
  server is not, and a game update that breaks it is not an hourly event.

## Credits

The graceful-shutdown mechanism and the in-place INI patching approach are
adapted from
[Danixu/project-zomboid-server-docker](https://github.com/Danixu/project-zomboid-server-docker)
(GPL-3.0), with attribution in the file headers. That project solved both
problems well and there was no sense in solving them again differently.

## Contributing

Bug reports, fixes and documentation corrections are welcome.
[CONTRIBUTING.md](CONTRIBUTING.md) has the build, test and lint commands — every
one of them runs in a container, so Docker is the only thing you need
installed.

Found a vulnerability? Please report it privately:
[SECURITY.md](SECURITY.md).

## AI assistance

This project is developed with AI assistance, and
[AI-POLICY.md](AI-POLICY.md) says exactly what that means, what verifies the
code regardless, and what the rules are for AI-assisted contributions.

## Licence

GPL-3.0-or-later. See [LICENSE](LICENSE).

Not affiliated with The Indie Stone or Valve. This project ships no game files;
Project Zomboid and SteamCMD remain subject to their own terms.
