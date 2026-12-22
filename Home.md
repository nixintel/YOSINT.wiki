**YOSINT** is a self-hosted web tool for OSINT image and video analysis, built around Ultralytics' [YOLO26](https://docs.ultralytics.com/models/yolo26). It runs in Docker on your own machine or server, so the footage you analyse never leaves it.

![Street video frame with numbered boxes around people and cars, each labelled with its confidence score](https://github.com/nixintel/YOSINT/raw/main/docs/images/1.png)

## What it does

| Task | Page |
| --- | --- |
| Find, label and track people, vehicles and other objects in photos and video | [Video analysis and timeline](Video-analysis-and-timeline) |
| An interactive timeline of when each object was in view, and for how long | [Video analysis and timeline](Video-analysis-and-timeline) |
| Pull still frames (keyframes) and cut-outs from long footage, and group look-alike objects | [Keyframes](Keyframes) |
| Stitch frames from a panning camera or drone into one panorama | [Panoramas](Panoramas) |
| Detect planes, ships, vehicles and more in aerial and satellite images, with sizes and headings | [Satellite and large images](Satellite-and-large-images) |
| Tag and annotate anything, search across projects, export with hashes for chain of custody | [Tags, search and export](Tags-search-and-export) |
| Add videos from links (X, TikTok, Telegram, YouTube…) ¹ | [Adding files](Adding-files) |
| Watch live cameras and get an alert when an object appears or something moves ¹ | [Live cameras](Live-cameras) |

¹ On the `dev` branch until it is merged into `main`.

## Getting started

1. [Install](Installation) YOSINT (one setup script; choose [CPU or GPU](CPU-vs-GPU)).
2. Log in with the admin account the script created and create a project. See [Projects and sharing](Projects-and-sharing).
3. [Add files](Adding-files) to the project, open one and pick an analysis.

Admins set limits and defaults for everyone in [Global settings](Admin-Global-settings). If something doesn't work, see [Troubleshooting](Troubleshooting) and the [FAQ](FAQ).

## Branches

`main` is the stable branch. `dev` has newer features that are still being tested: live cameras (IP cameras, YouTube/Twitch live streams, USB webcams), adding videos from links, and updating yt-dlp from the web UI. Pages about these say so at the top. To try them:

```bash
git checkout dev
docker compose up -d --build
```

## API

Everything in the web UI is also available over a REST API. Its interactive docs are at `/api/docs` on your server (for example <http://localhost:8000/api/docs>), or **API** in the menu. The API uses your web login: sign in through the browser first.

## Licence

Ultralytics is AGPL-3.0. If you distribute YOSINT or run it as a network service, its source must be AGPL-compatible.
