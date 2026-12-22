YOSINT works without a GPU. The setup script asks which build you want; you can [switch later](#switching) without losing anything.

| | CPU (default) | GPU |
| --- | --- | --- |
| Works on | Any machine or VM | NVIDIA GPUs only |
| Worker image | ~3 GB (CPU-only PyTorch) | ~13 GB (CUDA PyTorch includes the CUDA libraries) |
| Speed (yolo26n, 640 px) | ~36 inferences/s on 32 cores; expect 5–15 on a 4-vCPU VM | ~108 inferences/s on an RTX 4080 SUPER |

"Inferences per second" is roughly frames of video analysed per second at the default settings.

## What the difference means in practice

- **Short clips and photos** are fine on a CPU.
- **Long videos** take a while on a CPU. Analysing every 2nd–5th frame ("Analyse every Nth frame") speeds things up a lot and is usually enough for tracking. For long, mostly static footage such as CCTV, use [Fast keyframes](Keyframes#fast-keyframes), which skips frames where nothing moves.
- **Bigger models and image sizes** (e.g. `yolo26m`, or 1280 px to find small objects) need a GPU to be practical. 1280 px takes about 4× as long as 640 px.
- **Live cameras** run YOLO continuously. A CPU-only machine manages one or two at the default 2 frames per second.

YOSINT benchmarks the worker when it starts and uses that to show an estimated time before you run an analysis.

## Which device is used

`YOSINT_DEVICE` in `.env` controls it:

- `auto` (default): CUDA if the worker can see a GPU, otherwise CPU.
- `cpu`: always CPU.
- `cuda:0`: a specific GPU.

## Switching

Run the setup script again with the other choice. Your data and settings are kept.

```bash
./setup.sh --gpu        # or --cpu
```

```powershell
powershell -ExecutionPolicy Bypass -File .\setup.ps1 -Device gpu
```

This changes `COMPOSE_FILE` in `.env` (the GPU build adds `docker-compose.gpu.yml`) and rebuilds the worker.

## Checking the GPU is used

The **System status** page shows each worker's device and benchmark. On Linux you can also run `nvidia-smi` on the host while a job runs. If a GPU build falls back to CPU, see [Troubleshooting](Troubleshooting#the-gpu-build-runs-on-the-cpu).
