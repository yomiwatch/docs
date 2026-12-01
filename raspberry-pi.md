# Raspberry Pi

A Raspberry Pi 4 or 5 runs Yomi with [Docker Compose](/docs/{{version}}/docker) or as
[Linux binary](/docs/{{version}}/linux). It needs a **64-bit** OS (Raspberry Pi OS 64-bit,
the default since the Pi 4); a 32-bit OS and the Pi 3 or older are not supported.

- Playing a file as it is (remux), or converting only its audio, works fine.
- Converting the video runs on the processor: the Pi 5 has no hardware video encoder and Yomi
  does not use the Pi 4's. A Pi 5 may just manage one 1080p stream; 4K does not work. Set
  `YOMI_MAX_TRANSCODES=1`.
- Leave out the `/dev/dri` lines in the compose file: the Pi has no GPU that Yomi uses.
