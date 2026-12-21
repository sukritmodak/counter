# BuildCount — Offline Building Measurement

A local browser-based tool for marking building footprints in images and video frames, counting buildings, and calculating measurements from a user-supplied scale.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern desktop browser (Chrome, Edge, or Firefox).
3. Load an image or video from your computer. The selected media is processed in the browser tab and is not uploaded.
4. Choose **Building footprint polygon**, click around each building, then select **Finish building**.
5. For real-world area and dimensions, calibrate the image using a known length: choose the line tool, click the two ends of that known reference, enter its actual length and unit, then choose **Set scale**.
6. Optionally enter a building height. The floor estimate uses the entered height divided by the floor-to-floor height.
7. Export results as CSV or JSON.

## Current capabilities

- Image and video-file input.
- Video playback, seeking, and frame-by-frame manual inspection.
- Manual polygon annotation and building count.
- Calibrated footprint area, perimeter, and axis-aligned length/depth estimates.
- Optional entered height and estimated storey count.
- CSV and JSON export.
- No server, account, cloud, remote API, external JavaScript library, or internet connection required at runtime.

## Measurement limitations — important

This first version is a **measurement and annotation tool, not an automatic AI detector**. Building outlines are manually marked by the operator. It does not yet automatically identify every house in a frame.

A single ordinary photograph or video frame cannot reliably provide absolute ground area, depth, or building height without scale and geometric information. For useful metric measurements:
- Use an orthorectified / top-down aerial image where possible.
- Calibrate with a known ground distance in the same image plane.
- For height, enter a surveyed/known height or use calibrated multi-view photogrammetry / stereo / depth data.
- Perspective distortion can make one scale invalid across the whole image. The displayed length/depth values are axis-aligned bounding-box estimates, not surveyed dimensions.

## Privacy

All media and annotations remain in the browser tab. Exported files are saved by the browser only when the user requests an export. Closing or refreshing the tab clears the current unsaved project.

## GitHub Pages

GitHub Pages can host the static interface, but Pages itself requires internet to open. For fully offline use, download the repository and open `index.html` locally.
