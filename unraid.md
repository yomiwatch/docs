# Unraid

1. Put `unraid/yomi-server.xml` in `/boot/config/plugins/dockerMan/templates-user/` on your
   Unraid server (or add the template URL in Community Applications) and choose
   *Docker → Add Container → yomi-server*.
2. **Network type: Host** (the template's default). In a bridge network the server only
   sees an internal Docker address (172.x) and hands that to the pairing service, and the
   TV cannot reach that address. If you want bridge anyway, set `YOMI_ADVERTISE_IP` to the
   IP address of your Unraid server (e.g. `192.168.1.10`). The server warns in the log if
   it would hand out a bridge address or finds no usable address.
3. Paths:
   - `/mnt/user/appdata/yomi-server` → `/config`
   - your media folder (e.g. `/mnt/user/media`) → `/media`, **read-only**
   - `/mnt/user/appdata/yomi-transcode` → `/transcode` (on the cache or the array).
     This is a **sibling** of the config folder, not a folder inside it, so that a backup
     of `/mnt/user/appdata/yomi-server` and owner changes on the config folder (the
     container's own fix at startup, or a manual `chown -R`) never have to walk through
     gigabytes of live HLS segments. A backup tool that copies all of
     `/mnt/user/appdata` (such as the *Appdata Backup* plugin) still sees this folder:
     **exclude `/mnt/user/appdata/yomi-transcode` from your backups**; it only holds
     temporary files. Do not use `/tmp`: on Unraid that is in RAM, and an HLS session
     keeps all its segments until it stops; when remuxing the folder grows to the size of
     the whole film (tens of GB for a 4K remux). ffmpeg reads at most 2× realtime, and with
     less than 2 GiB free no new session starts (`507`); below 1 GiB the server stops the
     newest running session (one every 10 s) until there is room again. This folder is
     emptied at every start, so use a folder that is only for Yomi.
4. Hardware acceleration: keep the *GPU (/dev/dri)* device for Intel or AMD (without a GPU
   you can remove it); see [Hardware acceleration](/docs/{{version}}/hardware-acceleration).
5. Start the container. The container starts as root, sets the owner of `/config` and
   `/transcode` to `PUID:PGID` (default `99:100`, nobody:users, as usual on Unraid) and
   then starts the server as that user. That is needed because Docker creates a missing
   host folder as root. `/config` is only re-owned recursively the first time (or after a
   different `PUID`); `/transcode` only at its top level.

Give the Unraid server a fixed IP address; see [Why a fixed IP](/docs/{{version}}/network#why-a-fixed-ip).
