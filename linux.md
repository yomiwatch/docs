# Linux Binary

- [Install](#install)
    - [Install by hand](#install-by-hand)
- [Logs and updates](#logs-and-updates)
- [Details](#details)
    - [Media on another disk](#media-on-another-disk)
    - [Transcode folder elsewhere](#transcode-folder-elsewhere)

Run Yomi without Docker, as a system service on Debian, Ubuntu or Raspberry Pi OS (64-bit).
Hardware acceleration has **not been tested** this way; if you want it, use
[Docker Compose](/docs/{{version}}/docker).

<a name="install"></a>
## Install

Run:

```sh
curl -fsSL https://yomi.watch/install.sh | sudo sh
```

This installs the latest version with all the steps of [Install by hand](#install-by-hand) and
starts Yomi. It checks that the download is signed with Yomi's release key, and stops if it is
not. Then open `http://<ip-of-the-server>:8098/admin/` and continue with
[First start](/docs/{{version}}/first-start).

| Option | |
|--------|-|
| `--media-dir DIR` | your media folder; default `/srv/media`, created when missing |
| `--version X.Y.Z` | a specific version instead of the latest |

Put options after `sh -s --`:

```sh
curl -fsSL https://yomi.watch/install.sh | sudo sh -s -- --media-dir /data/media
```

Give the server a fixed IP address; see [Why a fixed IP](/docs/{{version}}/network#why-a-fixed-ip).
Media on another disk? See [Media on another disk](#media-on-another-disk).

<a name="install-by-hand"></a>
### Install by hand

1. Install ffmpeg from Jellyfin's repository (the one your system ships is too old):

   ```sh
   sudo apt-get update && sudo apt-get install -y curl ca-certificates
   . /etc/os-release
   # Jellyfin has a debian and an ubuntu repository. Derivatives (Linux Mint, Pop!_OS, ...)
   # report their own ID and codename, so use the base they name in ID_LIKE.
   case " $ID ${ID_LIKE:-} " in
     *" ubuntu "*) ID=ubuntu VERSION_CODENAME="${UBUNTU_CODENAME:-$VERSION_CODENAME}" ;;
     *" debian "*) ID=debian VERSION_CODENAME="${DEBIAN_CODENAME:-$VERSION_CODENAME}" ;;
   esac
   sudo install -d -m 0755 /etc/apt/keyrings
   sudo curl -fsSL https://repo.jellyfin.org/jellyfin_team.gpg.key -o /etc/apt/keyrings/jellyfin.asc
   printf 'Types: deb\nURIs: https://repo.jellyfin.org/%s\nSuites: %s\nComponents: main\nArchitectures: %s\nSigned-By: /etc/apt/keyrings/jellyfin.asc\n' \
     "$ID" "$VERSION_CODENAME" "$(dpkg --print-architecture)" | sudo tee /etc/apt/sources.list.d/jellyfin.sources
   sudo apt-get update && sudo apt-get install -y jellyfin-ffmpeg7
   ```

   `echo $ID $VERSION_CODENAME` must print `debian` or `ubuntu` and a name such as
   `bookworm` or `noble`. If it does not, your distribution is not supported.
2. Create the `yomi` user the server runs as:

   ```sh
   sudo useradd --system --user-group --home-dir /var/lib/yomi --shell /usr/sbin/nologin yomi
   for g in render video; do getent group "$g" >/dev/null && sudo usermod -aG "$g" yomi; done
   ```

3. Download Yomi from the [releases page](https://github.com/yomiwatch/yomi-server/releases),
   check it and unpack it. Set `v` to the version, and `arch` to `amd64` or `arm64` (run
   `uname -m`: `x86_64` means `amd64`, `aarch64` means `arm64`):

   ```sh
   v=1.2.3 arch=arm64
   curl -fsSLO "https://github.com/yomiwatch/yomi-server/releases/download/v$v/yomi-server_${v}_linux_$arch.tar.gz"
   curl -fsSLO "https://github.com/yomiwatch/yomi-server/releases/download/v$v/SHA256SUMS"
   sha256sum --check --ignore-missing SHA256SUMS
   tar -xzf "yomi-server_${v}_linux_$arch.tar.gz" && cd "yomi-server_${v}_linux_$arch"
   ```

4. Put the files in place:

   ```sh
   sudo install -m 0755 yomi-server /usr/local/bin/
   sudo install -m 0644 yomi-server.service /etc/systemd/system/
   sudo install -D -m 0640 -g yomi yomi.env.example /etc/yomi/yomi.env
   ```

5. Open `/etc/yomi/yomi.env` and set `YOMI_MEDIA_DIR` to your media folder. The default is
   `/srv/media`; create it with `sudo mkdir -p /srv/media` if it does not exist. Do not use
   `/` or `/mnt`: the admin screen can browse everything in the media folder. Media on another
   disk? See [Media on another disk](#media-on-another-disk).
6. Check that the `yomi` user can read the media folder:

   ```sh
   sudo -u yomi ls /srv/media
   ```

7. Start the service:

   ```sh
   sudo systemctl daemon-reload
   sudo systemctl enable --now yomi-server
   ```

8. Open `http://<ip-of-the-server>:8098/admin/` and continue with
   [First start](/docs/{{version}}/first-start).
9. Give the server a fixed IP address; see [Why a fixed IP](/docs/{{version}}/network#why-a-fixed-ip).

<a name="logs-and-updates"></a>
## Logs and updates

To follow the logs:

```sh
journalctl -u yomi-server -f
```

To update, run:

```sh
sudo yomi-server update
```

See [Updating](/docs/{{version}}/updating#linux) for checking first and going back to an older
version.

An update replaces `/etc/systemd/system/yomi-server.service` when the new version ships a
different one. Put your own changes in a drop-in (`sudo systemctl edit yomi-server`), as in
[Transcode folder elsewhere](#transcode-folder-elsewhere): drop-ins are kept.

If this prints the server's normal startup messages, "flag provided but not defined" or nothing
useful, your version is older than this command (press Ctrl-C to stop it). Update once by hand:

1. Do steps 3 and 4 of [Install by hand](#install-by-hand) with the new version, but **skip the last line of
   step 4**: it would overwrite your settings in `/etc/yomi/yomi.env`.
2. Restart Yomi:

   ```sh
   sudo systemctl daemon-reload && sudo systemctl restart yomi-server
   ```

After that, `sudo yomi-server update` works.

<a name="details"></a>
## Details

<a name="media-on-another-disk"></a>
### Media on another disk

All libraries must be inside the media folder; a symlink to another disk does not work.
Instead, mount the other disk's folder inside the media folder, read-only, with a line in
`/etc/fstab`:

```
/mnt/disk2/films  /srv/media/films  none  bind,ro  0 0
```

<a name="transcode-folder-elsewhere"></a>
### Transcode folder elsewhere

Yomi keeps its settings and temporary transcode files in `/var/lib/yomi`. The transcode folder
is emptied every time Yomi starts, so **never point `YOMI_TRANSCODE_DIR` at a folder with
other files in it**.

To put the transcode folder on another disk, for example a faster one:

1. Create the folder for the `yomi` user:

   ```sh
   sudo install -d -m 0700 -o yomi -g yomi /mnt/fast/yomi-transcode
   ```

2. Allow the service to write there. Run this command, add the two lines below and save:

   ```sh
   sudo systemctl edit yomi-server   # add the two lines below, save
   ```

   ```
   [Service]
   ReadWritePaths=/mnt/fast/yomi-transcode
   ```

3. Set `YOMI_TRANSCODE_DIR=/mnt/fast/yomi-transcode` in `/etc/yomi/yomi.env` and restart Yomi
   (`sudo systemctl restart yomi-server`).

A folder under `/home` does not work: the service cannot write there.
