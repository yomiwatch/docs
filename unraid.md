# Unraid

Install Yomi Server on Unraid with the Docker template. Unraid is the main platform for Yomi.

1. Put `unraid/yomi-server.xml` in `/boot/config/plugins/dockerMan/templates-user/` on your
   Unraid server (or add the template URL in Community Applications).
2. Choose *Docker → Add Container → yomi-server*.
3. Keep **Network type: Host** (the default). In a bridge network the TV cannot reach the
   server. If you want bridge anyway, set `YOMI_ADVERTISE_IP` to the IP address of your Unraid
   server (e.g. `192.168.1.10`).
4. Set the paths:
   - `/mnt/user/appdata/yomi-server` → `/config`
   - your media folder (e.g. `/mnt/user/media`) → `/media`, **read-only**
   - `/mnt/user/appdata/yomi-transcode` → `/transcode`
5. For Intel or AMD graphics, keep the *GPU (/dev/dri)* device. Without a GPU you can remove
   it. See [Hardware acceleration](/docs/{{version}}/hardware-acceleration).
6. Start the container.
7. Give the Unraid server a fixed IP address; see
   [Why a fixed IP](/docs/{{version}}/network#why-a-fixed-ip).
8. Open `http://<server-ip>:8098/admin/` and continue with
   [First Start](/docs/{{version}}/first-start).

About the transcode folder:

- **Exclude `/mnt/user/appdata/yomi-transcode` from your backups** (for example in the
  *Appdata Backup* plugin). It only holds temporary video files.
- Use a folder that is only for Yomi: it is emptied at every start.
- Do not use `/tmp`. On Unraid that is in memory, and while you watch, this folder can grow
  to the size of the whole film (tens of GB for 4K).
- Keep at least 2 GB free there. With less, new playback does not start.

To update, see [Updating](/docs/{{version}}/updating#unraid).

The container runs the server as user `99:100` (nobody:users, as usual on Unraid). Change
`PUID` and `PGID` if your media needs another user.
