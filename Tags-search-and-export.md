## Tags and notes

You can tag and write notes on almost everything: files, analysis runs, keyframes, look-alike groups, detected objects and camera alerts. Use tags for whatever helps the investigation, such as `suspect-vehicle`, `location-a`, `verified` or `for-report`.

- **Add a tag:** type it in the tag box under the item and press Enter. Tags you've used before in the project are suggested.
- **Tag many at once:** tick **pick** on several items, then use the tag bar.
- **Filter by tag:** the tags above a project's files filter them.
- **Manage tags:** the **Tags** section of a project counts what each tag is on (files, runs, keyframes, groups, objects, alerts). Clicking a tag searches for everything with it. **Rename** a tag there; renaming it to an existing name merges the two.

Notes are free text, saved with the item. Like tags, they are searchable and included in exports.

## Search

**Search** in the menu searches every project you're a member of.

| Filter | Finds |
| --- | --- |
| **Words** | File names, tags, class names, notes, project names, model names and run types, e.g. `plane krasnodar`. Every word must match. |
| **Project** | One project only. |
| **Tag** | Items with this tag. |
| **Detected class** | Files and runs where this class was found, e.g. `truck`. |
| **Confidence at least** | Together with a class: only detections at least this confident. |
| **Media** | Images or videos only. |
| **From / To** | A date range. |

Results are grouped into files, analysis runs, detected objects, keyframes and look-alike groups, with links to each. Camera alerts have their own **Alerts** page (see [Live cameras](Live-cameras#alerts)).

## Exports

The **Export** section of a project builds a ZIP of the whole project, or only the files and runs with one tag. It runs in the background. When it's done, download it from the list.

| Option | Includes |
| --- | --- |
| **Original files** | The uploaded files, under their original names. Re-hashed during export and checked against the SHA-256 taken at upload. |
| **Finished analysis runs** | The exact settings, the model and its hash, detections (CSV), timelines, tags and notes. |
| **Result images and videos** | Annotated media, keyframes, cut-outs, panoramas, GeoJSON. |
| **YOLO training labels** | For image, satellite (OBB format) and keyframe runs, e.g. to train your own model on corrected detections. |
| **Only items tagged** | Files with the tag, and runs with the tag or on a tagged file. |

### What's in the ZIP

- `manifest.json`: who exported what and when; each file's hash at upload and at export; each run's model (with hash), exact settings, device and times; tags and notes; and the SHA-256 of every other file in the ZIP.
- `files/`: the original files, with `files/files.csv`.
- `runs/<date>_<type>_<file>_<id>/`: one folder per run with `run.json`, detections, timelines, keyframes, cut-outs, panoramas, GeoJSON and YOLO `labels/`.
- `README.txt`: explains the layout for whoever receives the ZIP.

### Chain of custody

The export page says whether every file still matches the hash taken when it was uploaded. A file that has changed or gone missing is flagged, both there and in `manifest.json`. For [videos added from links](Adding-files#adding-videos-from-links), the manifest and `files.csv` also record where each one came from (on the `dev` branch).

The hash covers the file as YOSINT received it, not where it came from. Keep your own record of how you obtained uploaded material.

## Downloads from individual runs

Every run also has its own downloads: detections as CSV or JSON (with settings), timelines as CSV or JSON, keyframes and cut-outs as ZIPs, satellite results as GeoJSON. See the page for each analysis.
