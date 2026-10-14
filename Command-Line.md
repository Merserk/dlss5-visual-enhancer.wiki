# Command Line

Run **`VE_CLI.exe`** from PowerShell or Command Prompt. Keep it beside the application's **`app/`** folder.

The CLI uses the same processing engines as the desktop application.

## Commands

| Command | Purpose |
| --- | --- |
| `render` | Neural Rendering, or an enabled pipeline from a preset |
| `upscale` | RTX or DLSS Super Resolution |
| `interpolate` | DLSS Frame Generation to a target FPS |
| `devices` | List NVIDIA GPUs |

Start with:

```powershell
.\VE_CLI.exe --help
.\VE_CLI.exe render --help
.\VE_CLI.exe devices
```

## Examples

```powershell
# Neural Rendering
.\VE_CLI.exe render "C:\Media\photo.png" -o "C:\Results\photo.png"
.\VE_CLI.exe render "C:\Media\clip.mp4" -o "C:\Results"

# RTX upscaling
.\VE_CLI.exe upscale "clip.mp4" --scale 2 -o "results"

# DLSS upscaling
.\VE_CLI.exe upscale "photo.png" --engine dlss --mode quality -o "results"

# DLSS Frame Generation
.\VE_CLI.exe interpolate "clip.mp4" --fps 60 -o "results"

# Any enabled pipeline from an exported desktop preset
.\VE_CLI.exe render "clip.mp4" --preset "pipeline.json" -o "results"

# Folder and subfolders
.\VE_CLI.exe render "C:\Media" --recursive -o "C:\Results"
```

For Video Super Resolution, Lightweight Upscale, Video Frame Generation, or advanced combinations, export the desired desktop preset and use **`render --preset`**.

## Output and options

Without **`-o`**, output goes to **`data/outputs/`**. With one input, `-o` can name a file; for batches, use a folder.

The CLI starts from factory defaults unless a preset is supplied. Explicit flags override corresponding preset values.

| Option | Purpose |
| --- | --- |
| `--preset FILE` | JSON settings preset |
| `--gpu auto\|INDEX\|UUID` | NVIDIA processing GPU |
| `--format png\|jpeg\|webp\|avif\|tiff` | Image format |
| `--codec h264\|hevc\|av1\|prores\|ffv1` | Video codec |
| `--container mp4\|mkv\|mov` | Compatible container |
| `--quality auto\|good\|best\|max` | Video quality |
| `--recursive` | Include subfolders |
| `--dry-run` | Inspect a plan without rendering or checking effect hardware |
| `--json --quiet` | Machine-readable result without progress |

Direct `--codec` uses plain codec names; presets can retain NVIDIA NVENC choices and advanced HDR settings.

`--scale` and `--size WIDTHxHEIGHT` select RTX sizing and cannot be combined. DLSS sizing comes from `--mode`: `dlaa`, `quality`, `balanced`, `performance`, or `ultra-performance`.

## Scripting and cancellation

```powershell
$resultText = .\VE_CLI.exe render "clip.mp4" --preset "pipeline.json" --json --quiet -o "results"
$exitCode = $LASTEXITCODE
$result = $resultText | ConvertFrom-Json
$result.items
```

JSON goes to standard output; progress/errors use standard error. Existing files are not overwritten. **Ctrl+C** or **Ctrl+Break** requests cancellation.

| Exit code | Meaning |
| --- | --- |
| 0 | Success |
| 1 | Processing or hardware failure |
| 2 | Invalid arguments, files, or settings |
| 130 | Cancelled |
