# DLSS 5 Visual Enhancer — Wiki

> **30-second version:** This app cleans up and upscales your images and videos, and can make videos smoother with more frames. Unzip → run `start.bat` → pick a tab → Render.

Independent community project. Not affiliated with NVIDIA, ReShade, RenoDX, or FFmpeg.

> Documentation targets the current v5.x releases. Some options may differ slightly between versions.

## Which tab do I need?

| I want to... | Go to |
|---|---|
| Make a photo / picture sharper or bigger | [Image Enhancement](Image-Enhancement) |
| Make a video sharper or bigger | [Video Enhancement](Video-Enhancement) |
| Make a video smoother (more FPS) | [Frame Interpolation](Frame-Interpolation) |
| Change GPU, previews, save my setup | [Settings Explained](Settings-Explained) |
| Something went wrong | [FAQ & Troubleshooting](FAQ-Troubleshooting) |

New here? Start with [Getting Started](Getting-Started).

## How it works in 3 steps

1. **Add files** — drag in one file or a whole batch. You can reorder batch files.
2. **Pick basics** — output size, format / codec, and file naming. Defaults are safe.
3. **Render** — press the big button, then get files from `outputs/` or the download list.

Only one render runs at a time. You can `Stop` anytime — finished files are kept.

## What you get

* `outputs/` — your finished files. Never overwritten, never deleted by the app.
* `logs/` — reports for each render + batch list. Useful if something fails.
* `jobs/` — temporary work data. Safe to ignore.
* `config/` — your saved settings. Kept between runs.

## Requirements in short

* Windows 11, NVIDIA RTX GPU.
* RTX 40 / 50 = full feature support (recommended).
* RTX 30 = works but slower, experimental.
* Smooth-video (Frame Interpolation) needs RTX 40 / 50 + recent driver + HAGS on in Windows.

Details: [System Requirements](System-Requirements) • [Getting Started](Getting-Started)
