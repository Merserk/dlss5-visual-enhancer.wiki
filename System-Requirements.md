# System Requirements

## Basic requirements

- **Windows 11, 64-bit.**
- A **current NVIDIA driver** and a supported **NVIDIA RTX GPU** for NVIDIA effects.
- A writable application folder and enough storage for exports and temporary video data.
- A working **Vulkan-capable GPU and driver** for GPU video filters.

Use the complete portable release. Its dependencies are supplied with the package; a separate Python installation or CUDA Toolkit is not required to run it.

## GPU support by feature

| Feature | Hardware |
| --- | --- |
| DLSS Super Resolution, RTX Super Resolution, RTX Video HDR | Supported NVIDIA RTX hardware and driver; support is checked during initialization |
| Video Super Resolution, Upscale (Lightweight) | Supported RTX 20, 30, 40, and 50 series GPUs |
| DLSS Frame Generation | RTX 40 or 50 series; enable Windows Hardware-accelerated GPU scheduling |
| Video Frame Generation | RTX 40 or 50 series on Windows |
| DLSS Neural Rendering | An RTX GPU accepted by the bundled NVIDIA model and installed driver; the application checks availability |
| NVIDIA NVENC output | Hardware support for the selected encoder |
| AV1 through NVIDIA NVENC | RTX 40 or 50 series |

A GPU generation alone does not guarantee that every model initializes. An unsupported effect reports an error; select another effect or use supported hardware.

AMD and Intel Vulkan devices can handle applicable video filtering and decoding/encoding paths. They do not run NVIDIA AI effects. **CPU** decoding/encoding does not replace the Vulkan GPU needed by GPU filters.

## Scheduling for DLSS Frame Generation

Open **Windows Settings → System → Display → Graphics → Default graphics settings**, enable **Hardware-accelerated GPU scheduling**, and restart Windows. The exact Windows label can vary.

## Memory and speed

Memory use depends on source/output resolution, effects, Neural Rendering passes, and generated frame rate. Increasing both resolution and FPS greatly increases processing work.

If memory runs out, try fewer effects, one Neural Rendering pass, a smaller scale factor, or a lower frame-generation target. Test a short preview before a long export.

Hardware references: [NVIDIA DLSS](https://developer.nvidia.com/rtx/dlss), [Video Frame Generation](https://docs.nvidia.com/maxine/vfx/latest/Filters/VideoFrameGeneration.html), and [encoder support matrix](https://developer.nvidia.com/video-encode-and-decode-gpu-support-matrix-new).
