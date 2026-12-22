Open a video or photo in a project. The **Video analysis** tab (called **Object detection** for photos) finds and labels objects. For videos it also tracks them from frame to frame and builds a timeline of who or what was seen when.

![Timeline of a 35-second video with bars showing when each person, car and bus was visible](https://github.com/nixintel/YOSINT/raw/main/docs/images/2.png)

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| **Model** | yolo26n (80 everyday COCO classes) | Which [model](Models) to use. |
| **Confidence threshold** | 0.25 | 0–1. Lower finds more objects, with more false positives. |
| **Image size (px)** | 640 | Larger finds small and distant objects better but runs slower: 1280 takes about 4× as long. |
| **Analyse every Nth frame** | 1 | 1 = every frame. 2–5 is much faster and usually still enough for tracking. |
| **Track objects across frames** | on | Gives each object an ID so distinct objects can be counted. The timeline needs it. |
| **Only these classes** | all | Ctrl/Cmd-click to pick several (e.g. person, car). Empty = everything the model knows. |

The estimated time under the form comes from the worker's benchmark. Admins set the starting values for everyone in [Global settings](Admin-Global-settings).

### Also save keyframes

For videos, tick **Also save keyframes** to get still frames and cut-outs in the same pass. It costs almost nothing extra, because the video is only read and analysed once. A keyframe is saved whenever an object comes into view, or comes back after the cooldown. With tracking on this happens per object, so a second person walking in gets their own keyframe. The options (watch zone, minimum confidence, cooldown, cut-outs, look-alike groups) are explained on [Keyframes](Keyframes).

## Results

When the run finishes:

- **Annotated video** (or image) with numbered boxes and confidence scores. **Download annotated video** saves it.
- **Found**: each class with its number of detections, an estimate of distinct objects (with tracking), the best confidence, and when it was first and last seen.
- **Detections**: every detection with time, frame, track ID, class, confidence and box. Filter by class. Click a time to jump the video to it.
- **Downloads**: **Detections CSV**, and **JSON (with settings)**, which includes the exact settings used.
- **Run details**: model, settings, device, frames analysed, speed and time taken. **Exact settings (JSON)** has everything needed to repeat the run.

To try again with different settings, use **Run again with changes** on the file's page: the form opens filled in with this run's settings.

## The timeline

With tracking on, a video run gets an interactive timeline:

- one bar per object, showing when it was visible;
- a chart of how many of each class were visible at once;
- keyframes pinned on it, from this run or from the latest [keyframes run](Keyframes) on the same video;
- an **Objects** table with each object's class, when it was seen, how long it was visible, its best confidence, and the tracker IDs it was made from.

Click a bar or an object to jump the video there. **Timeline CSV** and **JSON** download it.

### Timeline settings

Trackers lose objects that are briefly hidden and give them a new ID when they reappear. These settings clean that up. **Rebuild timeline** applies them instantly: detection doesn't run again.

| Setting | Default | What it does |
| --- | --- | --- |
| **Join gaps shorter than (s)** | 1.0 | An object hidden for less than this (behind something, or a missed detection) counts as still visible. |
| **Hide objects seen for less than (s)** | 0.5 | Removes flicker and one-off false detections. |
| **Join tracks the tracker split** | on | A new track of the same class that starts near where an old one ended counts as the same object. |
| …if it reappears within (s) | 1.5 | |
| …and within this distance | 0.10 | A fraction of the frame's diagonal: 0.10 = within 10%. |

Distinct object counts are estimates. In crowds, or when people cross paths, two people can be merged or one person split. Check anything important by eye.

## Tips

- **Small or distant objects:** raise the image size to 960 or 1280, ideally with a GPU.
- **Too many false detections:** raise the confidence, or limit the classes.
- **Long footage on a CPU:** analyse every 3rd–5th frame, or use [Fast keyframes](Keyframes#fast-keyframes) for CCTV-style footage.
