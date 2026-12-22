**Global settings** (in the menu, admins only) sets limits and defaults for every user on the server.

## Analysis defaults

The first sections set the starting values of each analysis form:

- Detection defaults (images and video)
- Video timeline defaults
- Keyframe defaults (video)
- Panorama defaults (video)
- Satellite / large-image defaults

Users can still change every setting on each run; these are only the starting values. Each section has its own **Save** button. The settings themselves are explained on [Video analysis and timeline](Video-analysis-and-timeline), [Keyframes](Keyframes), [Panoramas](Panoramas) and [Satellite and large images](Satellite-and-large-images).

## Limits and access

| Setting | Default | What it does |
| --- | --- | --- |
| **Allow signup** | off | Lets anyone create an account from the login page. Leave off on a server others can reach, and add accounts yourself in **Admin**. |
| **Allow user model uploads** | off | Lets non-admins upload `.pt` models. **`.pt` files can run code on the server when loaded**: only turn this on if you trust your users. See [Models](Models#only-upload-models-you-trust). |
| **Max upload MB** | 1024 | Largest file, uploaded or [downloaded from a link](Adding-files#adding-videos-from-links). |
| **Max video seconds** | 300 | Longest video. Suggestions: 120 for weak VMs, 900–1800 for GPU servers. Up to 6 hours. |
| **Max satellite images** | 5 | How many images a [satellite batch](Satellite-and-large-images#batch-several-images-at-once) can hold (up to 50). |
| **Max image megapixels** | 400 | Big enough for large satellite scenes, and stops "decompression bombs" (tiny files that unpack into huge images). Up to 2000. |
| **Image extensions** / **Video extensions** | all supported | Comma-separated. You can narrow the lists, but not add formats YOSINT doesn't support. |
| **Allow adding videos from links** ¹ | off | Lets project editors [add videos from links](Adding-files#adding-videos-from-links). The server then downloads from the links they enter (public sites only, never your own network). |
| **Allow cameras** ¹ | off | Lets project editors connect [live cameras](Live-cameras). The server then opens connections to the URLs they enter. |
| **Allow USB cameras** ¹ | off | Lets admins connect webcams plugged into the server. Linux: run `./setup.sh --usb` first. On Windows/macOS use the relay instead. |
| **Max cameras** ¹ | 2 | Cameras that can run at once. Each one runs YOLO continuously: 1–2 for a CPU-only VM, more with a GPU. |
| **Camera retention days** ¹ | 30 | Camera alerts (with their snapshots and clips) older than this are deleted. 0 = keep forever. |

¹ On the `dev` branch until it is merged into `main`.

### Why some features are off by default

Downloading from links and connecting cameras both make the **server** open connections to addresses that users type in. On a server shared with people you don't fully trust, that could be used to reach machines on your network that they otherwise couldn't. YOSINT refuses obviously internal addresses for link downloads, but the safest default is off. Turn these on when you trust your users.

## yt-dlp

> [!NOTE]
> On the `dev` branch until it is merged into `main`.

**YouTube and Twitch support (yt-dlp)** shows the yt-dlp version in use and the latest release, and can update it without a rebuild. See [Updating](Updating#updating-yt-dlp-from-the-web-ui).

## Other admin pages

- **Admin** (Django admin): user accounts, passwords and admin rights, and direct access to the database records.
- **System status**: the workers, their device (CPU/GPU) and benchmark, and the job queue.
- **Models**: the built-in models are shared with everyone. Admins can upload models for everyone, and delete them.
