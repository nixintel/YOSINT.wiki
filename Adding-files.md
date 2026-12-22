## Uploading

On the project page, drag files onto the upload box or click it to choose them. You can upload several images and videos at once.

| | Supported |
| --- | --- |
| Images | jpg, jpeg, png, bmp, webp, tif, tiff (including GeoTIFF) |
| Videos | mp4, mov, m4v, avi, mkv, webm |
| Default limits | 1024 MB per file, videos up to 300 s (5 min), images up to 400 megapixels |

An admin can narrow the file types and change the limits in [Global settings](Admin-Global-settings). The upload box shows the current limits.

### What YOSINT checks

Every file has to pass three checks, so a renamed or broken file is turned away with a reason:

1. Its extension is on the allowed list.
2. Its contents match the extension (a renamed `.exe` is refused).
3. It actually opens: images are fully decoded, videos are read with ffprobe, and both are checked against the limits.

### What YOSINT records

When a file is accepted, YOSINT takes its **SHA-256 hash**. This is checked again whenever the file is [exported](Tags-search-and-export#exports), so you can show it hasn't changed. The file's page also shows:

- size, dimensions, and for videos duration, frame rate and frame count;
- for photos, the EXIF data, including the GPS position if there is one;
- for GeoTIFFs, the coordinate system and georeferencing (used for map positions in [satellite analysis](Satellite-and-large-images));
- who uploaded it and when.

**Raw metadata** on the file's page has everything, as read from the file.

Browsers can't show TIFFs, so YOSINT makes a reduced JPEG preview (2048 px). Analysis always uses the full-resolution original.

## Adding videos from links

> [!NOTE]
> On the `dev` branch until it is merged into `main`. An admin has to turn it on first: **Allow adding videos from links** in [Global settings](Admin-Global-settings).

Under the upload box, **Or add videos from links** downloads videos for you. It works with X, TikTok, Telegram, Instagram, YouTube, Reddit, direct `.mp4` links and the [other sites yt-dlp supports](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md).

1. Paste up to 10 links, one per line. Use the link of a single video or post.
2. To download only part of each video, fill in **From** and **To**, in seconds (`90`) or minutes:seconds (`1:30`). Use this for videos longer than the server's limit.
3. Click **Download**.

Each link downloads in the background; the list under the form shows progress. A finished video goes through the same checks and limits as an upload and appears with the other files. Click a download in the list to see its details, or **Cancel** it while it runs.

### Where it came from

The video's page shows what YOSINT knows about its source:

- the link, and the page it ended up on;
- the site, the title, and who posted it (with a link to their profile when the site gives one);
- when it was posted, **as the site reports it**: this can be missing or wrong, and for a direct file link it's only the web server's file date;
- the description;
- when it was downloaded, by whom, and the yt-dlp version used;
- for a partial download, which part.

The SHA-256 is taken of the downloaded file. All of this goes into [project exports](Tags-search-and-export#exports) too (`manifest.json` and `files/files.csv`).

### What can't be downloaded

- **Videos that need a login:** private, members-only and age-restricted videos. Vimeo currently wants a login for every download. Download these yourself and upload the file.
- **Live streams:** they never finish. Add them as a [live camera](Live-cameras) instead, or download them once they've ended.
- **Playlists, channels, and posts with several videos.** Use the link of one video.
- **Addresses on the server's own network** (`localhost`, `192.168.…`, `10.…` and so on). Only public websites are allowed, so users can't make the server fetch from your internal network.

If a site starts failing for every video, it has probably changed: an admin can [update yt-dlp](Updating#updating-yt-dlp-from-the-web-ui). If YouTube says it's refusing requests or wants you to confirm you're not a bot, wait an hour or so; it clears by itself.

Downloads share the worker with analysis runs, which take turns, so a long download waits behind a running analysis and vice versa.

## Notes and tags

Every file has a **Notes** box on its page and tags under its thumbnail. To tag several files at once, tick **pick** on them and use the tag bar. See [Tags, search and export](Tags-search-and-export).

## Next

Open a file and choose what to do with it:

- **Video analysis** or **Object detection**: [Video analysis and timeline](Video-analysis-and-timeline)
- **Fast keyframes**: [Keyframes](Keyframes)
- **Panorama**: [Panoramas](Panoramas)
- **Satellite / large image**: [Satellite and large images](Satellite-and-large-images)
