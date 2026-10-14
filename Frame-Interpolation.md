# Frame Interpolation

Frame generation makes motion smoother by creating intermediate frames. In **Neural Rendering → Video**, choose **DLSS Frame Generation** or **Video Frame Generation**.

These are cards inside the Video pipeline, not separate workspaces.

## Quick setup

1. Add a video and select Video mode.
2. Enable **one** frame-generation card.
3. Choose a target FPS or multiplier.
4. Preview a short scene with visible motion.
5. Check fast movement, scene changes, and moving edges.
6. Select export settings and render the full video.

Requested FPS must exceed the frame rate **entering the card**. If an earlier effect changed cadence, use that new rate as the input.

## DLSS Frame Generation

| Control | Meaning |
| --- | --- |
| Output FPS | Target frame rate |
| DLSS engine | Auto, Native DLSSG, or Cascade |
| Optical Flow Quality | High, Medium, or Low |
| Preview length | Short preview duration |

**Auto** chooses a plan for the source and target. **Native DLSSG** uses the native generation path. **Cascade** can use multiple interpolation stages to reach the rate.

Higher targets add processing and can expose artifacts. Compare before using a large batch.

## Video Frame Generation

| Control | Meaning |
| --- | --- |
| Model | Low, Medium, High |
| Frame-rate mode | Multiplier or Target FPS |
| Multiplier | 2x through 8x |
| Target FPS | Desired output FPS |
| Automatic scene-cut detection | Resets interpolation when scenes change |

Examples:

- 24 FPS entering the card with **2x** targets 48 FPS.
- 30 FPS with **Target FPS = 60** targets 60 FPS.

Multiplier mode follows the rate entering this card, not necessarily the original file rate.

## Hardware and HDR

Both choices need supported RTX hardware. DLSS Frame Generation also needs Windows Hardware-accelerated GPU scheduling; see [System Requirements](System-Requirements).

Supported HDR workflows can use frame generation. Keep SDR-only effects before conversion, enable HDR export, and choose an HDR codec.

## Practical limits

- Use **one frame-generation engine** per workflow.
- Higher FPS does not remove source motion blur.
- Interpolation can create artifacts around occlusions, fast movement, fine patterns, or cuts.
- Keep Video Frame Generation scene-cut detection enabled unless you have a reason to disable it.
- Rendering creates a new output file; the original remains unchanged.
