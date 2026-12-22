### Does my footage leave my machine?

No. YOSINT runs entirely on your own machine or server, and analysis happens there. The exceptions are things you ask for: [adding videos from links](Adding-files#adding-videos-from-links) and YouTube/Twitch [live cameras](Live-cameras) contact those sites, and checking for yt-dlp updates contacts GitHub. Model weights are downloaded once, when the image is built.

### Do I need a GPU?

No. The CPU build works on any machine or VM. A GPU makes long videos, larger models and several live cameras practical. See [CPU vs GPU](CPU-vs-GPU).

### How accurate is it?

That depends on the footage and the model. YOLO is good at clear, reasonably sized everyday objects, and worse with small, distant, blurred or partly hidden ones, and with angles unlike its training data. Treat detections, counts, look-alike groups and timelines as leads to check, not as findings. Every run records the exact model (with its hash) and settings, so others can reproduce it.

### Can it recognise faces or particular people?

No. YOSINT detects classes of object ("person", "car"), not individuals. Look-alike groups and "find similar" compare overall appearance (clothing, colour, shape) to help you find the same object again in footage. They don't identify anyone.

### Can I use my own model?

Yes: upload any Ultralytics YOLO `.pt` model (detection, segmentation or OBB) on the **Models** page. See [Models](Models).

### Can several people use one server?

Yes. Each person has an account, and projects are shared with chosen people as editors or viewers. See [Projects and sharing](Projects-and-sharing).

### How do I hand results to someone else?

Use a [project export](Tags-search-and-export#exports): a ZIP with the original files, every run's results and settings, and a manifest of hashes. The recipient can check nothing changed without installing YOSINT.

### Is there an API?

Yes, at `/api/docs` on your server. It uses your web login.

### Can I use it in the cloud?

Yes, on any VM that runs Docker. Use HTTPS in front of it (a reverse proxy), keep **Allow signup** off, and add the server's address to `.env` (see [Installation](Installation#reaching-yosint-from-other-machines)). Leave **Allow cameras** and **Allow adding videos from links** off unless you trust everyone with an account.

### What's the licence?

YOSINT uses Ultralytics YOLO, which is AGPL-3.0. If you distribute YOSINT or run it as a network service, its source must be AGPL-compatible.

### Where do I report a bug or ask for a feature?

[Open an issue](https://github.com/nixintel/YOSINT/issues) on GitHub.
