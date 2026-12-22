> [!NOTE]
> On the `dev` branch until it is merged into `main`.

Connect a live camera to a project and YOSINT watches it for you. It raises an alert, with a snapshot and a short clip, when the model sees a class you chose (a person at the gate, a ship in the harbour) or when something moves in an otherwise still picture.

## Turning cameras on

Live cameras are off by default, because the server opens connections to whatever URLs users enter. An admin turns them on in [Global settings](Admin-Global-settings) (**Allow cameras**), which also sets:

- **Max cameras:** how many can run at once (default 2). Each camera runs YOLO continuously, so a CPU-only machine manages one or two. With a GPU you can run many more.
- **Camera retention days:** alerts, snapshots and clips older than this are deleted (default 30; 0 = keep forever).

Then project editors see **+ Add camera** in the **Live cameras** section of the project page.

## Camera sources

| Source | Camera URL | Notes |
| --- | --- | --- |
| IP camera / NVR | `rtsp://192.168.1.20:554/stream1`, `http://cam.local/video.mjpg` | RTSP, RTSPS, HTTP and HTTPS streams. |
| YouTube / Twitch live stream | `https://www.youtube.com/@channel/live`, `https://www.twitch.tv/name` | Live streams only. |
| USB webcam, Linux | `/dev/video0` | Admins only. See [USB webcams](#usb-webcams). |
| USB webcam, Windows / macOS | `rtsp://mediamtx:8554/webcam` | Through the relay. See [USB webcams](#usb-webcams). |

Your camera's manual or the manufacturer's website gives its RTSP address. Many cameras have a main stream and a lower-resolution sub-stream; the sub-stream is usually plenty and uses less CPU.

### Logins

If the camera asks for a login, enter it under **Login**. Basic and Digest login both work. If you paste a URL with the login in it (`rtsp://user:pass@…`), YOSINT moves the login into the login fields and saves the URL without it. For cameras that use a token in the URL or a login header, use **Token or header login** (**Secret URL parameters** and **Extra HTTP headers**).

Passwords, tokens and headers are stored encrypted and never shown again; leave the field blank to keep the saved one. They're encrypted with a key from `.env`: if that key changes, saved logins can't be read and must be entered again (the form says so).

**Test connection** grabs one frame to check the URL and login. It takes up to 30 s, and the frame is used to draw the watch zone.

### YouTube and Twitch

- Only **live** streams work, not recorded videos. To analyse a recorded video, [add it from its link](Adding-files#adding-videos-from-links) instead.
- They run 10–30 s behind real time.
- When a channel goes offline, the camera shows **offline** and checks again every minute.
- These use [yt-dlp](https://github.com/yt-dlp/yt-dlp). When YouTube or Twitch change their sites, an admin can [update yt-dlp from the web UI](Updating#updating-yt-dlp-from-the-web-ui).
- If YouTube refuses requests ("confirm you're not a bot"), the camera waits 10 minutes between tries so as not to make it worse. It usually clears within an hour.

## What to alert on

### Objects

An alert when the model recognises one of the chosen classes. Each tracked object alerts once.

| Setting | Default | What it does |
| --- | --- | --- |
| **Model** | yolo26n (COCO) | |
| **Alert on these classes** | any | e.g. person, car, truck. |
| **Confidence threshold** | 0.4 | Higher means fewer false alarms but more missed objects. 0.4–0.6 suits most cameras. |

### Movement

An alert when something moves in an otherwise still picture. You get one alert per burst of movement: the next comes after the scene has been still again. A model is optional: it can label what moved, or be required to confirm it.

| Setting | Default | What it does |
| --- | --- | --- |
| **Smallest movement (% of the zone)** | 0.5 | Smaller movements are ignored. 0.5 % suits a person in a wide view. Distant birds or boats in a 1280×720 view are 0.01–0.05 %. |
| **Still for (s) before the next alert** | 10 | How long nothing must move before a new movement counts as a new alert. |
| **Only alert if the model also sees one of the chosen classes** | off | Off: any movement alerts, labelled with whatever the model sees. On: movement alone isn't enough, e.g. a person but not swaying trees. |

The camera's page shows **the largest movement seen in the last minute**. Watch it for a while to pick a threshold: set it above the background noise and below what you want to catch.

The background model ignores slow changes such as clouds and dusk. A change over more than half the zone at once (the camera cutting to another view, lights switching on) is never counted as movement.

**For small things (birds, distant boats):** set a low threshold, and draw the watch zone over a calm area such as the sky. Water, trees and video noise in the zone will otherwise trigger alerts.

### Watch zone

Optional. Use **Test connection** to get a picture, then drag on it to draw the area to watch. Only objects whose centre is inside the box raise an alert, and for movement alerts only movement inside it counts.

### Alert rules

| Setting | Default | What it does |
| --- | --- | --- |
| **Seen in at least … of the last … analysed frames** | 3 of 5 | Ignores one-frame flukes. 3 of 5 at 2 frames/s means it has to be there for about 1.5 s. |
| **Quiet time after an alert (s)** | 60 | After an alert, wait this long before the next one. The same tracked object never alerts twice. For a busy scene where you want every arrival (e.g. planes at an airport), lower it. |
| **Frames analysed per second** | 2 | Plenty to spot someone walking in, and leaves CPU for other cameras. Raise it for fast-moving things. |
| **Image size (px)** | 640 | Larger finds smaller or more distant objects, but costs about 4× the CPU at 1280. |
| **Clip: seconds before / after** | 5 / 5 | Saved with each alert, with the snapshot. 0 and 0 = snapshots only. |

A new camera starts switched off: turn it on from its page or the project page.

## The camera page

- A live preview, refreshed every second.
- The status: **connecting**, **live**, **offline** (a stream that isn't broadcasting), **error** (with the reason) or **stopped**. Cameras reconnect by themselves after a dropout.
- Frames per second received and analysed.
- The camera's recent alerts.

## Alerts

Each alert has a snapshot with boxes, the clip, the classes seen and the confidence. You can mark it as seen, add notes and tag it.

- **Alerts** in the menu, and on each project, lists alerts. Filter by camera or class, or show only new ones. **Mark all as seen** clears them.
- A badge in the menu counts alerts nobody has marked as seen.
- The browser can also play a sound and show a desktop notification. Desktop notifications need the site to be on `localhost` or HTTPS.

## USB webcams

### Linux

1. Run `./setup.sh --usb`. It lists the webcams on the server and passes the ones you choose into YOSINT.
2. An admin turns on **Allow USB cameras** in [Global settings](Admin-Global-settings).
3. Add a camera: the form lists the webcams it can see. Pick one (e.g. `/dev/video0`).

A webcam belongs to the server, so only admins can add one. Project editors can still change an existing webcam's alert settings. One camera per webcam can be on at a time.

### Windows and macOS

Docker Desktop can't pass webcams into containers, so YOSINT uses a small relay instead:

1. Install ffmpeg on your computer: `winget install Gyan.FFmpeg` (Windows) or `brew install ffmpeg` (macOS).
2. Run the relay while you need the webcam: `.\tools\webcam-relay.ps1` (Windows) or `tools/webcam-relay.sh` (macOS). It starts YOSINT's relay and streams your first webcam to it. Stop it with Ctrl+C.
   - `-List` shows the webcams it can see; `-Device "USB Camera"` picks one. (macOS: `--list`, then `--device 1` with the number it shows.)
   - `-Size 1280x720 -Fps 15` sets the resolution and frame rate (default: the webcam's own).
3. Add a camera with the URL `rtsp://mediamtx:8554/webcam`.

The relay only accepts connections from your own computer.
