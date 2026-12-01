# Docker Compose

For a Linux server with Docker (amd64, or arm64 such as a Raspberry Pi 4/5 with a 64-bit OS;
see [Raspberry Pi](/docs/{{version}}/raspberry-pi)). The image `ghcr.io/yomiwatch/yomi-server` is built for both.

1. Make a folder for Yomi and download the compose file into it:

   ```sh
   mkdir -p ~/yomi && cd ~/yomi
   curl -fsSLO https://raw.githubusercontent.com/yomiwatch/yomi-server/main/deploy/compose.yaml
   ```

2. Edit `compose.yaml`:
   - replace `/path/to/media` with your media folder (it is mounted read-only as `/media`;
     more folders go under `/media`, see the commented example);
   - set `PUID` and `PGID` to the numbers `id` prints for a user that can read your media;
   - for an Intel or AMD GPU, enable the `devices` lines (`/dev/dri`); for NVIDIA, the
     `runtime`, `NVIDIA_VISIBLE_DEVICES` and `NVIDIA_DRIVER_CAPABILITIES` lines (without
     `NVIDIA_DRIVER_CAPABILITIES: all` the container gets no video encoder and everything is
     transcoded on the CPU).
3. Start it: `docker compose up -d`. `config/` and `transcode/` are created next to the file;
   `transcode/` is emptied at every start, so keep it only for Yomi.
4. Open `http://<ip-of-the-server>:8098/admin/` and continue with [First start](/docs/{{version}}/first-start).
   On a VPS or seedbox, follow [Hosting on a VPS](/docs/{{version}}/vps) instead.

The network is `host` on purpose: in a bridge network the server only sees an internal
Docker address (172.x) and the TV cannot pair. If you want bridge anyway, set
`YOMI_ADVERTISE_IP` to the server's LAN address and publish port 8098. Give the server a
fixed IP address; see [Why a fixed IP](/docs/{{version}}/network#why-a-fixed-ip).

Updating: `docker compose pull && docker compose up -d`. Logs: `docker compose logs -f`.
