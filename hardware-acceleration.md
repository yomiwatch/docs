# Hardware Acceleration

- [Introduction](#introduction)
- [Intel and AMD](#intel-and-amd)
- [NVIDIA](#nvidia)
- [Transcoding settings](#transcoding-settings)
- [Details](#details)

When a TV cannot play a file as it is, Yomi converts (transcodes) it. A graphics chip does this
much faster than the CPU. This page shows how to give Yomi access to yours.

<a name="introduction"></a>
## Introduction

At every start Yomi tests which hardware works: Intel or AMD (VA-API, Intel Quick Sync), NVIDIA
(NVENC), or else the CPU. You see the result in *Settings → Transcoding*. After changing the
hardware setup, click *Test hardware again* there.

Everything Yomi needs, including the video drivers for Intel and AMD, is already in the
container. You only have to pass the graphics chip to the container.

<a name="intel-and-amd"></a>
## Intel and AMD

1. Pass `/dev/dri` to the container: the *GPU (/dev/dri)* device in the Unraid template, or
   `--device=/dev/dri` with Docker.
2. In *Settings → Transcoding*, click *Test hardware again* and check the result.

Yomi gets access to the device by itself. If the device belongs to the group `root`, it does
not; then loosen the device's permissions on Unraid, for example with the *Intel GPU TOP*
plugin.

<a name="nvidia"></a>
## NVIDIA

1. Install the *Nvidia-Driver* plugin on Unraid.
2. Add `--runtime=nvidia` to *Extra Parameters* of the container.
3. Add the variable `NVIDIA_VISIBLE_DEVICES=all`.
4. Add the variable `NVIDIA_DRIVER_CAPABILITIES=all`.
5. In *Settings → Transcoding*, click *Test hardware again* and check the result.

<a name="transcoding-settings"></a>
## Transcoding settings

These are in *Settings → Transcoding* and apply right away, without a restart.

- ***Convert video*:** *Automatic* uses the hardware Yomi found; *CPU only* always uses the
  CPU. *Off* never converts video: files are only copied, and audio can still be converted. A
  file that can only play after converting then shows a message on the TV.
- ***Transcodes at the same time (max.)*:** 1 to 8 videos at once (default 2). Copying a file or
  converting only its audio does not count. A lower limit does not stop what is already playing.
  This setting wins over the `YOMI_MAX_TRANSCODES` variable.
- ***Temporary folder*:** shown only. To change it, change `YOMI_TRANSCODE_DIR` and the path
  mapping in the container settings, then restart the container.

Yomi only converts to HEVC if the hardware test found a working HEVC encoder; otherwise it uses
H.264. With VA-API (Intel, AMD), the hardware test also checks:

- **Decoding:** which codecs the graphics card decodes (H.264, HEVC, HEVC 10-bit, VP9, AV1).
  Yomi then lets it decode those, which takes far less CPU. If that fails for a file, Yomi
  decodes it on the CPU.
- **Low-power encoding** (recent Intel): faster encoding, used when it works.
- **HDR on the graphics card** (Intel, amd64): HDR is converted to normal colours (tone mapping)
  with OpenCL on the graphics card. The Docker image includes Intel's OpenCL runtime for this.

Otherwise HDR is converted to normal colours on the CPU with the fast `tonemapx` filter of the
included ffmpeg.

<a name="details"></a>
## Details

Yomi uses the included jellyfin-ffmpeg 7. To check the ffmpeg version, the tone mapping filters,
the hardware encoders and the bundled drivers, run these commands. On Unraid the container is
called `yomi`; with Docker Compose, run `docker compose exec yomi-server …` in the Yomi folder
instead.

```sh
docker exec yomi ffmpeg -hide_banner -version | head -n 1   # 7.x-Jellyfin
docker exec yomi ffmpeg -hide_banner -filters | grep -E 'zscale|tonemapx|tonemap_opencl|vpp_qsv'
docker exec yomi ffmpeg -hide_banner -encoders | grep -E 'vaapi|qsv|nvenc'
docker exec yomi ls /usr/lib/jellyfin-ffmpeg/lib/dri    # bundled VA drivers (iHD)
```

The hardware test result is also in the log, as `"msg":"hardware"`.
