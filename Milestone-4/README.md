# FranchiseOps AI — Docker package

This package contains the application files extracted from the uploaded `FranchiseOps_AI_Final_Code (2).ipynb` notebook, including its bundled frontend vendor assets. The Colab launcher, notebook display cells, Google Drive mount, and Colab proxy link were replaced with a Docker entrypoint and persistent Docker volumes. The FastAPI app and its background worker remain part of the application startup flow.

## 1. Requirements

- Docker Desktop with the WSL 2 backend enabled.
- NVIDIA GPU support configured for Docker Desktop / WSL 2.
- A current NVIDIA Windows driver that supports CUDA 12.4 containers.
- At least 12 GB system RAM is recommended for image building and model loading; model downloads require additional disk space.

## 2. Configure

In PowerShell, open this project folder and create the environment file:

```powershell
Copy-Item .env.example .env
notepad .env
```

Keep `APP_KIND=Franchise` (set by Compose). Change `ADMIN_PASSWORD` before exposing the service beyond your own machine. `HF_TOKEN` is optional. Leave `LLM_MODEL` blank to retain the notebook's VRAM-based model selection. For a 6 GB GPU, the notebook chooses the 1.5B Qwen model first and falls back to 0.5B if loading fails.

**Reusing your existing Docker database:** before starting this package from a new folder, identify the old container's `/data` volume:

```powershell
docker inspect franchiseops-ai-notebook --format '{{range .Mounts}}{{if eq .Destination "/data"}}{{.Name}}{{end}}{{end}}'
```

Put the exact returned volume name in `.env` as `DATA_VOLUME_NAME=...`. If you leave it blank, this package creates its own new volume; it does not delete the old database. If the old container has a different name, find it with `docker ps -a` and substitute that name in the inspect command.

**Admin synchronization:** the uploaded notebook's final cell explicitly synchronizes the `admin` username to `ADMIN_EMAIL_ID`, resets its password to `ADMIN_PASSWORD`, restores its `Admin` role, clears failed-login lock fields, and sets its status to active. The Docker entrypoint preserves that behavior by default (`SYNC_ADMIN_ACCOUNT=1`) on every container start. Set `SYNC_ADMIN_ACCOUNT=0` in `.env` to disable this reset after the account is corrected.

## 3. Build and run

```powershell
docker compose up --build -d
docker compose ps
docker compose logs -f app
```

Open **http://localhost:8000**. The first start creates the SQLite database and downloads the language, embedding, reranker, and LLM model files in the background. The web UI can become available before all models finish loading; check **Admin → GPU & models** for their status.

Demo login defaults from the notebook are `admin@infosys.com` / `Admin@123`. The non-admin demo accounts use `Demo@1234` when `DEMO_MODE=1`. Change the admin password in `.env` before using real data.

## 4. Verify GPU access

```powershell
docker compose exec app python -c "import torch; print('CUDA:', torch.cuda.is_available()); print(torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'No GPU visible')"
docker compose exec app nvidia-smi
```

If CUDA reports `False`, check that Docker Desktop is using the WSL 2 backend, update the NVIDIA Windows driver, and verify `nvidia-smi` in the WSL distribution before rebuilding.

## 5. Persistence and backups

- SQLite database and generated runtime secrets: Docker volume `franchiseops_data`, mounted at `/data`.
- Hugging Face model cache: Docker volume `franchiseops_hf_cache`, mounted at `/models/huggingface`.
- Restarting or rebuilding the container does not remove either named volume.

Stop the app without deleting stored data:

```powershell
docker compose down
```

Start it again:

```powershell
docker compose up -d
```

**Do not run `docker compose down -v` unless you intentionally want to delete the database and downloaded model cache.** For a manual database backup, use SQLite's online backup API from inside the container or back up the named volume while the app is stopped.

## 6. Useful commands

```powershell
docker compose logs -f app       # follow application logs
docker compose restart app       # restart the app (admin sync runs if enabled)
docker compose exec app bash     # open a shell in the container
docker compose down              # stop and remove the container/network; keep volumes
```

## 7. Notes on the notebook-to-Docker conversion

- `%%writefile` cells became files under `app/`.
- The compressed ECharts, Leaflet, TopoJSON, world-map, and Inter font assets from the notebook were unpacked into `app/static/vendor/`; runtime CDN access is not needed for those libraries.
- The Colab-only Drive mount and Drive database backup are disabled. Docker named volumes provide persistence instead.
- The application still starts `server.py`; its startup event initializes the database, seeds data, starts GPU loading, and launches `worker.py` as a subprocess.
- The container uses one Uvicorn worker because the model state and runtime are process-local.

## Project layout

```text
FranchiseOps_AI_Docker/
├── app/
│   ├── server.py
│   ├── worker.py
│   ├── config.py
│   ├── gpu.py
│   ├── authx.py
│   ├── ... other Python modules ...
│   └── static/
│       ├── index.html
│       ├── style.css
│       ├── app.js
│       └── vendor/
├── Dockerfile
├── docker-compose.yml
├── docker-entrypoint.sh
├── requirements.txt
└── .env.example
```
