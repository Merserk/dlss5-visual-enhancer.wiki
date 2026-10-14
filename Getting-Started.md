# Getting Started

## Install

1. Check [System Requirements](System-Requirements).
2. Download the complete release ZIP from [GitHub Releases](https://github.com/Merserk/dlss5-visual-enhancer/releases).
3. Extract it to a writable folder.
4. Run **`Visual Enhancer.exe`**.

Keep the **`app/`** folder beside the executables. Launch from the extracted folder, not from inside the ZIP. The application opens a desktop window.

## Your first image

1. Open **Neural Rendering** and select **Image**.
2. Add an image using the file controls or drag it into the queue.
3. Enable **DLSS Neural Rendering** and expand its card.
4. Keep one pass and start with the default controls.
5. Click **Preview**. Compare the original and processed image.
6. In **Export Settings**, choose **PNG**.
7. Click **Render Image(s)**, select a destination, and confirm.

To enlarge the image instead, start with **RTX Super Resolution** at **2x**, or choose a [DLSS Super Resolution mode](Processing-Effects#dlss-super-resolution).

## Your first video

1. Select **Video**, then add a short SDR clip. Adding only a video automatically switches to Video mode.
2. Enable **Video Super Resolution**.
3. Choose **Standard Upscaling Modes**, a quality level, and a scale factor.
4. Move the playhead to a representative scene and click **Preview**.
5. Choose **H.264 + MP4** for an SDR result.
6. Click **Render Video(s)** and confirm the export destination.

Begin with one effect. After comparing its result, add others if they help.

## Queue and controls

Add multiple files or folders and select a queue item to inspect it. Images and videos have separate queues and effect arrangements.

**Stop** cancels active work; completed exports remain available. Pause/resume controls are available during exports. Per-file progress identifies the current item and any failed items.

You can paste clipboard images or copied local files with **Ctrl+V** while the processing workspace is active.

## Find your results

| Location | Contents |
| --- | --- |
| `data/outputs/` | Default finished exports |
| `data/config/` | Saved processing settings |
| `data/logs/` | Diagnostic logs |
| `data/jobs/` | Job records |
| `data/temp/` | Temporary processing and preview files |

Choose **Same as Input** or **Select Folder** in the Export dialog to save elsewhere.

## Updating

Close the application and extract the new package to a separate folder. Export important settings as a JSON preset first, then import it in the new copy. Keep finished media and external LUT/reference files.
