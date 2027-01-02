# dev-base

Ubuntu 24.04 LTS-based development environment container with SSH access.

## Features

- **Base OS**: Ubuntu 24.04 LTS
- **SSH Server**: OpenSSH with key-based authentication only
- **Development Tools**: git, vim, tmux, curl, wget, build-essential, Python 3, Go, GitHub CLI (`gh`), Cloudflare Tunnel daemon (`cloudflared`)
- **Node.js**: Latest official binary with signed manifest verification (amd64)
- **Package Manager**: pnpm (installed globally)
- **Shell**: Zsh with Oh My Zsh framework
- **User**: `work` user (UID/GID 1001) with `/home/work` as its home and sudo privileges
- **Codex**: Pre-installed CLI
- **OpenCode**: Pre-installed CLI
- **Pi**: Pre-installed CLI
- **Google Workspace CLI** (`gwscli`): Pre-installed CLI (`@googleworkspace/gwscli`) for working with Google Workspace APIs from the terminal.
- **Cloudflare CLI** (`cf`): Pre-installed CLI for the Cloudflare API and Workers projects. The npm package installs two equivalent commands: `cf` and `cloudflare`. It requires Node.js 22.18+, which the image's latest-Node install satisfies. It is installed under `/opt/cf` with an npm `overrides` entry forcing its transitive `ws` dependency to the patched 8.23.4 release (upstream `miniflare` pins 8.23.1), and both binaries are linked into `/usr/local/bin`.
- **Nexus CLI** (`nexus`): Pre-installed Fireworks AI CLI for routing coding harnesses (Claude Code, Codex, OpenCode, Pi, and others) through Fireworks models. Installed to the system path `/opt/nexus/cli` with a launcher at `/usr/local/bin/nexus`, so it survives the bind-mounted `/home/work`. Per-user config and keys live in `~/.nexus` and persist with the home directory.
- **Agently Mail CLI** (`agently-cli`) and **`agently-mail` skill**: Pre-installed QQ Mail agent mail CLI (`@tencent-qqmail/agently-cli`) and the matching agent skill from `https://agent.qq.com`. The skill is stored under `/opt/agent-skills/agently-mail` and linked into `~/.agents/skills/agently-mail` at build time and container startup, so it remains available when `/home/work` is bind-mounted without overwriting a user-installed copy. Run `agently-cli auth login` to authorize an account.

Node.js, `pnpm`, GitHub CLI (`gh`), `cloudflared`, Codex, OpenCode, Pi, the
Google Workspace CLI (`gwscli`), the Cloudflare CLI (`cf`), the Nexus CLI
(`nexus`), and the Agently Mail CLI (`agently-cli`) are preinstalled during the image build so they are immediately
available in SSH sessions.
`cloudflared` is installed from Cloudflare's official APT repository without a
version pin, so each image build uses the repository's latest release. CI uses
`--pull --no-cache` to ensure all installation layers are refreshed on every
workflow run. The Dockerfile
authenticates the latest Node.js release manifest with tracked release keys
before verifying the downloaded archive checksum. `pnpm`, Codex, OpenCode, Pi, the Google Workspace CLI (`gwscli`), and the Cloudflare CLI (`cf`) are installed from npm over HTTPS and
follow npm's standard registry trust model rather than the extra signed-manifest
flow used for Node.js. `agently-cli` is installed from npm over HTTPS, and the
`agently-mail` skill is downloaded during the build by the `skills` CLI from the
`https://agent.qq.com` well-known endpoint; it publishes no independent
checksum and follows the same HTTPS trust model. The Nexus CLI (`nexus`) is installed by its official
installer fetched over HTTPS from `https://nexus.fireworks.ai/install.sh`; the
installer downloads the latest GitHub release tarball pinned to a commit SHA but
publishes no independent checksum, so it follows the same HTTPS trust model as
the npm-installed CLIs. The Dockerfile resolves the latest release tag from the
`releases/latest` redirect and its commit SHA with `git ls-remote`, then passes
the SHA-pinned `codeload.github.com` tarball via `NEXUS_TARBALL_URL`, avoiding
the rate-limited unauthenticated `api.github.com` endpoints that returned HTTP
422 from shared GitHub Actions runner IPs. GitHub CLI is
installed from GitHub's official Debian repository; its archive keyring is
verified with a tracked SHA256 checksum before `apt` uses it. The Cloudflare
repository key is verified the same way.

## Usage

### Pull and Run

```bash
# Pull the image
docker pull ghcr.io/meixg/docker-images/dev-base:latest

# Run with SSH access
# Container name is optional, helps with management (e.g., docker stop dev-base)
export TAILSCALE_IP="$(tailscale ip -4)"
mkdir -p "${HOME}/docker-homes/dev-base"
docker run -d -p "${TAILSCALE_IP}:2222:22" \
  --name dev-base \
  -e SSH_PUB_KEY="$(cat ~/.ssh/id_rsa.pub)" \
  -v "${HOME}/docker-homes/dev-base:/home/work" \
  ghcr.io/meixg/docker-images/dev-base:latest

# Connect from the tailnet through the desktop's MagicDNS hostname
ssh -p 2222 work@<desktop-magicdns-hostname>
```

### Docker Compose

The included `compose.yaml` runs the published image and exposes its SSH server on
host port `2222`, bound only to the desktop's Tailscale IPv4 address. A listening
socket binds an IP address rather than a MagicDNS hostname, so resolve the local
Tailscale address before starting the service. Compose stops with an error if
`TAILSCALE_IP` or `SSH_PUB_KEY` is unset or empty.

```bash
cd dev-base

# Start the container
export TAILSCALE_IP="$(tailscale ip -4)"
export SSH_PUB_KEY="$(cat ~/.ssh/id_rsa.pub)"
export DOCKER_HOMES_ROOT="${HOME}/docker-homes"
mkdir -p "${DOCKER_HOMES_ROOT}/dev-base"
docker compose up -d

# Connect over SSH from a device in the same tailnet. The MagicDNS hostname is
# used by the client; Compose binds the corresponding Tailscale IP address.
ssh -p 2222 work@<desktop-magicdns-hostname>
```

Verify that Docker published the port only on the Tailscale address, then inspect
or stop the service:

```bash
docker compose port dev-base 22
docker compose logs -f
docker compose down
```

If your public key uses a different filename, replace `~/.ssh/id_rsa.pub` with
that path. To use another host port, change the `2222` side of the port mapping
in `compose.yaml`. If the desktop leaves and rejoins the tailnet and receives a
new Tailscale IP, recreate the service after refreshing `TAILSCALE_IP`.

### Environment Variables

- `SSH_PUB_KEY` - SSH public key for `work` user (required)
- `TAILSCALE_IP` - desktop's Tailscale IPv4 address, normally from
  `tailscale ip -4` (required by Compose)

## Host Isolation Scripts

Run the host isolation scripts from the `dev-base` directory before starting the
container. Both scripts require root because they change host-wide Docker or UFW
configuration. Neither script enables UFW automatically.

Recommended first-time setup:

```bash
cd dev-base

# Restarts Docker. Run this before dev-base or other important containers.
sudo ./host-userns-remap.sh apply

# Installs the persistent private-network egress rules.
sudo ./host-firewall.sh apply

export TAILSCALE_IP="$(tailscale ip -4)"
export SSH_PUB_KEY="$(cat ~/.ssh/id_rsa.pub)"
docker compose up -d
```

### User Namespace Remapping

`host-userns-remap.sh` sets Docker's `userns-remap` daemon option to `default`.
Container UID 0 is then mapped to an unprivileged high-numbered host UID instead
of host UID 0.

```bash
# Enable, inspect, or disable the setting
sudo ./host-userns-remap.sh apply
sudo ./host-userns-remap.sh status
sudo ./host-userns-remap.sh remove

# For explicitly authorized non-interactive use
sudo ./host-userns-remap.sh apply --yes
```

Before modifying `/etc/docker/daemon.json`, the script validates that it is a
JSON object and refuses symlinks. It preserves other daemon settings, writes a
timestamped backup, restarts Docker, verifies the live `name=userns` security
option and the `dockremap` entries in `/etc/subuid` and `/etc/subgid`, and
automatically restores the previous configuration if restart or verification
fails. It also reloads an installed UFW/Docker integration after the Docker
restart.

Enabling or disabling this setting interrupts all running containers. Enabling
it makes existing images, containers, and volumes temporarily invisible because
Docker uses a remapped storage area; it does not delete them. Disabling it makes
objects created under remapping unavailable and makes the older non-remapped
objects visible again. Re-pull or rebuild the image and recreate `dev-base`.
Bind-mount ownership, `--network=host`, `--pid=host`, `--privileged`, and some
volume drivers also have user-namespace compatibility constraints. The
`~/docker-homes/dev-base` source must be writable by the remapped form of
container UID/GID `1001:1001`; preserve the ownership of a working directory
when relocating it, and prepare newly-created sources for the active mapping
before starting Compose.

The script refuses to overwrite or remove a custom `userns-remap` mapping and
does nothing when Docker is already running in rootless mode. In a non-interactive
session it requires `--yes`; interactively it asks before restarting Docker.

### Host Firewall Boundary

The `restricted` Compose network uses the stable host bridge interface name
`devbase0`. This makes it possible for host firewall rules to identify traffic
from this container without relying on a changing Docker subnet or container IP.
IPv6 is disabled on this network and the container's `NET_RAW` capability is
dropped, preventing IPv6 LAN bypass and raw-packet scanning respectively.
Compose itself does not enforce destination-based egress policy: add persistent
host firewall rules that reject traffic entering from `devbase0` when it is
addressed to the host itself, RFC1918 networks, Tailscale CGNAT addresses,
link-local ranges, IPv6 ULA/link-local ranges, and multicast. Keep public internet
egress only if Codex needs it.

Apply both an input rule and forwarding rules. A forwarding-only `DOCKER-USER`
rule does not cover traffic addressed directly to the Docker host. Test the
policy from inside the container against the router, the desktop's LAN address,
another household device, and a public HTTPS endpoint before treating the
boundary as effective.

On Omarchy, install the persistent UFW rules before starting the container. Run
this again after any independent Docker daemon restart so the live
`DOCKER-USER` to UFW integration is reloaded:

```bash
cd dev-base
sudo ./host-firewall.sh apply
```

The script is idempotent and manages only rules carrying its
`dev-base-isolation` marker. It deliberately refuses to enable UFW automatically,
because changing the host's global firewall state could interrupt remote access.
Use these commands to inspect or remove its rules:

```bash
sudo ./host-firewall.sh status
sudo ./host-firewall.sh remove
```

The script requires Docker's iptables backend and the Omarchy-provided
`ufw-docker` command. It fails closed when `DOCKER-USER` is unavailable rather
than claiming protection under Docker's native nftables backend. The rules apply
only to the `devbase0` network used by Compose; the standalone `docker run`
examples do not use this strict egress boundary.

## Security Configuration

### SSH Hardening

The SSH server is configured with the following security measures:

| Setting | Value | Purpose |
|---------|-------|---------|
| `PasswordAuthentication` | `no` | Only allow public key authentication |
| `KbdInteractiveAuthentication` | `no` | Disable keyboard-interactive authentication |
| `PermitRootLogin` | `no` | Disable root SSH access |
| `AllowUsers` | `work` | Only allow the work user to log in |
| `MaxAuthTries` | `3` | Limit authentication attempts |
| `ClientAliveInterval` | `300` | Check connection every 5 minutes |
| `ClientAliveCountMax` | `2` | Disconnect after 10 min timeout |
| `X11Forwarding` | `no` | Disable X11 forwarding |
| `AllowTcpForwarding` | `no` | Disable TCP forwarding |

These settings are applied via `/etc/ssh/sshd_config.d/10-hardening.conf`, and the image validates them with `sshd -t` during build and container startup.

### NOPASSWD Sudo Trade-off

**Configuration**: The `work` user has passwordless sudo access (`NOPASSWD:ALL`).

**Justification**:
- This is a **personal development environment**, not a production server
- SSH access requires a private key - authentication is already enforced
- All SSH hardening measures are in place (no password login, no root login, limited users)
- The security barrier is the SSH private key; once authenticated, convenience is prioritized

**Risk Assessment**:
- If the SSH private key is compromised, an attacker has full container access
- This is acceptable for personal development use where the key owner is trusted
- For public/shared deployments, consider requiring a sudo password

**To Change**:
If you require sudo password authentication, modify the Dockerfile:
```dockerfile
# Change from:
echo "work ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/work
# To:
echo "work ALL=(ALL) ALL" > /etc/sudoers.d/work
```
Then set a password for the `work` user.

## Dependency Update Policy

The Ubuntu 24.04 base image, APT packages, Node.js, `cloudflared`, pnpm, Codex,
OpenCode, Pi, the Google Workspace CLI (`gwscli`), the Cloudflare CLI (`cf`),
the Nexus CLI (`nexus`), the Agently
Mail CLI (`agently-cli`), the `agently-mail` skill, and the Paseo packages are intentionally installed
without fixed version numbers. Every CI image build uses `--pull --no-cache`, so it picks up
the latest available releases. The build also upgrades the base image's
`login`/`passwd` (shadow-utils) packages to the latest noble-updates/security
release, because the base image lagged behind the fix for CVE-2026-150246 and
the Trivy gate scans OS packages too. `pnpm` is installed as `pnpm@>=12.27.0` rather
than unversioned: 12.27.0 is the first release that bundles a patched `node-tar`
(8.x), and the lower bound keeps the build from resolving to a release that
still carries the vulnerable 7.x line. Above that floor it follows the newest
published release. The Node.js archive is verified against the latest upstream
`SHASUMS256.txt.asc` manifest after that manifest is authenticated with the
tracked Node.js release keys. Using the unversioned `latest` endpoint is
intentional here to preserve the main branch's rolling-toolchain behavior; use
an image SHA tag when you need a reproducible environment.

Oh My Zsh is cloned from its default branch at build time, so it also follows
the latest upstream release.

Use an image SHA tag when a reproducible toolchain is required.

The Node.js release-key revision, APT repository key checksums, and GitHub
Actions commit SHAs remain fixed as supply-chain trust anchors rather than
software-version pins. The images are built for `linux/amd64` only.

## Local Development

```bash
# Build locally with the latest base image and dependencies
cd dev-base
docker build --pull --no-cache -t dev-base .

# Run the smoke test against a locally built image
./smoke-test.sh dev-base

# Run locally
# Container name is optional, helps with management
export TAILSCALE_IP="$(tailscale ip -4)"
docker run -d -p "${TAILSCALE_IP}:2222:22" \
  --name dev-base \
  -e SSH_PUB_KEY="$(cat ~/.ssh/id_rsa.pub)" \
  -v "${HOME}/docker-homes/dev-base:/home/work" dev-base

# Connect
ssh -p 2222 work@<desktop-magicdns-hostname>
```

## Image Rebuild Policy

- Changes to files under `dev-base/` (including `Dockerfile`, `entrypoint.sh`, and `.zshrc`) trigger the publish workflow on pushes to `main`.
- The publish workflow also performs a scheduled rebuild every Monday at 03:00 UTC.
- Every workflow build pulls the latest `ubuntu:24.04` base image and bypasses BuildKit cache for all build layers.
- This rolling policy prioritizes fresh dependencies over reproducibility; use an image SHA tag when reproducibility is required.

## CI Verification and Supply Chain Metadata

- CI builds a local `dev-base` smoke-test image before publishing and runs `sshd -t`.
- The smoke test starts the container, verifies the hardened SSH configuration, checks that `sshd` stays alive, and confirms public-key login works while root and password logins fail.
- CI also verifies the preinstalled `node`, `pnpm`, `zsh`, `tmux`, `gh`, `cloudflared`, `codex`, `pi`, `opencode`, `gwscli`, `cf`, `nexus`, and `agently-cli` commands, plus the `agently-mail` skill.
- Trivy scans the image for `HIGH` and `CRITICAL` OS and application vulnerabilities before publish; any non-waived finding fails the workflow.
- Temporary Trivy waivers must be recorded in `.trivyignore.yaml` with the vulnerability ID and a justification.
- Published images include an SBOM attestation and GitHub build provenance attestation in GHCR.

## Container User

The container runs as `root` (required for SSH server to bind port 22).
All SSH login sessions are as the `work` user, whose home is `/home/work`.
