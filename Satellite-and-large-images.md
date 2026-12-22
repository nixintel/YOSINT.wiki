The **Satellite / large image** tab on an image's page detects objects in aerial and satellite imagery: planes, ships, vehicles, storage tanks and more. It cuts big images into tiles so small objects stay visible, and with the right model it gives each object a rotated outline, its size in metres, and its position on the map.

![Satellite image of an airfield with rotated red boxes around 30 detected planes](https://github.com/nixintel/YOSINT/raw/main/docs/images/4.png)

## Models

The built-in **yolo26n-obb** model was trained on straight-down aerial and satellite imagery at 1024 px. It knows 15 overhead classes (the DOTA dataset): plane, ship, large and small vehicle, storage tank, harbour, bridge, sports fields and more. Its rotated boxes ("OBB") fit ships and planes closely and give their length and heading. It expects a ground resolution of roughly 0.1–4.5 m per pixel.

Ordinary detection models (such as the default COCO one) also work here. They suit oblique and low drone images, but find little in straight-down satellite imagery, and give upright boxes, so no heading. Picking a model sets the image and tile size to the size it was trained at.

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| **Confidence threshold** | 0.25 | Lower finds more, with more false positives. |
| **Image size (px)** | 1024 | What YOLO sees of each tile. Keep it equal to the tile size so tiles are seen at full resolution. |
| **Cut the image into tiles** | on | Without tiling the whole image is shrunk and small objects vanish. Leave on for anything bigger than about 1500 px. |
| **Also look at the whole image** | on | One extra shrunk-down pass that catches objects bigger than a tile (harbours, sports grounds, bridges). |
| **Rotation passes** | off | Analyses the image four times (0°, 90°, 180°, 270°) and merges the results. Finds objects the model was unsure about, such as painted, partly covered or decoy aircraft. About 4× slower, with a few more false alarms. |
| **Tile size (px)** | 1024 | Pixels of the original per tile. Smaller tiles make small objects bigger for the model, but take longer. |
| **Tile overlap** | 0.2 | So an object cut by one tile's edge is whole in the next. 0.2 suits objects up to a fifth of a tile. |
| **Duplicate overlap** | 0.5 | Two detections of the same class overlapping this much count as one. Lower merges more; raise it for tightly packed cars or ships. |
| **Bands for red, green, blue** | 1,2,3 | GeoTIFFs only. For 4-band imagery stored as blue, green, red, near-infrared, use `3,2,1`. One number gives a grey image. |
| **Ground resolution (m/pixel)** | 0 (unknown) | For images without georeferencing (screenshots, JPEGs): enter it, e.g. from a scale bar, to get sizes in metres. GeoTIFFs use their own. |

## GeoTIFFs and map positions

Georeferenced GeoTIFFs (any coordinate system, 8- or 16-bit, multi-band) are read in full. Each detection then gets a latitude and longitude, a footprint on the map, and its size in metres, all taken from the file's georeferencing. The results page shows the projection, the image centre and the ground resolution.

Plain JPEGs and PNGs work too, without map positions. Enter the ground resolution to get sizes in metres.

## Results

- An interactive viewer: scroll to zoom, drag to move, click an outline for details.
- **Found**: objects per class with the best confidence.
- **Detections table**: class, confidence, size in metres (or pixels), rotation, latitude/longitude, and tags. Highest confidence first.
- **Cut-outs**: each object as its own image, cut from the full-resolution original. **Download all cut-outs (ZIP)**.
- Downloads: **Annotated image**, **CSV**, **JSON (with settings)** and **GeoJSON**. The GeoJSON has each object's outline, ready for QGIS and other GIS tools.

If nothing is found, try a lower confidence or smaller tiles, and check the ground resolution suits the model.

## Batch: several images at once

To compare images, for example the same airfield on different dates:

1. On the project page, tick **pick** on the images (up to 5 by default; an admin can raise this).
2. Press **Satellite / large-image analysis of ticked images**.
3. Choose the settings once; they apply to every image.

The batch page shows the counts per class for each image side by side, with links to each run. **Download cut-outs** gets the cut-outs of the whole batch in one ZIP.

![Batch of three satellite images of the same airfield, with plane counts for each](https://github.com/nixintel/YOSINT/raw/main/docs/images/5.png)
