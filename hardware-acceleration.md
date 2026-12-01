# Hardware Acceleration

- [Introduction](#introduction)
- [To check on the Unraid server](#to-check-on-the-unraid-server)

<a name="introduction"></a>
## Introduction

At every start the server tests which encoder works (VAAPI, QSV, NVENC or the CPU). The
result is in the log (`"msg":"hardware"`). Testing again is done with
`POST /admin/api/v1/hardware/test` (with `Content-Type: application/json`, like every
changing admin request):

```sh
curl -b jar -H 'Content-Type: application/json' -X POST $S/hardware/test
```

- **Intel / AMD:** pass `/dev/dri` (the *GPU (/dev/dri)* device in the template, or
  `--device=/dev/dri`). The VA drivers come with jellyfin-ffmpeg: iHD and i965 (Intel) and
  radeonsi (AMD) in `/usr/lib/jellyfin-ffmpeg/lib/dri`, where its libva looks first; Debian's
  driver packages are not installed. The startup script adds the
  groups of `/dev/dri/renderD*` and `/dev/dri/card*` to the server automatically. If such
  a device belongs to group `root`, that group is deliberately not added; then loosen the
  device's permissions on Unraid (e.g. with the *Intel GPU TOP* plugin).
- **NVIDIA:** install the *Nvidia-Driver* plugin, add `--runtime=nvidia` to
  *Extra Parameters* and add the variables `NVIDIA_VISIBLE_DEVICES=all` and
  `NVIDIA_DRIVER_CAPABILITIES=all`.
- ffmpeg is **jellyfin-ffmpeg 7** from the official Jellyfin repository
  (`/usr/lib/jellyfin-ffmpeg/ffmpeg`, also as `ffmpeg` in the `PATH`; `YOMI_FFMPEG` and
  `YOMI_FFPROBE` point to it). Debian bookworm's ffmpeg (5.1) is too old: Yomi uses
  `-readrate_initial_burst` (≥ 6.1), tone mapping in `vpp_qsv` (≥ 6) and FLAC/DTS in fMP4.
  jellyfin-ffmpeg has zscale, VAAPI, QSV (oneVPL), NVENC and its own VA drivers.
- HDR to SDR (tone mapping): on the CPU with `zscale` + `tonemap`, on VAAPI with
  `tonemap_vaapi`, on QSV with `vpp_qsv`. To check:

  ```sh
  docker exec yomi-server ffmpeg -hide_banner -version | head -n 1   # 7.x-Jellyfin
  docker exec yomi-server ffmpeg -hide_banner -filters | grep -E 'zscale|tonemap_vaapi|vpp_qsv'
  docker exec yomi-server ffmpeg -hide_banner -encoders | grep -E 'vaapi|qsv|nvenc'
  docker exec yomi-server ls /usr/lib/jellyfin-ffmpeg/lib/dri    # bundled VA drivers (iHD)
  ```

At most 2 video transcodes run at the same time by default. Remuxing and
transcoding only the audio do not count. HEVC is only chosen as target if the hardware test
found a working HEVC encoder; otherwise H.264.

Three transcoding settings can be changed in the admin UI (`PUT /admin/api/v1/settings`) and
take effect immediately, without a restart:

- `hardwareMode`: `auto` (default, use the detected hardware) or `cpu` (always transcode on the
  CPU, whatever the hardware test found).
- `maxTranscodes`: 1 to 8 concurrent video transcodes. Precedence: the setting, then the
  `YOMI_MAX_TRANSCODES` environment variable, then the default 2. `null` removes the setting.
  Lowering the limit never stops running sessions. `maxTranscodesSource` tells which one applies.
- `transcodeVideo`: `true` (default) or `false`. With `false` video is never transcoded:
  files are only remuxed, or get only their audio transcoded. A file that can only be played
  by transcoding the video (a codec the TV cannot play, burned-in image subtitles, a viewer
  outside the home whose connection needs a lower quality, or a copy that failed before) gets
  `409 transcoding_off`. The hardware test and the speed test still work. In the admin UI this
  is the choice *Off* in the same select as `hardwareMode` (*Convert video*);
  `hardwareMode` keeps its value while it is off.

The transcode folder is shown read-only; change it in the Unraid container settings
(`YOMI_TRANSCODE_DIR` and the path mapping), then restart the container.

<a name="to-check-on-the-unraid-server"></a>
## To check on the Unraid server

These points cannot be tested on the development machine (no Docker, no GPU) and have to
be checked on the real server:

- [ ] Run `yomi-server reset-password <name>` once from the container console (which runs
      as root) and confirm that the server can still write its database afterwards: no
      root-owned `yomi.db-wal` or `yomi.db-shm` in `/mnt/user/appdata/yomi-server`
      (`ls -l`), and a change in the admin API (for example renaming a profile) still works.

- [ ] The image builds; `ffmpeg -version` in the container shows jellyfin-ffmpeg 7.
- [ ] The hardware test (`"msg":"hardware"` in the log) finds VAAPI or QSV with
      `h264: true`, and `hevc`/`tonemap` match the GPU.
- [ ] AMD: VAAPI works with jellyfin-ffmpeg's bundled radeonsi driver. Intel: QSV and
      VAAPI work with the bundled iHD driver (i965 for older chips).
- [ ] 4K HEVC Main10 HDR10 → H.264 and → HEVC on the hardware reaches at least realtime
      (`speed=` ≥ 1x). Note: decoding happens in software for now; only encoding and tone
      mapping run on the GPU.
- [ ] Tone mapping on the hardware (VAAPI `tonemap_vaapi`, QSV `vpp_qsv`) gives correct
      colours and reaches realtime.
- [ ] Burning in PGS subtitles on 4K reaches realtime.
- [ ] Remuxing with FLAC and DTS audio in fMP4 works and plays on the TV.
- [ ] A long remux in the transcode folder grows no faster than ~2× realtime.
