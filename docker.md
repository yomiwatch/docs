# Docker Compose

Install Yomi Server with Docker Compose on any Linux server: a regular PC or server, or a
Raspberry Pi 4/5 with a 64-bit OS (see [Raspberry Pi](/docs/{{version}}/raspberry-pi)).

1. Make a folder for Yomi and download the compose file into it:

   ```sh
   mkdir -p ~/yomi && cd ~/yomi
   curl -fsSLO https://raw.githubusercontent.com/yomiwatch/yomi-server/main/deploy/compose.yaml
   ```

2. Open `compose.yaml` in an editor and replace `/path/to/media` with your media folder. Yomi
   only reads it (`:ro`); keep that unless you want subtitles saved next to your videos, see
   [Making the media folder writable](/docs/{{version}}/subtitles#writable-docker). For more
   folders, see the example in the file.
3. Set `PUID` and `PGID` to the numbers that `id` prints for a user that can read your media.
4. For graphics hardware, turn on the lines in the file:
   - Intel or AMD: the `devices` lines (`/dev/dri`).
   - NVIDIA: the `runtime`, `NVIDIA_VISIBLE_DEVICES` and `NVIDIA_DRIVER_CAPABILITIES` lines.
     Keep `NVIDIA_DRIVER_CAPABILITIES: all`, or everything is converted on the CPU.
5. Start it:

   ```sh
   docker compose up -d
   ```

   This creates `config/` and `transcode/` next to the file. `transcode/` is emptied at every
   start, so use it only for Yomi.
6. Give the server a fixed IP address; see
   [Why a fixed IP](/docs/{{version}}/network#why-a-fixed-ip).
7. Open `http://<ip-of-the-server>:8098/admin/` and continue with
   [First Start](/docs/{{version}}/first-start). On a VPS or seedbox, follow
   [Hosting on a VPS](/docs/{{version}}/vps) instead.

Keep the network on `host`: in a bridge network the TV cannot pair. If you want bridge anyway,
set `YOMI_ADVERTISE_IP` to the server's home network address and publish port 8098.

To update:

```sh
docker compose pull && docker compose up -d
```

See [Updating](/docs/{{version}}/updating).

To see the log:

```sh
docker compose logs -f
```
