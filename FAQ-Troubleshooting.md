# FAQ & Troubleshooting

## The application does not start

Extract the complete release again and launch **`Visual Enhancer.exe`** from the extracted folder. Keep **`app/`** beside it. Use a writable location and check [System Requirements](System-Requirements).

For a missing DLL or platform-plugin error, restore the complete matching package. The executable alone is insufficient.

## Nothing changes in the output

Cards are off by default. Enable the effect switch, not just its expanded controls. Check the Image/Video mode and selected queue item.

Neutral adjustments may look unchanged. Compare with Preview before exporting.

## Wrong settings appear for a file

Use **Image** for images and **Video** for videos. Adding only a video switches to Video mode, but the queues and enabled effects remain separate.

Select the intended item and allow its metadata to load.

## An effect says my GPU is unsupported

Check [feature requirements](System-Requirements), update the NVIDIA driver, and choose the correct **AI Processing GPU**. An RTX GPU does not guarantee support for every model or generation feature.

For DLSS Frame Generation, enable Windows Hardware-accelerated GPU scheduling and restart.

## Preview is slow or memory runs out

Try one effect, one Neural Rendering pass, a smaller scale, and lower target FPS. Preview a short scene first.

Do not enable several sizing cards unless you intend their scales to multiply. Closing other GPU-heavy applications can free memory.

## Output is larger than expected

Each sizing stage uses the previous result. Two 2x stages produce 4x dimensions.

Higher FPS, quality, ProRes, and lossless codecs can increase file size. Check cards and [Export Settings](Export-Settings).

## My stage order is rejected

Read the reported card name. Common causes:

- An SDR-only effect after HDR conversion.
- RTX Video HDR receiving HDR input.
- Both frame-generation engines enabled.
- Target FPS no higher than the rate entering its card.
- Odd final dimensions with a codec that needs even dimensions.
- Lightweight Upscale producing fractional pixel dimensions.

Move, disable, or resize the identified card and preview again.

## HDR looks washed out or dark

Check that the pipeline is HDR, the codec supports it, and **Preserve / Export 10-bit HDR** is enabled. For SDR conversion, enable **RTX Video HDR**; the checkbox alone does not convert.

Evaluate the saved file with an HDR-capable player/display setup. An SDR playback path can display HDR incorrectly.

## Frame generation has artifacts

Inspect moving edges, occlusions, fine patterns, and cuts. Try a lower target or another available quality/model. Keep Video Frame Generation scene-cut detection enabled.

Frame generation cannot remove existing source motion blur.

## Where are my exported files?

Default: **`data/outputs/`**, not the old top-level outputs folder. Check the Export destination: Output, Same as Input, or Select Folder.

Use the outputs-folder control or reveal a completed item in Explorer.

## My preset has missing references

Keep referenced LUTs and images accessible, or select new paths. Load the NR Control Mask separately; it is not embedded in the preset.

## Audio, subtitles, or metadata are missing

Retention depends on path, container, and source format. Subtitles are not preserved by every workflow. Inspect a short export; MKV supports more subtitle types than MP4/MOV.

See [Video Enhancement](Video-Enhancement#timing-and-other-streams) and [Export Settings](Export-Settings#other-media-streams).

## Where is Live playback?

The Live workspace and online enhanced playback are not part of this release. Use Image/Video pipelines for file processing.

## Report a problem

Include effect order, enabled cards, input dimensions/FPS, export settings, GPU, NVIDIA driver, exact error, and the relevant **`data/logs/`** log. A short reproducible sample helps.

Use [GitHub Issues](https://github.com/Merserk/dlss5-visual-enhancer/issues). Review logs before sharing because they can include local file paths.
