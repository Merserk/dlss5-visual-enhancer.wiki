# Processing Effects

Each effect is a separate card in **Neural Rendering**. Its switch enables it; expanding the card shows controls. Reordering changes processing order.

Image and Video keep separate arrangements and enabled cards. Some parameters are shared between corresponding Image and Video cards.

## DLSS Neural Rendering

Changes appearance using NVIDIA's neural model. It is an enhancement effect, not a sizing control.

| Control | Meaning |
| --- | --- |
| NR Style | Style 0, Style 1, or Style 2; compare them on your source |
| NR Intensity | Overall strength, 0–2; default 1 |
| NR Passes | 1–4 passes; more passes add work and may change appearance more |
| Local Tone Strength | Local tonal influence, 0–1 |
| Local Structure Strength | Structural/detail influence, 0–1 |
| Skin Structure Strength | Skin-specific structure, available with Automatic Mask |
| Automatic Mask | Uses the model's automatic masking |
| Optical Flow Quality | Video temporal-guide quality: High, Medium, Low |

### NR Control Mask

Use **Load Control Mask...** to select an image:

- **Red:** Neural Rendering intensity.
- **Green:** local tone strength.
- **Blue:** local structure strength.

Channel brightness supplies the corresponding control value. Align the mask with the source content. For video, the selected mask is reused across frames.

A custom mask **replaces Automatic Mask**. Use **Clear Mask** to return to automatic masking or unmasked controls. Custom mask selection is not embedded in exported presets; load it again for that session.

## Scaling

Conventional resizing without an AI model. Choose a scale and an image/video resampling filter.

Use it for explicit resizing, including reduction. It acts on incoming dimensions, so a later upscaler can enlarge the result again.

## DLSS Super Resolution

Output sizing follows the mode:

| Mode | Approximate scale |
| --- | --- |
| DLAA | 1x |
| Quality | 1.5x |
| Balanced | 1.72x |
| Performance | 2x |
| Ultra Performance | 3x |

Presets change reconstruction behavior. Start with **Default** and compare alternatives on the same source. Video also offers optical-flow quality.

The video card requires SDR at its pipeline position.

## RTX Super Resolution

RTX Video enhancement and upscaling for Image or Video.

- **Quality:** levels 1–4.
- **Sizing:** scale factor or custom dimensions.
- **1x:** enhance without enlargement.
- **Lock aspect ratio:** retain proportions when setting dimensions.

Custom output cannot be smaller than the incoming dimensions. The limit is 16384 pixels per dimension. Video input at this card must be SDR.

This and **Video Super Resolution** are separate choices; start with one upscaler.

## Video Super Resolution

Video-only enhancement with four families:

| Mode family | Use |
| --- | --- |
| Standard Upscaling Modes | General enhancement and upscaling |
| Denoise Modes | Noise reduction at the incoming resolution |
| Deblur Modes | Deblurring at the incoming resolution |
| High-Bitrate Modes | Alternative upscaling models intended for high-bitrate sources |

Choose a quality level and **Strength**. Standard mode also includes Bicubic. Upscaling families offer scale-factor or custom-dimension sizing and aspect-ratio locking.

Denoise and Deblur do **not** enlarge video. Add a separate upscaling card afterward if needed.

## Upscale (Lightweight)

Video upscaling with **4/3x, 1.5x, 2x, 3x, or 4x**, plus **Sharpening strength**.

Both dimensions must yield exact whole-pixel output at the selected scale. It requires SDR at its pipeline position.

## RTX Video HDR

Converts SDR video to HDR without changing dimensions.

| Control | Range / choices |
| --- | --- |
| Contrast | 0–200 |
| Saturation | 0–200 |
| Middle gray | 10–100 |
| Peak luminance | 400–2000 nits |
| Processing precision | Packed 10-bit or FP16 |

Peak luminance is an output target, not a screen-brightness control. Judge HDR in an HDR-capable playback setup. To export, choose an HDR codec and enable **Preserve / Export 10-bit HDR**.

## Frame-generation effects

**DLSS Frame Generation** and **Video Frame Generation** create intermediate frames. Enable one, not both.

See [Frame Interpolation](Frame-Interpolation) for engines, multipliers, target FPS, scene cuts, and limitations.

## Coloring

Choose **Color Adjustment** for manual controls, or **LUT File** for a `.cube` look.

Controls cover exposure, contrast, highlights, shadows, whites, blacks, midtones, temperature, tint, hue, vibrance, and saturation. **LUT Strength** adjusts grading influence; 100% applies the normal grade, while higher values intensify it.

Choose a **Reference Image** to derive a matching grade, compare it on your source, and adjust strength. Automatic analysis controls can establish adjustments from the selected image or video sampling option.

Use **Save Graded 3D LUT** to export the grade for reuse. A LUT contains color changes, not Neural Rendering, sizing, sharpening, grain, or frame generation.

Put grading before HDR conversion for a straightforward SDR-to-HDR workflow.

## Sharpening

Choose **NVIDIA NIS** or **AMD CAS** and set strength. Inspect at 100% zoom: too much sharpening can emphasize noise or create edge halos.

Nonzero sharpening must precede HDR conversion in the current video pipeline.

## Grain

Adds film texture with **Amount, Size, Color, Tonal Response, and Seed** controls. Video supports **Animated grain**.

Grain changes texture; it does not restore source detail. It can be used in compatible HDR workflows.
