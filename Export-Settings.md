# Export Settings

Processing cards define the picture. **Export Settings** defines the saved file. The **Export** dialog chooses destination and filename.

## Image output

| Format | Typical use |
| --- | --- |
| PNG | Lossless images and transparency |
| JPEG | Smaller photographs; no transparency |
| WebP | Compact images with optional transparency |
| AVIF | Compact modern image delivery |
| TIFF | High-precision images for further editing |

**PNG and TIFF** offer 8-bit and 16-bit output. **JPEG, WebP, and AVIF** offer Image Quality. Higher quality generally creates larger files.

Supported metadata is retained where the format allows it. JPEG composites transparency over white.

## Video output

A **codec** compresses the picture; a **container** holds video, audio, and other streams. Choose them separately.

| Codec | Compatible containers | HDR export |
| --- | --- | --- |
| H.264 | MP4, MKV, MOV | No |
| H.265 | MP4, MKV, MOV | Yes |
| AV1 | MP4, MKV | Yes |
| ProRes Proxy / HQ | MOV, MKV | Yes |
| FFV1 Lossless RGB 10-bit | MKV | Yes |

The application offers compatible containers and may select a suitable default after a codec change.

**H.264 + MP4** is a straightforward SDR delivery choice. **H.265 + MKV** is a practical HDR starting point. ProRes and FFV1 suit further editing or large high-quality intermediates.

### Hardware encoding and quality

Explicit **NVIDIA NVENC** choices require supported encoding hardware. Plain codec choices use the selected decoding/encoding path and can use hardware or software where supported.

**Auto (Default), Good, Best, and Max** control quality. Max can create much larger files. ProRes and FFV1 have codec-defined quality rather than the same adjustable choices.

Increased resolution, FPS, quality, or a different codec can make output larger than its source.

## HDR export

1. Use a pipeline that preserves HDR, or enable RTX Video HDR to convert SDR.
2. Choose H.265, AV1, ProRes, or FFV1.
3. Enable **Preserve / Export 10-bit HDR**.

The checkbox preserves/exports HDR; it does not itself convert SDR. RTX Video HDR performs conversion.

## Destination and naming

After **Render Image(s)** or **Render Video(s)**:

- **Same as Input:** save beside each source.
- **Output:** save under `data/outputs/`.
- **Select Folder:** use your chosen folder.

Naming modes:

- **Auto:** workflow-specific name.
- **Copy:** source base name.
- **Custom:** add your suffix.

Existing output files are not silently overwritten; a distinct filename is used when needed.

## Other media streams

Audio, metadata, and chapters are retained where supported. Audio can be copied or re-encoded for container compatibility. Subtitles depend on the processing path and container; they are not guaranteed for every workflow.

If subtitle retention is essential, inspect a short test export before processing the full batch.
