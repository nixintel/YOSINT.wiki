A panorama joins frames from a panning or sweeping camera into one wide picture. It works best when the camera turns on the spot (a person panning a phone, a rotating CCTV camera), or slides over flat ground (a drone looking down), and the scene itself is still.

![Panoramic composite photo of a march in a city](https://github.com/nixintel/YOSINT/raw/main/docs/images/7.png)

## From a video

Open a video and choose the **Panorama** tab.

### Which frames

| Setting | Default | What it does |
| --- | --- | --- |
| **From / To (s)** | 0 / 0 (end) | Pick a stretch where the camera turns or slides steadily. Play the video and press **from player** to fill in the current time. |
| **One frame every (s)** | 1.0 | Neighbouring frames should overlap by about a third to a half. Fast pans need a shorter interval. |
| **Use at most this many frames** | 30 | If more are sampled, an even spread is kept. More frames = slower. |
| **Drop blurry frames** | 0.5 | Drops frames less than this fraction as sharp as a typical frame in the clip. 0 = keep all. |
| **Shrink frames to (px)** | 1600 | The long edge. 0 = full size. Smaller is faster and uses less memory. |

### What to ignore when lining frames up

- **Watermarks, timestamps and logos** (on). Text and graphics that stay in the same place while the camera moves make the stitcher think the camera didn't move.
- **Moving objects found by YOLO** (on). People and vehicles move on their own, so matching on them misaligns the frames. They can still appear in the picture. Choose the model, classes, confidence and padding.

### Stitching

**Camera movement** is the most important choice:

- **Panorama**: the camera turns on the spot.
- **Scans**: the camera slides over a flat scene, as a drone does looking down.

A camera that walks forwards fits neither: expect ghosting.

**Crop the ragged black border** (on) trims the edges. **Largest result** (40 megapixels) shrinks the result to fit, because large panoramas need a lot of memory while blending.

**Advanced (OpenCV stitcher settings)** exposes the feature finder (SIFT or ORB), match strictness, projection, horizon straightening, seams, brightness matching and blending. The defaults suit most footage. If frames are left out as "didn't match", lower **Confidence to include a frame** to 0.5–0.8.

## From keyframes

On a [keyframes](Keyframes) run, tick the keyframes you want and press **Stitch selected into a panorama**. Use this to stitch particular moments rather than an even spread.

## Results

- The panorama: click it to open at full size. Wide ones scroll sideways.
- **Download** it, or **Add to project as image** to analyse it like any other photo (for example with [satellite analysis](Satellite-and-large-images) for a drone survey).
- **Frames**: every frame that was read and what happened to it. Red areas were ignored when lining frames up.
- **Run again with changes** to adjust the settings.

If it **could not stitch**, the page suggests what to try. Common fixes: a shorter interval (more overlap), a shorter stretch where the camera moves steadily, the other camera-movement mode, or a lower "confidence to include a frame".
