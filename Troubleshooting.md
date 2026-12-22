The logs usually say what's wrong:

```bash
docker compose ps                         # is everything running?
docker compose logs -f web worker         # the web app and the analysis worker
docker compose logs -f streams            # live cameras (dev branch)
```

## Installing

### The build fails with a timeout while downloading PyTorch

The GPU build downloads several GB from PyTorch's and NVIDIA's servers, and these sometimes time out (`ReadTimeoutError`, often from `pypi.nvidia.com`). Run the build again: finished downloads are cached, so it picks up where it stopped.

```bash
docker compose build
docker compose up -d
```

### The port is already in use

Run the setup script again and choose another port, or change `YOSINT_PORT` in `.env` and run `docker compose up -d`.

### I don't know the admin password

If it was generated, it's in `.env` as `YOSINT_ADMIN_PASSWORD`. That value is only used to create the account on first start, so if it has been changed since, set a new one:

```bash
docker compose exec web python manage.py changepassword admin
```

## Using YOSINT from another machine

- **"Bad Request (400)":** the address you're using isn't in `DJANGO_ALLOWED_HOSTS`.
- **"Forbidden (403) CSRF verification failed"** when submitting a form: the address isn't in `DJANGO_CSRF_TRUSTED_ORIGINS`.

Add it to both in `.env`, then run `docker compose up -d`. See [Installation](Installation#reaching-yosint-from-other-machines).

## Jobs

### Jobs stay "Queued"

Open **System status**. If **Workers online** is 0, the worker isn't running: check `docker compose logs worker`. Otherwise the job is waiting its turn: the worker runs one job at a time (analyses, exports and link downloads all share it).

### The GPU build runs on the CPU

**System status** says "GPU build but no GPU visible: running on CPU". The container can't see the GPU:

- **Linux:** install the NVIDIA driver and the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/), then restart Docker. Check with `docker run --rm --gpus all ubuntu nvidia-smi`.
- **Windows:** use Docker Desktop with the WSL2 backend and a current NVIDIA driver. `nvidia-smi` should work inside WSL.
- Check `YOSINT_DEVICE` in `.env` is `auto` or `cuda:0`, not `cpu`.

Then run `docker compose up -d` again.

### A job failed

Its page shows the error. Common causes:

- **Running out of memory**, especially with panoramas or big satellite images. For panoramas, lower **Shrink frames to**, **Use at most this many frames** or **Largest result**. For satellite images, use tiling with a smaller image size.
- **The file is unusual** (an odd codec or a broken file). Re-encode it to H.264 MP4 and upload that.

### Nothing (or too little) is detected

- Lower the **confidence threshold**.
- Raise the **image size** (960 or 1280) for small or distant objects.
- Check the model knows the class. The default model knows 80 everyday classes; aerial imagery needs the OBB model. See [Models](Models).
- For satellite images, check the ground resolution suits the model (roughly 0.1–4.5 m per pixel for the built-in one).

## Uploads and links

**An upload is rejected:** the message says why: the file type isn't allowed, the content doesn't match the extension, it's too big or too long, or it couldn't be decoded. Admins can change the limits in [Global settings](Admin-Global-settings).

**A link download fails** (`dev` branch):

| Message | What to do |
| --- | --- |
| "The site only lets logged-in accounts download that video" | Private, members-only or age-restricted videos (and all of Vimeo, currently) can't be downloaded. Download it yourself and upload it. |
| "The site is refusing requests from this server" | A rate limit or bot check, usually from YouTube. Wait an hour or so. |
| "…longer than the … min limit" | Give a **From** and **To** time to download part of it. |
| "That's a live stream" | Add it as a [live camera](Live-cameras) instead. |
| "…isn't allowed: it points at this server, its local network…" | Only public websites can be downloaded from. |
| Every link from a site fails | The site has probably changed. [Update yt-dlp](Updating#updating-yt-dlp-from-the-web-ui). |

## Live cameras

> [!NOTE]
> On the `dev` branch until it is merged into `main`.

**There's no "Add camera" button.** An admin needs to turn on **Allow cameras** in Global settings, and you need to be an editor of the project.

**The camera shows an error:**

- *"The camera rejected the username or password"*: check the login.
- *"Could not reach the host"*: check the URL and that the YOSINT server can reach the camera's network. An address that works on your laptop may not be reachable from the server.
- *YouTube: refusing requests*: a rate limit. The camera waits 10 minutes between tries and usually recovers within the hour.
- *"That's a recorded video, not a live stream"*: only live streams work as cameras. [Add the video from its link](Adding-files#adding-videos-from-links) instead.
- *Offline*: the YouTube/Twitch channel isn't live. The camera checks every minute.

**Not every object raises an alert.** After an alert, **Quiet time after an alert** (60 s by default) holds back the next one. Lower it for busy scenes, such as planes at an airport.

**Movement alerts don't fire** for small things like birds. Check **the largest movement seen in the last minute** on the camera page. Set **Smallest movement** below that figure (birds in a wide view can be 0.01–0.05 %), and draw the watch zone over a calm area such as the sky.

**Too many movement alerts:** keep water, trees and flags out of the watch zone, raise **Smallest movement**, or turn on **Only alert if the model also sees one of the chosen classes**.

**No desktop notifications:** browsers only allow them on `localhost` or HTTPS, and you have to allow them when asked.

**The USB webcam isn't listed** (Linux): run `./setup.sh --usb` again with the webcam plugged in, then `docker compose up -d`. On Windows/macOS use the relay: see [Live cameras](Live-cameras#usb-webcams).
