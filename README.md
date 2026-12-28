# FFmpeg 9.1 — Windows x64 — AVS2 / AVS3

This repository builds a Windows x64 FFmpeg package from upstream source code.

## Requested codec support

- AVS2 encoding: `libxavs2`
- AVS2 decoding: `libdavs2`
- AVS3 decoding: `libuavs3d` (10-bit support enabled)

## Build design

- FFmpeg release tag: `n9.1` from the official FFmpeg Git repository.
- AVS libraries: upstream repositories from PKU-VCL and uavs3.
- Target: Windows x64 / Microsoft Visual C++ (MSVC), using the official FFmpeg MSVC toolchain.
- FFmpeg and external codec libraries are built static; the delivered ZIP contains `ffmpeg.exe`, `ffprobe.exe`, source revision manifest, build configuration, codec lists and SHA-256 checksums.
- GitHub Actions logs are retained as an artifact for inspection.

## Build status

The MSVC validation workflow is configured in `.github/workflows/msvc-probe.yml`; the final FFmpeg packaging workflow will be added after static-library and codec integration checks pass. A successful workflow and successful codec-registration checks are required before any ZIP is described as a completed build. A build attempt is not itself proof of successful AVS decoding; real AVS2/AVS3 sample-stream tests remain a separate validation step.

## Upstream sources

- [FFmpeg](https://git.ffmpeg.org/ffmpeg.git)
- [xavs2](https://github.com/pkuvcl/xavs2)
- [davs2](https://github.com/pkuvcl/davs2)
- [uavs3d](https://github.com/uavs3/uavs3d)
