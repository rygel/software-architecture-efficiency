---
name: local-video-gpu
metadata:
  version: "1.4.3"
description: Select hardware AV1, HEVC or H.264 for local video renders and exports. Use for generation, compositing, transcoding, slow exports, high CPU use, GPU acceleration, VRAM pressure or NVENC fallbacks. Skip creative prompts, storyboards, playback troubleshooting and hosted generation without local processing.
---

# Local video on the GPU

Prefer GPU execution for every supported frame stage. For implementation requests, change the existing renderer or export pipeline within scope. For reviews, give a stage-by-stage recommendation. In either case identify remaining CPU work and distinguish observed results from proposed changes.

Start with the project's renderer, presets, logs and previous timings. Respect device reservations and user pauses. A review alone does not authorize running a model or a full render.

## Choose the encoder before rendering

For each new encode, including previews, segments, intermediates and final exports, use the first supported option in this order:

1. Hardware AV1.
2. Hardware H.265/HEVC only if hardware AV1 is unsupported for the job.
3. Hardware H.264/AVC only if both newer hardware codecs are unsupported for the job.

Check the actual device's **encode** capabilities, driver and application backend against resolution, frame rate, profile, bit depth, chroma, alpha, HDR and required destination support. Decode support and an encoder listed in a build are insufficient. Preserve output requirements. A preset default or a preference for wider playback compatibility cannot justify a downgrade.

Pin the chosen hardware encoder and disable automatic software fallback. Record the evidence for skipping any higher priority codec. If support is unknown, no hardware qualifies, or the encoder fails at runtime, stop and report the constraint and exact error. A busy device or an out-of-memory error does not establish missing codec support.

CPU rendering or encoding requires an explicit user request for that job. A request to finish the export or use a particular codec grants no such permission. The same rule applies to falling back to software decoding, frame effects or model offload. CPU orchestration, audio and muxing remain allowed.

When rendering is authorized, verify a short representative output before scaling up. Check the actual hardware backend in the runtime log and probe the video stream for the selected codec and required properties. Repeat for every generated file before acceptance, reuse or delivery. Stop on a mismatch, software substitution or unverifiable output. For a container-only change, copy compatible streams unchanged.

## Trace a frame

Follow the actual path from input to finished file. For each applicable stage record the current device, evidence, processing time, next device and any copy or wait. Mark missing observations unknown.

- **Generate or decode.** For model-based generation, check where the model, intermediate tensors and image decoder run. Look for CPU offload between steps. For a scene renderer, verify the selected render device and backend. For footage, check hardware decoding against the actual codec, profile, bit depth and pixel format.
- **Process frames.** Check scaling, colour conversion, effects, interpolation, compositing, captions and readback. Look for per-frame CPU loops, intermediate image files and automatic format conversions.
- **Encode and finish.** Verify the encoder separately. NVENC activity establishes encoding only. Account for audio, muxing and disk waits separately from frame work.

Use the running job's device logs, negotiated filter graph or profiler trace. A build's feature list, requested flag or aggregate GPU percentage cannot establish which stages ran on hardware.

## Prefer a continuous GPU path

1. Remove unnecessary work first. If only repackaging compatible streams, copy them without decoding or re-encoding.
2. Select supported GPU implementations for the remaining frame stages, starting with the largest measured CPU cost. Check the installed driver, runtime, renderer build and device interoperability. Reuse device buffers or compatible surfaces through encoding. Verify transfers even when adjacent stages both use a GPU.
3. If an effect needs the CPU, try a compatible GPU equivalent. For static overlays, consider reusing an uploaded texture. If no GPU path works, stop unless the user explicitly requests CPU processing for that stage. Group authorized CPU operations between one download and re-upload where possible.
4. Bound in-flight frames and batches against observed memory headroom. On memory pressure, try smaller batches or supported tiling and check seams and temporal consistency. Preserve resolution, model, precision and quality requirements. Report any authorized CPU stage and its reason.

Example: a CPU compositor sends raw frames to NVENC. Changing the encoder preset leaves compositing on the CPU. Test the renderer's GPU compositor and a compatible handoff to the encoder. Check the trace for a readback before claiming frames stay on the device.

## Verify the change

Compare the same short representative segment with the existing path. Match inputs, seed where applicable, effects, resolution, frame rate, quality target and audio. Separate startup from steady state. Record wall time to a usable file, process-tree CPU-seconds, peak device memory and stage timings. Overlapping stage times need not sum to elapsed time.

Check decoded output for frame count and timing, colour and HDR metadata where required, overlays, motion artifacts and audio sync. Reject broken output. If CPU use falls but elapsed time rises, report both and use the user's priority. Keep the known-good path for rollback. Without a run, name the exact trace or comparison still needed.

For FFmpeg, see [hardware acceleration and device selection](https://ffmpeg.org/ffmpeg.html#Advanced-Video-options) and [hardware frame transfers](https://ffmpeg.org/ffmpeg-filters.html#hwdownload).
