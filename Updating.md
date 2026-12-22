## Start, stop and update

Run these in the YOSINT folder:

```bash
docker compose up -d                       # start
docker compose down                        # stop (your data is kept)
git pull && docker compose up -d --build   # update to the latest version
```

Database changes are applied automatically when the web container starts. After an update, check everything came back up with `docker compose ps`, and look at the logs if not:

```bash
docker compose logs -f web worker
```

## Updating yt-dlp from the web UI

> [!NOTE]
> On the `dev` branch until it is merged into `main`.

YouTube and other sites change often, and [yt-dlp](https://github.com/yt-dlp/yt-dlp) (which YOSINT uses for YouTube/Twitch cameras and for [adding videos from links](Adding-files#adding-videos-from-links)) publishes fixes within days. You don't have to rebuild to get them:

- While live cameras are turned on, YOSINT checks GitHub for a new yt-dlp release every 6 hours. (With cameras off, press **Check now** yourself now and then.)
- When a newer one is out, admins see a banner at the top of every page.
- **Global settings → YouTube and Twitch support (yt-dlp)** shows the version in use and the latest one, with **Check now** and **Update to …** (the new version) buttons.

An update downloads yt-dlp's official release from GitHub, checks it against the release's published SHA-256 hashes, and test-runs it before switching to it. Every container uses the new version straight away, and it survives restarts. YouTube/Twitch cameras restart by themselves to pick it up.

## Backups

Everything is in two Docker volumes: `yosint_pgdata` (database) and `yosint_data` (files, results, models). A simple backup while YOSINT is stopped:

```bash
docker compose down
docker run --rm -v yosint_pgdata:/v -v "$PWD":/b alpine tar czf /b/pgdata.tgz -C /v .
docker run --rm -v yosint_data:/v -v "$PWD":/b alpine tar czf /b/data.tgz -C /v .
docker compose up -d
```

Keep `.env` too: it holds the keys that encrypt saved camera passwords. Without the same `DJANGO_SECRET_KEY` / `YOSINT_FIELD_KEY`, restored camera logins can't be read and must be entered again.

For a copy of one project, with hashes and every run's settings, use a [project export](Tags-search-and-export#exports) instead.
