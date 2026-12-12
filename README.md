<div align="center">

<p>
<a href="https://trendshift.io/repositories/25042?utm_source=repository-badge&amp;utm_medium=badge&amp;utm_campaign=badge-repository-25042" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/repositories/25042" alt="1jehuang/jcode | Trendshift" width="250" height="55"></a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/jcode-mark-dark.png">
  <img src="assets/brand/jcode-mark.png" alt="jcode drafted torus logo" width="160">
</picture>

# jcode

<p>
  <strong>High-performance coding agents.</strong><br>
  Run dozens of agents in parallel without melting your machine. More agents, less RAM, no lag.
</p>

[![Last Commit](https://img.shields.io/github/last-commit/1jehuang/jcode/master?style=flat-square&logo=github)](https://github.com/1jehuang/jcode/commits/master)
[![GitHub Stars](https://img.shields.io/github/stars/1jehuang/jcode?style=flat-square&logo=github)](https://github.com/1jehuang/jcode/stargazers)
[![GitHub Downloads](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2F1jehuang%2Fjcode%2Fmaster%2Fdocs%2Fbadges%2Fdownloads.json&style=flat-square&logo=github)](https://github.com/1jehuang/jcode/releases)

[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/nBe9vGyK9a)
[![Y Combinator](https://img.shields.io/badge/Y%20Combinator-S26-F26625?style=flat-square&logo=ycombinator&logoColor=white)](https://www.ycombinator.com/companies/jcode)
[![X (Twitter)](https://img.shields.io/badge/follow-%401jehuang-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/1jehuang)

</div>

<div align="center">

  <a href="https://github.com/1jehuang/jcode/releases/download/readme-assets/jcode-performance-demo-2026-10.mp4">
    <img src="https://github.com/1jehuang/jcode/releases/download/readme-assets/jcode-performance-demo-2026-10-30fps.webp" alt="jcode performance demonstration" width="900">
  </a>

  <p><em>jcode performance demonstration (1x speed)</em></p>

<a href="https://github.com/1jehuang/jcode/releases/download/readme-assets/jcode-yc-launch.mp4">
  <img src="https://github.com/1jehuang/jcode/releases/download/readme-assets/jcode-yc-launch.webp" alt="jcode YC launch video" width="800">
</a>

</div>

<div align="center">

## Installation

</div>

```bash
# macOS & Linux
curl -fsSL https://jcode.sh/install | bash
```

**Windows:** Open PowerShell (not Git Bash) and run:

```powershell
irm https://jcode.sh/install.ps1 | iex
jcode
```

The installer picks x64 or ARM64 automatically. You can use your existing terminal. See [Windows setup and troubleshooting](docs/WINDOWS.md) if `jcode` is not found.

Want to switch to prereleases (Linux x86_64) and live-update running sessions? Run:

```bash
curl -fsSL https://jcode.sh/install | bash -s -- --prerelease
```

Already on a recent build? You can also run `jcode update --prerelease` (or `/update prerelease` inside jcode), and switch back anytime with `jcode update --stable` (or `/update stable`). See [Update channels](docs/UPDATE_CHANNELS.md) and [Linux self-dev prereleases](RELEASING.md#linux-self-dev-prereleases).

<div align="center">

## Benches

</div>

### RAM per additional session (headless)

| Tool | First session | Each additional session | Comparison (additional) |
|---|---|---|---|
| **jcode** | **71.3 MB** | **~3.3 MB** | baseline |
| **OpenCode** | 637.1 MB | ~5.9 MB | **1.8× more RAM** |
| **pi** | 84.0 MB | ~79.6 MB | **24.1× more RAM** |
| **Claude Code** | 272.9 MB | ~169.3 MB | **51.3× more RAM** |
| **Codex CLI** | 398.6 MB | ~194.1 MB | **58.8× more RAM** |

[Reproduce](scripts/bench_headless_memory.py).

### Time to first input

Time until typed text appears on screen, across 10 interactive launches.

| Tool | Time to first input | Comparison |
|---|---|---|
| **jcode** | **19.1 ms** | baseline |
| **pi** | 596.4 ms | **31.2× slower** |
| **Codex CLI** | 905.8 ms | **47.4× slower** |
| **OpenCode** | 1047.9 ms | **54.9× slower** |
| **Claude Code** | 3512.8 ms | **183.9× slower** |

Full numbers on [jcode.sh](https://jcode.sh).

<div align="center">

## Screenshots

[Browse the interactive gallery on jcode.sh](https://jcode.sh/#screenshots).

<table>
  <tr>
    <td align="center"><a href="https://jcode.sh/screenshots/inline-image-rendering.webp"><img src="https://jcode.sh/screenshots/thumbs/inline-image-rendering.webp" alt="Jcode rendering screenshots inline after reading image files" width="440" /></a><br>Inline images</td>
    <td align="center"><a href="https://jcode.sh/screenshots/resume-menu.webp"><img src="https://jcode.sh/screenshots/thumbs/resume-menu.webp" alt="Jcode resume menu with a session list and preview" width="440" /></a><br>Resume menu</td>
  </tr>
  <tr>
    <td align="center"><a href="https://jcode.sh/screenshots/latex-math-rendering.webp"><img src="https://jcode.sh/screenshots/thumbs/latex-math-rendering.webp" alt="Jcode rendering LaTeX mathematics inline" width="440" /></a><br>Inline LaTeX</td>
    <td align="center"><a href="https://jcode.sh/screenshots/cache-cold-notification.webp"><img src="https://jcode.sh/screenshots/thumbs/cache-cold-notification.webp" alt="Jcode warning that the prompt cache went cold" width="440" /></a><br>Cache cold notification</td>
  </tr>
</table>

</div>

## Swarm

Spawn two or more agents in the same repo, and they will automatically be managed by the server to allow native collaboration. When agent A edits a file that agent B has read (code shifting under its feet), the server notifies agent B. Agent B can ignore it if it is not relevant, or it can check the diff to make sure that it doesn't conflict. Each agent has messaging abilities, capable of DMing just one agent, broadcasting to all other agents hosted by the server, or just agents working in that repo. This allows you to spawn multiple sessions in the same repo, and have all conflicts automatically resolved.

Agents are also able to spawn their own swarms autonomously. They have a swarm tool which allows them to spawn in their own teamates to accomplish tasks in parallel. Doing so turns the main agent into a coordinator and the spawned agents into workers. Groups of agents, their messaging channels, their completion statuses, etc are all automatically managed. This can be done headlessly or headed.


## OAuth and Providers

Supports a [wide range of providers](https://jcode.sh/docs#providers), including Claude OAuth and OpenAI Codex OAuth.

## Customizability / Self-Dev

Jcode is inventing a new form of customizability. One that doesn't limit you to what a plugin or extension can do. Tell your jcode agent to enter self dev mode, and it will start modifying its own source code. Jcode is optimized to iterate on itself. There is significant infrastructure around self development, which allows it to edit, build, and test its own source code, then reload its own binary and continue work in your (potentially many) sessions, fully automatically.


<!-- Add self-dev demo thumbnail/video and fuller writeup here. -->

## Other

- [Token optimization](docs/HARNESS.md#token-optimization)
- [KV cache](docs/HARNESS.md#kv-cache)
- [Hill-climbable measurements](docs/HARNESS.md#hill-climbable-measurements)

## Docker Development Environment

`scripts/docker_dev.sh` builds jcode inside a Docker container and keeps the
container's network wired directly to the host so that local LLM servers,
OAuth callbacks, and any other `localhost` service are reachable at `127.0.0.1`
inside the container, exactly as on the host (using `--network=host` on Linux).

### Quick start

```bash
# 1. Build the Docker image and open an interactive shell
scripts/docker_dev.sh

# 2. Inside the container – build and install jcode
scripts/dev_cargo.sh build --release -p jcode --bin jcode
scripts/install_release.sh   # installs to /root/.local/bin/jcode

# 3. Verify
jcode --version
```

Or do steps 2–3 automatically in one command:

```bash
scripts/docker_dev.sh --install
```

### Provider / credential configuration

Your existing credentials and provider config are mounted **read-write** into
the container automatically:

| Host path | Container path | Contains |
|---|---|---|
| `~/.jcode` | `/root/.jcode` | auth tokens, sessions, config.toml |
| `~/.config/jcode` | `/root/.config/jcode` | provider env files, MCP config |

This means any provider you have set up on the host works immediately inside
the container without re-authenticating.

To add or switch providers inside the container, use the same commands as usual:

```bash
# Interactive login (browser opens on the host because the network is shared)
jcode login --provider claude

# Or configure a local/LAN model server
jcode provider add local-llm \
  --base-url http://localhost:8000/v1 \
  --model my-model \
  --no-api-key \
  --set-default
```

Pass extra environment variables from the host:

```bash
scripts/docker_dev.sh --env OPENROUTER_API_KEY=sk-... --env ANTHROPIC_API_KEY=sk-...
```

### Host-port access

On **Linux** the container shares the host network namespace (`--network=host`):
every service listening on `localhost` on the host is equally reachable inside
the container.

On **macOS / Windows** Docker runs inside a VM, so `--network=host` only spans
the VM boundary.  The script automatically adds `host.docker.internal` as a
hostname that resolves to the host machine.  Update your provider base URLs to
use that hostname instead of `127.0.0.1`:

```bash
jcode provider add local-llm \
  --base-url http://host.docker.internal:8000/v1 \
  --model my-model \
  --no-api-key
```

### SSH access

Pass `--ssh` to start an OpenSSH daemon inside the container.  Your
`~/.ssh/id_rsa.pub` is injected automatically as an authorized key (override
with the `SSH_PUBKEY_FILE` env var).

| Host networking | SSH port | Connect command |
|---|---|---|
| Linux (`--network=host`) | 2222 (container-internal, no `-p` publish needed) | `ssh -p 2222 root@localhost` |
| macOS / Windows (bridge) | 2222 (published from container port 22) | `ssh -p 2222 root@localhost` |

> **Note:** On Linux with `--network=host`, Docker's `-p` publish flags are
> ignored.  The script automatically configures sshd to listen on port 2222
> inside the container (avoiding a conflict with the host's own sshd on
> port 22).

```bash
scripts/docker_dev.sh --ssh

# Connect from another terminal or IDE
ssh -p 2222 root@localhost

# VS Code Remote-SSH: add this to ~/.ssh/config
#   Host jcode-dev
#     HostName localhost
#     Port 2222
#     User root
```

SSH is useful for IDE integrations (VS Code Remote-SSH, JetBrains Gateway) and
remote access from another machine on the same network.

### Useful commands

| Command | Effect |
|---|---|
| `scripts/docker_dev.sh` | Start container + open shell (builds image if needed) |
| `scripts/docker_dev.sh --build-only` | Rebuild the Docker image and exit |
| `scripts/docker_dev.sh --install` | Build + install jcode, then attach |
| `scripts/docker_dev.sh --ssh` | Also start SSH daemon (port 2222) |
| `scripts/docker_dev.sh --exec` | Open extra shell in running container |
| `scripts/docker_dev.sh --stop` | Stop and remove the container |
| `scripts/docker_dev.sh --env K=V` | Pass extra env var into container |

### Build cache

Cargo registry, git sources, sccache objects, and the compiled `target/`
directory are stored under `~/.cache/jcode-docker-dev/` on the host.
Override with `JCODE_DEV_CACHE_DIR`.  This means builds after the first one
are fast even if you recreate the container.

The container automatically sets `CARGO_TARGET_DIR=/work/target/docker`, which
maps to `~/.cache/jcode-docker-dev/target` on the host.  All builds — whether
run via `--install` or interactively inside the container — write to this
isolated directory and never touch the host's own `target/` tree.

### Environment variables

| Variable | Default | Description |
|---|---|---|
| `JCODE_DEV_IMAGE` | `jcode-dev` | Docker image tag |
| `JCODE_DEV_CONTAINER` | `jcode-dev` | Container name |
| `JCODE_DEV_CACHE_DIR` | `~/.cache/jcode-docker-dev` | Build-cache root on host |
| `SSH_PUBKEY_FILE` | `~/.ssh/id_rsa.pub` | Public key injected for SSH |
| `JCODE_DEV_EXTRA_MOUNTS` | _(none)_ | Space-separated extra `-v` mount specs |
