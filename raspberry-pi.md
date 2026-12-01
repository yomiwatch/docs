# Raspberry Pi

A Raspberry Pi 4 or 5 can run Yomi, with [Docker Compose](/docs/{{version}}/docker) or as
[Linux binary](/docs/{{version}}/linux). It needs a **64-bit** OS (Raspberry Pi OS 64-bit, the
default since the Pi 4). A 32-bit OS and the Pi 3 or older are not supported.

- Playing files as they are, or converting only the audio, works fine.
- Converting video is slow: the Pi does it on its processor. A Pi 5 may just manage one
  1080p stream; 4K does not work. Set `YOMI_MAX_TRANSCODES=1`.
- With Docker, leave out the `/dev/dri` lines in the compose file: Yomi does not use the Pi's
  graphics chip.
