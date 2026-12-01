# Synology

With *Container Manager* (DSM 7.2 or later) and the same compose file.

1. Find your user's numbers. SSH is off on a new NAS: turn it on in *Control Panel → Terminal &
   SNMP → Enable SSH service* (you can turn it off again after this step). Log in with
   `ssh <your-user>@<ip-of-the-nas>` and run `id`. The output reads like
   `uid=1026(jan) gid=100(users)`. Use these as `PUID` and `PGID`, so the server can read
   your media (often uid 1026 and gid 100).
2. In *File Station*, make the folder `/docker/yomi` (on `volume1` that is
   `/volume1/docker/yomi`).
3. *Container Manager → Project → Create*: name `yomi`, path `/volume1/docker/yomi`, source
   *Create docker-compose.yml*, and paste [`deploy/compose.yaml`](https://github.com/yomiwatch/yomi-server/blob/main/deploy/compose.yaml). Then:
   - set the media folder, for example `/volume1/video:/media:ro`;
   - set `PUID` and `PGID` from step 1;
   - keep `network_mode: host`;
   - only on models with an Intel processor (most *Plus* models), enable the `devices` lines
     for `/dev/dri`. Models with an ARM or Realtek processor have no usable GPU: leave them
     off.
4. Finish the wizard; the project starts. Open `http://<ip-of-the-nas>:8098/admin/` and
   continue with [First start](/docs/{{version}}/first-start).

Give the NAS a fixed IP address; see [Why a fixed IP](/docs/{{version}}/network#why-a-fixed-ip). Updating: stop the
project, *Action → Build* (pulls the new image), start it again.
