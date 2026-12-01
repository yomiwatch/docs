# Synology

Install Yomi Server on a Synology NAS with *Container Manager* (DSM 7.2 or later).

1. Turn on SSH: *Control Panel → Terminal & SNMP → Enable SSH service*. You can turn it off
   again after the next step.
2. Log in and run `id`:

   ```sh
   ssh <your-user>@<ip-of-the-nas>
   id
   ```

   The output reads like `uid=1026(jan) gid=100(users)`. Note the two numbers (often 1026 and
   100); they let the server read your media.
3. In *File Station*, make the folder `/docker/yomi` (on `volume1` that is
   `/volume1/docker/yomi`).
4. Choose *Container Manager → Project → Create*. Use name `yomi`, path `/volume1/docker/yomi`
   and source *Create docker-compose.yml*.
5. Paste the contents of
   [`deploy/compose.yaml`](https://github.com/yomiwatch/yomi-server/blob/main/deploy/compose.yaml)
   and change it:
   - set the media folder, for example `/volume1/video:/media:ro`;
   - set `PUID` and `PGID` to the numbers from step 2;
   - keep `network_mode: host`;
   - add `YOMI_INSTALL: synology` under `environment`, so the admin screen shows the right update steps;
   - only on models with an Intel processor (most *Plus* models), turn on the `devices` lines
     for `/dev/dri`. Models with an ARM or Realtek processor have no usable graphics: leave
     them off.
6. Finish the wizard. The project starts.
7. Give the NAS a fixed IP address; see
   [Why a fixed IP](/docs/{{version}}/network#why-a-fixed-ip).
8. Open `http://<ip-of-the-nas>:8098/admin/` and continue with
   [First Start](/docs/{{version}}/first-start).

To update: stop the project, choose *Action → Build* (this downloads the new version) and start
it again. See [Updating](/docs/{{version}}/updating#synology).
