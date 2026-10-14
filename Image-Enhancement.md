# Image Enhancement

Use **Neural Rendering → Image** for image previews and exports.

## Basic workflow

1. Add an image or folder and select the image to inspect.
2. Enable the processing cards you need.
3. Expand each card to change its controls.
4. Reorder cards by dragging them or using their order controls.
5. Click **Preview**, compare the result, and adjust.
6. Set output format and bit depth in **Export Settings**.
7. Click **Render Image(s)** and choose where to save.

The same enabled pipeline is used for the image batch.

## Choose effects for your goal

| Goal | Start with |
| --- | --- |
| Change a photo's appearance | DLSS Neural Rendering |
| Enlarge with AI | RTX Super Resolution or DLSS Super Resolution |
| Conventional resizing | Scaling |
| Exposure, white balance, contrast, saturation | Coloring |
| Apply a saved grade | Coloring → LUT File |
| Finishing detail | Sharpening |
| Film texture | Grain |

See [Processing Effects](Processing-Effects) for controls.

## Stage order

Cards run **top to bottom**. Every sizing card uses the previous card's dimensions. Two 2x upscalers produce 4x dimensions, so usually start with one sizing effect.

Examples to try:

- **DLSS Neural Rendering → Coloring → Sharpening**
- **RTX Super Resolution → Coloring → Sharpening**
- **Scaling → Coloring → Grain**

These are examples, not mandatory presets. Additional effects can change appearance rather than automatically improve every image.

## Compare the preview

- **Split:** original and processed image with a divider.
- **2-Up:** original and processed image side by side.
- **Output:** processed image alone.

Fit-to-view shows the whole image; 100% zoom helps judge detail. **Focus Preview** hides side panels; toggle it with **Ctrl+Shift+F**.

## Formats and metadata

Inputs include common raster formats, SVG, HEIF/HEIC, and many camera RAW formats. Animated or multipage images use the first frame/page.

Outputs: **PNG, JPEG, WebP, AVIF, and TIFF**. PNG/TIFF offer 8-bit or 16-bit output. JPEG, WebP, and AVIF expose quality controls.

The image path applies supported color profiles and EXIF orientation. Metadata is retained where supported by the output format. Transparency is preserved in supporting formats; JPEG composites it over white.

[Export Settings](Export-Settings) explains formats and naming.
