## Requirements

- Docker with Docker Compose v2 (Docker Desktop on Windows and macOS)
- About 10 GB of free disk space for the CPU build, or 20 GB for the GPU build
- For the GPU build only: an NVIDIA GPU, plus
  - Linux: the NVIDIA driver and the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/)
  - Windows: Docker Desktop with the WSL2 backend and a current NVIDIA driver

No GPU is needed: the CPU build works on any machine or VM. See [CPU vs GPU](CPU-vs-GPU) to decide.

## Install

```bash
git clone https://github.com/nixintel/YOSINT.git
cd YOSINT
```

Then run the setup script.

**Linux / macOS**

```bash
./setup.sh
```

**Windows (PowerShell)**

```powershell
powershell -ExecutionPolicy Bypass -File .\setup.ps1
```

The script asks for:

- **CPU or GPU.** Choose CPU unless the machine has an NVIDIA GPU.
- **The admin account:** username, email and password. Leave the password blank to have a random one generated.
- **The port** (default 8000). If something already uses 8000, pick another such as 8080. The script refuses ports that are in use and ports browsers block (such as 6000).

It writes everything to a `.env` file in the YOSINT folder, then builds and starts the containers. The first build downloads PyTorch, which takes a while: the GPU version is about 13 GB. This only happens once.

When it finishes, open <http://localhost:8000> (or the port you chose) and log in with the admin account. A generated password is in `.env` (`YOSINT_ADMIN_PASSWORD`). From another machine, use the server's IP address instead of `localhost`.

### Setup script options

| Linux / macOS | Windows | What it does |
| --- | --- | --- |
| `--cpu` / `--gpu` | `-Device cpu` / `-Device gpu` | Skip the CPU/GPU question. Run again later to switch: data and settings are kept. |
| `--no-start` | | Write `.env` but don't build or start anything. |
| `--usb` | | Linux only: pass the server's USB webcams into YOSINT. See [Live cameras](Live-cameras). (`dev` branch) |

## Reaching YOSINT from other machines

YOSINT only accepts requests for the host names in `.env`. To use it from another machine at, say, `http://192.168.1.50:8000`, add the address to both lines and restart:

```ini
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1,192.168.1.50
DJANGO_CSRF_TRUSTED_ORIGINS=http://localhost:8000,http://127.0.0.1:8000,http://192.168.1.50:8000
```

```bash
docker compose up -d
```

YOSINT serves plain HTTP. If you open it to a network you don't fully trust, put it behind a reverse proxy with HTTPS (Caddy, nginx, Traefik), and add the HTTPS address to the two lines above.

## What's running

`docker compose ps` lists the containers:

| Container | Job |
| --- | --- |
| `web` | The web interface and API (Django). |
| `worker` | Runs analysis jobs one at a time (Celery): detection, keyframes, panoramas, satellite, exports, downloads. |
| `db` | PostgreSQL (with pgvector, for look-alike search). |
| `redis` | The job queue and cache. |
| `streams` | Live cameras: one process per camera. (`dev` branch) |

Your data lives in two Docker volumes: `yosint_pgdata` (the database) and `yosint_data` (uploaded files, results, models). `docker compose down` keeps them. `docker compose down -v` **deletes them**.

Next: [Updating](Updating).
