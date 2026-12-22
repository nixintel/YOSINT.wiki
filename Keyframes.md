Keyframes are still frames saved when something interesting happens in a video: an object comes into view, or something moves in an area you're watching. Each keyframe can come with a copy with boxes drawn, cut-outs of every object, and groups of look-alike objects (for example "these 9 cut-outs show the same white van").

There are two ways to get them:

| | **Video analysis** with "Also save keyframes" | **Fast keyframes** |
| --- | --- | --- |
| Use for | Most videos | Long, mostly quiet footage (CCTV, dashcams) |
| What runs | Full detection on every analysed frame, plus timeline and annotated video | YOLO only on the watch zone, and only when something moves there |
| You get | Keyframes, cut-outs, groups, timeline, annotated video, detections | Keyframes, cut-outs, groups |
| Keyframe rule | Per tracked object: a new person walking in gets their own keyframe | Per class, with a cooldown |

The combined option is described on [Video analysis and timeline](Video-analysis-and-timeline#also-save-keyframes). This page covers the options both share, and Fast keyframes.

## The watch zone

![CCTV footage of a shop with a yellow watch zone drawn around the entrance area](https://github.com/nixintel/YOSINT/raw/main/docs/images/3.png)

The watch zone limits keyframes to one part of the picture, such as a doorway or a gate. Scrub the video to a frame that shows the scene, then drag on the picture to draw the box. Drag inside the box to move it, or drag its corners to resize. **Whole frame** resets it. The four numbers are fractions of the frame: 0 is the left or top edge, 1 the right or bottom.

## Fast keyframes

The **Fast keyframes** tab on a video's page.

| Setting | Default | What it does |
| --- | --- | --- |
| Model, confidence, image size, classes | yolo26n, 0.5, 640 px, all | As for [detection](Video-analysis-and-timeline#settings). |
| **Check every Nth frame** | 2 | Higher is faster; fast-moving objects may be missed. |
| **Cooldown per class (s)** | 3 | After saving a keyframe with a car in it, wait this long before saving another one for "car". |
| **Only when something moves in the zone** | on | Frames with no movement skip detection. This makes long, quiet footage much faster. |
| **Smallest movement that counts (px²)** | 500 | Raise it to ignore leaves, rain and noise; lower it for small or distant objects. |
| **Skip near-identical frames** | 6 | 0 = off. Higher skips more frames that look almost the same as the last keyframe. |
| **Stop after this many keyframes** | 500 | |

The estimated time is an upper limit: it's much less when quiet frames are skipped.

If no keyframes are saved, try a lower confidence, a larger watch zone, a lower "smallest movement", or turning off **Only when something moves**.

## Output options

| Option | What it does |
| --- | --- |
| **Also save a copy with boxes drawn** | Each keyframe is saved clean and annotated. Switch between **With boxes** and **Clean** on the results page. |
| **Save a cut-out of every object** | Each detected object as its own image. **Padding** adds a margin around it (0.1 = 10%). |
| **Group objects that look alike** | Puts cut-outs of the same class that look alike into groups. **Similarity threshold** (default 0.55): higher means stricter, smaller groups. Turning this on also saves cut-outs. |

In a combined detection run, **Objects at least this confident** (default 0.5) decides what makes a keyframe. It's usually higher than the detection threshold, so weak detections still reach the timeline without filling the keyframes with false alarms. **Cooldown** (default 3 s) is how long an object must be out of view before it triggers another keyframe.

## Results

- **Keyframes** with their time, the classes in them and the number of objects. Filter by class.
- **Keyframes (ZIP)** downloads all of them, with cut-outs.
- **Look-alike groups.** Name a group, add notes and tags. Groups are a lead, not proof: check them by eye. The same person can end up in two groups (different pose or distance); lower the threshold to merge more.
- **Find similar.** Click any cut-out to see the closest matches across the whole project, from any run, most similar first. The number is the distance between them: 0 = identical, lower = more alike. **Include other classes** widens the search.
- **Stitch selected into a panorama.** Tick keyframes and stitch them. See [Panoramas](Panoramas#from-keyframes).

![Look-alike groups of cut-outs from shop CCTV, each group showing the same person in several frames](https://github.com/nixintel/YOSINT/raw/main/docs/images/6.png)
