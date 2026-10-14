# Video Enhancement

Use **Neural Rendering → Video** to process files and batches. Video Super Resolution, Lightweight Upscale, HDR, and both frame-generation choices are separate cards.

## Basic workflow

1. Add a video and select it.
2. Enable one effect to begin.
3. Set quality, dimensions, or frame rate.
4. Seek to a representative scene.
5. Click **Preview**. Use the preview-length selector for short clip previews.
6. Inspect motion and detail in **Input**, **Output**, or **2-Up** view.
7. Set codec, container, quality, and HDR export in **Export Settings**.
8. Click **Render Video(s)**, choose the destination, and confirm.

Some effects use a selected-frame preview; temporal effects can need a clip preview. Realtime Preview refreshes supported changes automatically. A preview is not the full export.

## Choose an effect

| Goal | Effect |
| --- | --- |
| Neural appearance enhancement | DLSS Neural Rendering |
| General AI upscaling | RTX Super Resolution or DLSS Super Resolution |
| Upscaling with restoration options | Video Super Resolution |
| Denoise at the same dimensions | Video Super Resolution → Denoise Modes |
| Deblur at the same dimensions | Video Super Resolution → Deblur Modes |
| Simpler upscaling | Upscale (Lightweight) |
| Higher frame rate | DLSS Frame Generation or Video Frame Generation |
| SDR-to-HDR conversion | RTX Video HDR |
| Grade, sharpen, or add film texture | Coloring, Sharpening, Grain |

Use [Processing Effects](Processing-Effects) for controls and [Frame Interpolation](Frame-Interpolation) for smoother motion.

## Suggested workflows

Enable only the cards in the example you want to try:

- **Video Super Resolution → Coloring → Sharpening**
- **Video Super Resolution (Denoise) → Upscale (Lightweight)**
- **DLSS Neural Rendering → Coloring → Sharpening**
- **Video Super Resolution → Video Frame Generation → RTX Video HDR**

Start with one upscaling effect. Use **only one frame-generation engine** per workflow.

## HDR and stage order

RTX Video HDR converts **SDR** at its pipeline position; it does not reconvert HDR input.

For SDR-to-HDR output:

1. Put SDR-only sizing and sharpening before RTX Video HDR.
2. Enable **RTX Video HDR** and adjust its controls.
3. Choose an HDR-capable codec.
4. Enable **Preserve / Export 10-bit HDR**.

For existing HDR video, keep conversion off and choose effects that accept HDR. Conventional Scaling, DLSS Super Resolution, RTX Super Resolution, Lightweight Upscale, and nonzero Sharpening require SDR at their position.

The application validates the order before rendering. [Export Settings](Export-Settings) lists HDR codecs.

## Timing and other streams

Spatial effects keep the video's timing; frame generation changes the output cadence. Generated frames cannot recover detail missing from a blurred or compressed source.

Audio, metadata, and chapters are retained where the export path/container allow it. Subtitle preservation depends on the path: workflows containing the new video effects handle supported subtitles, while other paths may omit them. Choose MKV for subtitle formats MP4/MOV cannot carry, and check a sample if subtitle retention is important.

Inputs include MP4, MKV, MOV, AVI, WebM, M4V, TS/MTS/M2TS, WMV, and FLV.
