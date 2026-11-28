# Blackcoin More Docker Images

This repository provides Docker configurations for running **Blackcoin More**—an advanced, energy-efficient Proof-of-Stake (PoS) cryptocurrency client.

It features multi-architecture support (`linux/amd64` and `linux/arm64`) and offers two main variants tailored for different needs: **Minimal** (`scratch`-based) and **Debian/Full** (`debian:trixie-slim`-based).

---

## 📦 Official Docker Hub Images (`blackcoinorg`)

| Release | Minimal (`scratch`) | Full (`debian:trixie-slim`) |
|---|---|---|
| **v28.4.1** | `blackcoinorg/blackcoin-more-28.4.1-minimal:28.x` | `blackcoinorg/blackcoin-more-28.4.1-debian:28.x` |
| **v26.2.1** | `blackcoinorg/blackcoin-more-26.2.1-minimal:master` | `blackcoinorg/blackcoin-more-26.2.1-debian:master` |

> [!NOTE]
> **Multi-Architecture Manifests:** Official images on [Docker Hub (`blackcoinorg`)](https://hub.docker.com/u/blackcoinorg) publish unified multi-arch manifests supporting both `linux/amd64` (`x86_64`) and `linux/arm64`. Docker automatically pulls the architecture matching your system.

---

## 📦 Image Variants

### 1. ⚡ The Minimal Image (`Dockerfile.minimal.release`)
Built **`FROM scratch`** for a minimal attack surface and an ultra-lightweight footprint. Designed specifically for secure, production-grade staking nodes and RPC servers.
* **Zero Overhead**: No package manager, no system shell (`/bin/sh` or `/bin/bash`), and no unnecessary system utilities.
* **Stripped Binaries**: Contains only the compiler-stripped Blackcoin More binaries and their direct shared-library dependencies.
* **High Security**: Without a shell, the container has a near-zero attack surface.
* **Pre-bundled Utilities**: Includes `bc`, `jq`, CA certificates, and NSS/DNS libraries.

### 2. 🐧 The Full/Debian Image (`Dockerfile.release`)
Built **`FROM debian:trixie-slim`** to provide a familiar environment for developers and administrators.
* **Shell Support**: Contains a standard shell (`bash` / `sh`), making it easy to attach, inspect, and debug.
* **Standard Environment**: Binaries are installed in `/usr/local/bin` on `PATH`, along with `bc`, `jq`, and `ca-certificates`.
* **Easy Orchestration**: Ideal when you need companion scripts, diagnostics, or interactive terminal access.

---

## ⚙️ Ports Reference

Both images expose the same network ports:

| Port | Protocol | Network | Description |
|---|---|---|---|
| **15714** | TCP | Mainnet | Peer-to-Peer (P2P) network communications |
| **15715** | TCP | Mainnet | RPC Server interface |
| **25714** | TCP | Testnet | Peer-to-Peer (P2P) network communications |
| **25715** | TCP | Testnet | RPC Server interface |

---

## 🚀 How to Run the Images

Both images can be run either as a **non-root user** (recommended for production security) or as **root** (quick start).

Replace `blackcoinorg/blackcoin-more-28.4.1-minimal:28.x` with `blackcoinorg/blackcoin-more-26.2.1-minimal:master` (or the `-debian` variants) as needed.

### Option A: Running the Minimal Image (`scratch`-based)

#### 1. Secure Execution as a Non-Root User (Recommended — Linux / macOS / WSL2)
* **Create the Data Directory First:** Run `mkdir -p ~/.blackmoreDocker` before starting the container so Docker does not auto-create it owned by `root:root`.
* **User and Group IDs:** Passing `--user $(id -u):$(id -g)` matches your host UID/GID and avoids volume permission issues (typically `1000:1000` on Linux or `501:20` on macOS).
* **Directory Resolution:** Because the `scratch` image has no `/etc/passwd`, the default home directory resolves to `/`, so `~/.blackmore` maps to `/.blackmore` inside the container.
* **Local Loopback Binding:** Binding RPC (`15715`) to `127.0.0.1` keeps it accessible only locally or via SSH tunnel.

```bash
mkdir -p ~/.blackmoreDocker
docker run -itd \
  --name blackcoindocker \
  --user $(id -u):$(id -g) \
  -p 127.0.0.1:15714:15714 \
  -p 127.0.0.1:15715:15715 \
  -v ~/.blackmoreDocker:/.blackmore \
  blackcoinorg/blackcoin-more-28.4.1-minimal:28.x \
  blackmored
```

> [!TIP]
> **Windows (PowerShell):** Omit `--user $(id -u):$(id -g)` and use a named volume (or a Windows path like `C:\blackmore:/root/.blackmore`):
> ```powershell
> docker run -d --name blackcoindocker -p 127.0.0.1:15714:15714 -p 127.0.0.1:15715:15715 -v blackmore-data:/root/.blackmore blackcoinorg/blackcoin-more-28.4.1-minimal:28.x blackmored
> ```

#### 2. Running as Root (Quick Start)
When running as root, the default data directory in the container resolves to `/root/.blackmore`:

```bash
docker run -d \
  --name blackcoin-node \
  -p 15714:15714 \
  -p 15715:15715 \
  -v /path/to/local/data:/root/.blackmore \
  blackcoinorg/blackcoin-more-28.4.1-minimal:28.x \
  blackmored
```

---

### Option B: Running the Full Image (`debian:trixie-slim`-based)

#### 1. Secure Execution as a Non-Root User (Recommended)
```bash
mkdir -p ~/.blackmoreDocker
docker run -itd \
  --name blackcoin-node-full \
  --user $(id -u):$(id -g) \
  -p 127.0.0.1:15714:15714 \
  -p 127.0.0.1:15715:15715 \
  -v ~/.blackmoreDocker:/.blackmore \
  blackcoinorg/blackcoin-more-28.4.1-debian:28.x \
  blackmored
```

#### 2. Running as Root (Quick Start)
```bash
docker run -d \
  --name blackcoin-node-full \
  -p 15714:15714 \
  -p 15715:15715 \
  -v /path/to/local/data:/root/.blackmore \
  blackcoinorg/blackcoin-more-28.4.1-debian:28.x \
  blackmored
```

---

## 💻 Interacting with the Node

Execute RPC commands on the running node using `blackmore-cli` (replace the container name with `blackcoindocker` or `blackcoin-node-full`).

### Interacting with the Minimal Image
Since there is no shell, invoke `blackmore-cli` directly via `docker exec`:

```bash
# Get blockchain info
docker exec blackcoindocker /usr/local/bin/blackmore-cli getblockchaininfo

# Check wallet info
docker exec blackcoindocker /usr/local/bin/blackmore-cli getwalletinfo

# Safely stop daemon
docker exec blackcoindocker /usr/local/bin/blackmore-cli stop
```

### Interacting with the Full Image
For the Debian image, you can invoke `blackmore-cli` directly or attach an interactive `bash` shell:

```bash
# Get blockchain info directly
docker exec blackcoin-node-full blackmore-cli getblockchaininfo

# Alternatively, open an interactive bash shell in the container
docker exec -it blackcoin-node-full bash

# (Inside container shell)
blackmore-cli getwalletinfo
blackmore-cli getstakinginfo
exit
```

---

## 🐳 Docker Compose Example

Create a `docker-compose.yml` file for a non-root deployment:

```yaml
services:
  # Staking Node Config
  blackmored:
    image: blackcoinorg/blackcoin-more-28.4.1-minimal:28.x   # Or blackcoinorg/blackcoin-more-28.4.1-debian:28.x
    container_name: blackcoindocker
    user: "${UID:-1000}:${GID:-1000}"   # Dynamically maps host UID/GID (defaults to 1000:1000)
    restart: unless-stopped
    ports:
      - "127.0.0.1:15714:15714"
      - "127.0.0.1:15715:15715"
    volumes:
      - ~/.blackmoreDocker:/.blackmore
    command: ["blackmored", "-printtoconsole"]
```

Start the service with:
```bash
docker compose up -d
```

---

## 🛠️ Building the Images Locally

Place your compiled Linux `blackmore*` binaries into `bin/amd64/` (for `x86_64`) or `bin/arm64/` (for `aarch64`), then build directly with `Dockerfile.release` or `Dockerfile.minimal.release`:

```bash
# Minimal image (scratch-based) — replace amd64 with arm64 on ARM64
docker build --build-arg TARGETARCH=amd64 -f Dockerfile.minimal.release -t blackcoin-more-minimal:local .

# Full image (debian:trixie-slim-based)
docker build --build-arg TARGETARCH=amd64 -f Dockerfile.release -t blackcoin-more-debian:local .
```

To build a multi-arch image (`linux/amd64` + `linux/arm64`) when both `bin/amd64/` and `bin/arm64/` are populated:

```bash
docker buildx build --platform linux/amd64,linux/arm64 -f Dockerfile.minimal.release -t <your-repo>/blackcoin-more-minimal:latest --push .
```

*(Legacy build scripts `build.sh`, `gh-build-26.sh`, and `gh-build-28.sh` have been moved to `archive/`.)*

---

## 🤖 GitHub Actions CI/CD Workflow

Official release images are built and published automatically from the `CoinBlack/blackcoin-more` repository via `.github/workflows/build_push_docker_images.yml`:
* **Cross-Compiled Release Binaries**: The `build` job compiles stripped `linux-64-bit` (`x86_64-pc-linux-gnu`) and `linux-arm-64-bit` (`aarch64-linux-gnu`) binaries using `depends/` on `ubuntu-22.04` runners and uploads them as build artifacts.
* **Automated Multi-Arch Packaging**: The `docker-publish` job checks out this repository (`BlackcoinDev/docker-blk`), downloads the `amd64` and `arm64` binary artifacts into `bin/amd64` and `bin/arm64`, and uses Docker Buildx with [Dockerfile.release](./Dockerfile.release) and [Dockerfile.minimal.release](./Dockerfile.minimal.release) to build and push unified multi-arch manifests directly to Docker Hub.
