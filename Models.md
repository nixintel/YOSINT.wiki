YOSINT runs [Ultralytics YOLO](https://docs.ultralytics.com/) models. The **Models** page lists the ones you can use.

## Built-in models

These are registered automatically when the worker starts:

| Model | Used for |
| --- | --- |
| **YOLO26n · COCO** (`yolo26n.pt`) | The default for photos, video, keyframes, panorama masking and live cameras. 80 everyday classes: person, car, truck, bus, bicycle, boat, aeroplane, dog and so on. |
| **YOLO26n-OBB · DOTA** (`yolo26n-obb.pt`) | The default for [satellite and large images](Satellite-and-large-images). 15 overhead classes, with rotated boxes. |
| **YOLO26n-cls · ImageNet** (`yolo26n-cls.pt`) | Not for detection: YOSINT uses it to compare cut-outs for look-alike groups and "find similar". |

The "n" (nano) models are small and fast, and fine on a CPU. Larger models (s, m, l, x) find more, especially small or partly hidden objects, but need a GPU to be quick. See [CPU vs GPU](CPU-vs-GPU).

## Adding your own

On the **Models** page, choose a `.pt` file and press **Upload**. The worker then loads it to read its task (detect, segment, OBB…) and class names. It's ready when its status says so. These work:

- detection, segmentation and OBB models trained with Ultralytics YOLO (v5u, v8, 11, 26);
- the larger official YOLO26 models from [Ultralytics](https://docs.ultralytics.com/models/yolo26);
- your own models trained on your own classes, such as a particular vehicle type or a weapon class.

YOSINT records each model file's SHA-256 hash, and every analysis run keeps the hash of the model it used, so you can show exactly which model produced a result.

**Available to** shows who can use a model: everyone, or only the person who uploaded it.

### Only upload models you trust

`.pt` files are Python pickles: **loading a malicious one can run code on the server**. That's why, by default, only admins can upload models. An admin can let everyone upload by turning on **Allow user model uploads** in [Global settings](Admin-Global-settings). Only do that if you trust all your users.

## Choosing a model and settings

- Pick the model in each analysis form. Its classes fill the **Only these classes** list.
- In satellite analysis, picking a model also sets the image and tile size to the size it was trained at: 1024 for the OBB model, 640 for COCO.
- A model only knows the classes it was trained on. If it has no class for what you're looking for, no setting will make it find it. You need a different model.
