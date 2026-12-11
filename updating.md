# Updating

- [Update your install](#update-your-install)
    - [Unraid](#unraid)
    - [Docker Compose](#docker-compose)
    - [Synology](#synology)
    - [Linux](#linux)
- [Automatic updates](#automatic-updates)
- [Restoring a backup](#restoring-a-backup)
- [Your server is too old](#your-server-is-too-old)
- [Turning off the update check](#turning-off-the-update-check)

How to update Yomi, and what to do if you want to go back. When a newer version exists, the
admin screen shows a banner with the same steps as below.

<a name="update-your-install"></a>
## Update your install

Your settings and library stay as they are. Before every database change Yomi makes a backup,
see [Restoring a backup](#restoring-a-backup).

<a name="unraid"></a>
### Unraid

Open the *Docker* tab in Unraid, click *Check for updates*, then *Apply update* for Yomi.

<a name="docker-compose"></a>
### Docker Compose

Run this in the folder with `compose.yaml`:

```sh
docker compose pull && docker compose up -d
```

<a name="synology"></a>
### Synology

Stop the project in *Container Manager* (*Project*, select Yomi), choose *Action → Build* (this
downloads the new version) and start it again.

<a name="linux"></a>
### Linux

```sh
sudo yomi-server update
```

This downloads the new version, checks it, replaces the program and restarts Yomi. If the new
version does not start, the old one is put back.

If this prints the server's normal startup messages, "flag provided but not defined" or nothing
useful, your Yomi is older than this command (press Ctrl-C to stop it). Update once by hand, as
described under [Logs and updates](/docs/{{version}}/linux#logs-and-updates); after that the
command works.

To only see whether a newer version exists, run `sudo yomi-server update --check`. It ends with
exit code 0 when there is one, so you can use it in a script.

To go back to an older version:

```sh
sudo yomi-server update --version <older>
```

If the database is already newer than that version, the command stops and names the backup that
fits. To install that version and restore the backup, run:

```sh
sudo yomi-server update --version <older> --restore-backup
```

You type `yes` to confirm first; add `--yes` to skip that question, for example in a script.
Changes since the upgrade are lost.

<a name="automatic-updates"></a>
## Automatic updates

If you would rather not update by hand, use a tool that does it for you: the *Auto Update
Applications* plugin on Unraid, or Watchtower with Docker. This is safe enough, because Yomi
makes a backup of the database before every migration.

<a name="restoring-a-backup"></a>
## Restoring a backup

Before every database migration Yomi writes `backups/yomi-v<old schema>-<time>.db` in the config
folder and keeps the newest 3. You need one when you go back to an older version: it refuses to
start on a database that a newer version has changed.

1. Stop Yomi.
2. Copy the backup the error message names over `yomi.db` in the config folder.
3. Delete `yomi.db-wal` and `yomi.db-shm` there, if they exist.
4. Start the older version.

Changes since the upgrade are lost.

<a name="your-server-is-too-old"></a>
## Your server is too old

The TV app is always the newest version, and keeps working with every Yomi server of the last 12
months. If yours is older, the TV shows "Your Yomi server is too old for this TV app. Ask the
owner to update Yomi." Update Yomi as above.

Months before this happens, the TV shows a notice that Yomi needs an update before a certain
date, and the admin screen shows a line saying from which date the TV app or Yomi Connect needs a
newer Yomi.

If the admin screen says "Yomi Connect needs a newer Yomi", update Yomi as above.

<a name="turning-off-the-update-check"></a>
## Turning off the update check

Once a day Yomi asks yomi.watch for the newest version. Nothing about you or your library is
sent. To stop it, turn off *Check for updates* in *Settings → General*.
