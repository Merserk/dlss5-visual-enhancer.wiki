# Settings Explained

Open **Settings** for application preferences. Individual effects stay in Image/Video cards; file format and quality stay in Export Settings.

## Interface language

Choose a supported language. The layout follows it, including right-to-left layout where applicable.

## AI Processing GPU

Select the NVIDIA GPU used by supported AI/NGX effects. Start with **Automatic** unless you need a specific adapter.

On a multi-GPU system, choose an RTX GPU that supports your effects and has sufficient available memory.

## Decoding / Encoding Device

A separate selection for the video media path:

- **Automatic:** choose an available path.
- **CPU:** software decoding/encoding where applicable.
- **Detected GPU:** use a supported hardware path for that device.

This does not turn NVIDIA AI effects into CPU, AMD, or Intel effects. GPU video filters still require a Vulkan-capable device.

Explicit NVIDIA NVENC output requires compatible NVIDIA hardware regardless of a software preference.

## Realtime Preview

Supported changes can refresh the selected preview automatically. Turn it off to change several controls and then click **Preview** once.

Manual Preview is useful for clips and effects needing temporal evaluation. Seeking selects the video preview position.

## Settings presets

### Save a setup

1. Enter a name under **Settings Presets**.
2. Click **Export Preset...**.
3. Save the JSON file somewhere you can find it.

### Restore a setup

1. Click **Import...**.
2. Select the saved JSON.
3. Check enabled cards, order, and export settings before rendering.

Presets include processing parameters, card arrangements, enabled effects, and supported export/device settings. LUT/reference files are referenced by path; keep them accessible.

**NR Control Mask selection is not included**; load it again separately. Older supported presets are migrated. New video cards are not automatically enabled just because the application added them.

Presets also work with [the command line](Command-Line).

## Reset and portable files

Use reset controls to restore the indicated settings. Export a preset first if you want to recover your setup.

Portable data locations:

- `data/config/`: processing settings.
- `data/outputs/`: default completed exports.
- `data/logs/`: logs.
- `data/jobs/`: job records.
- `data/temp/`: temporary files, previews, and portable application state.

Moving the application folder together keeps its data with it. External source media, LUTs, and references still need accessible paths.

There are no manual rolling-cache format or size controls in this release.
