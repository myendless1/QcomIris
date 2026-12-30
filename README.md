# QcomIris

Qualcomm SM8550 Iris VPU (VPU3) hardware video decoder driver and Apple VideoToolbox paravirtual host for UniXNU.

Extracted from `UniXNU-sheng/drivers/QcomIris` and merged with the `zus` AirPlay multi-tile session budget and `SurfaceRelease` leak fixes in `kernel/VtHost.cpp`.

## Scope

- **Hardware VPU & HFI Gen2 (`src/`, `include/`)**: Iris VPU3 power/reset sequencing (`IrisVpu.c`), HFI Gen2 packet framing (`IrisHfi.c`), system and session state machines (`IrisSystem.c`, `IrisSession.c`), buffer size calculation (`IrisBuffers.c`), IOVA allocator (`IrisIova.c`), and 4KB-granule SMMU page-table management (`IrisMmu.c`, backed by `ArmSmmu4K`).
- **Kernel Media & VideoToolbox Bridges (`kernel/`)**: `IrisMedia.cpp` exposes the V4L2-shaped device interface to two interchangeable macOS/iPadOS kernel bridges:
  - **Native `AppleAVD` & `AppleAVE2Driver` (`AppleVideo.cpp`, `AppleVideo.h`)**: Publishes Apple's native `AppleAVD` (`AppleAVDUserClient`) and `AppleAVE2Driver` (`AppleAVE2UserClient`) IOKit services so Apple's stock signed `AppleVideoDecoder.bundle` / `AppleVideoEncoder.bundle` inside `VTDecoderXPCService` / `VTEncoderXPCService` drive Qualcomm Iris hardware directly (H.264 / HEVC 8-bit & 10-bit / VP9 / AV1 decode and H.264 / HEVC encode) — compatible with Apple's default XPC sandboxes and browser GPU sandboxes (e.g., Chrome WebCodecs) without a paravirtualization driver or third-party plug-ins. Controlled via `qcom_iris_apple_video_attach()`, boot-arg `iris-apple-video=0/1`, and `kern.iris_apple_video_stats`.
  - **VideoToolbox Paravirtual Host (`VtHost.cpp`, `VtParavirt.cpp`)**: Supports direct IOSurface NV12 (`420v`) and 10-bit P010 (`x420`) decoding, multi-session memory budgeting (up to 5/6 light 8-bit slots under a 12 Mpx budget for 4-tile AirPlay playback), and LRU known-surface tracking with safe `SurfaceRelease` reclamation.
- **16K CPU Page Compatibility**: `IOBufferMemoryDescriptor` allocations use 16,384-byte alignment; `IOMemoryDescriptor::withAddressRange` handles 4KB-aligned direct IOSurface planes cleanly across 16KB host pages while `IrisMmu.c` maps 4KB SMMU granules required by the Iris VPU hardware.

## Layout

| Directory | Contents |
| --- | --- |
| `include/` | Core C headers (`QcomIrisCore.h`, `QcomIrisVpu.h`, `QcomIrisHfi.h`, `QcomIrisSession.h`, `QcomIrisBuffers.h`, `QcomIrisIova.h`, `QcomIrisMmu.h`, `QcomIrisDevice.h`). |
| `src/` | Platform-independent C implementation of the Iris VPU3, HFI Gen2, SMMU, IOVA, and buffer engines. |
| `kernel/` | XNU/IOKit integration (`IrisMedia.cpp`, `AppleVideo.cpp`, `AppleVideo.h`, `VtHost.cpp`, `VtParavirt.cpp`, `VtWire.h`). |
| `shim/` | Minimal Linux compatibility definitions for pinned upstream `iris_vpu_buffer` and HFI Gen2 header files. |
| `tests/` | Host unit tests (`buffers_host`, `core_host`, `hfi_host`, `iova_host`, `mmu_host`, `session_host`, `system_host`, `vpu_host`, `media_host`). |
| `tools/` | Upstream Linux file fetcher (`fetch-sources.py`, `source-lock.json`) and host test runner (`check.sh`). |

## Firmware Prerequisites

SM8550 Iris requires the vendor Venus/VPU3 PAS firmware (`vpu30_4v.mbn` or `vpu30_4v.mdt` + split segments) signed for the target device. Firmware binaries are not stored in this repository; record their source and installation path in the device repository's `proprietary-files.txt`.

## Host Tests

Run all host tests (requires `ArmSmmu4K` as a sibling repo or via `ARM_SMMU_4K_DIR`):

```sh
./tools/check.sh
```
