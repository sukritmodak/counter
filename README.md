# BuildCount — Offline AI Building Counter & Measurement

BuildCount is a static browser application for analysing local aerial images. It retains manual footprint annotation and adds an experimental, on-device AI building-region segmentation workflow.

## AI setup and use

1. Open the published site in Chrome or Edge while connected to the internet.
2. Load a still aerial image.
3. Select **Download AI model**. The app downloads the published building segmentation ONNX model (approximately 80 MB), verifies its SHA-256 checksum, and stores it in this browser's IndexedDB.
4. Once the app shell, ONNX Runtime Web files, and model have been cached, the AI inference can run in this browser without uploading the image or requiring a server.
5. Select **Scan image**. The app processes overlapping 512 × 512 image tiles, segments likely building pixels, and groups connected regions into candidate detections.
6. Review the result. Touching buildings may merge into one region, and one building may split into multiple regions. Correct the count and outlines manually before using measurements.

The first online visit and model/runtime download require internet. Offline use is tied to the same browser and site origin after successful caching; opening the HTML directly as a `file://` page is not the supported offline-AI setup. Keep the app available through its installed/cached GitHub Pages origin.

## What the AI model does — and does not do

- The bundled workflow uses the Panoptes building segmentation ONNX weights, a UNet++ / EfficientNet-B4 model trained using the WHU Building Dataset (512 × 512 RGB tiles at 0.3 m ground sampling distance).
- The model input is RGB, 512 × 512, scaled to [0, 1]. It runs locally through ONNX Runtime Web.
- It is a **semantic building-region segmentation model**, not a guaranteed instance counter. Connected regions are candidate groups; adjacent/touching roofs can merge.
- Its training imagery is near-vertical, high-resolution aerial imagery. Your uploaded aircraft-window photos are oblique, hazy, and contain occlusion/perspective. Accuracy on those photos is not established and may be substantially lower. It may miss distant buildings or merge apartment blocks.
- It does not infer reliable building height, true depth, or surveyed ground area from a single oblique photograph.
- The current AI scan is for still images. The existing video tools remain available for manual frame inspection; automatic video tracking is not yet implemented.

## Manual annotation and measurements

- Image and video-file input.
- Video playback, seeking, and frame-by-frame manual inspection.
- Manual building footprint polygons and count.
- Scale calibration from a known reference length.
- Footprint area, perimeter, and axis-aligned length/depth estimates.
- Optional manually entered height and estimated storey count.
- CSV and JSON export.

For metric measurements, use orthorectified/top-down imagery and a known ground reference in the same image plane. Perspective distortion can make a single scale invalid across an oblique image. Height must be surveyed/known or derived from calibrated multi-view photogrammetry/depth data.

## Model attribution and licences

- Building segmentation weights: [GeoLang/Panoptes weights-buildings-v1 release](https://github.com/GeoLang/panoptes/releases/tag/weights-buildings-v1).
- The release identifies the ONNX weights as exported from [giswqs/whu-building-unetplusplus-efficientnet-b4](https://huggingface.co/giswqs/whu-building-unetplusplus-efficientnet-b4), whose model weights are Apache-2.0.
- Training data: [WHU Building Dataset](https://study.rsgis.whu.edu.cn/pages/download/building_dataset.html). The release notes that the dataset states no licence and requests citation; users should review its terms before commercial or redistributed use.
- Panoptes source project is [AGPL-3.0-or-later](https://github.com/GeoLang/panoptes/blob/master/LICENSE). BuildCount uses the published ONNX weights and does not embed Panoptes source code.
- ONNX Runtime Web: [official documentation](https://onnxruntime.ai/docs/tutorials/web/).

## Privacy

Images are processed in the browser and are not uploaded by this app. The model and runtime are downloaded from their published sources during first-time setup and cached locally. The app stores the model in browser IndexedDB.

## Deployment

GitHub Pages: https://sukritmodak.github.io/counter/

The static site is deployed by the repository's GitHub Actions Pages workflow. The repository owner may need to set **Settings → Pages → Build and deployment → Source → GitHub Actions** before the workflow can publish.
