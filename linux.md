# Linux Binary

Without Docker, as a systemd service, on Debian, Ubuntu or Raspberry Pi OS (64-bit), on amd64 or
arm64. Each [release](https://github.com/yomiwatch/yomi-server/releases) has a tarball per
architecture with the binary (admin screen and web version included), `yomi-server.service` and
`yomi.env.example`. Hardware acceleration with the binary has **not been tested**; for
VAAPI/QSV, [Docker Compose](/docs/{{version}}/docker) is the tested route.

1. Install ffmpeg (≥ 6.1) from Jellyfin's repository: `jellyfin-ffmpeg7`, the same one as in
   the Docker image. Debian and Raspberry Pi OS ship an older ffmpeg.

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

   Raspberry Pi OS reports `ID=debian`, so it uses the Debian repository. Check that
   `echo $ID $VERSION_CODENAME` prints `debian` or `ubuntu` and a codename such as
   `bookworm` or `noble`; otherwise your distribution is not supported by this route.
2. Create the user the server runs as. The groups `render` and `video` (where they exist) give
   access to the GPU:

   ```sh
   sudo useradd --system --user-group --home-dir /var/lib/yomi --shell /usr/sbin/nologin yomi
   for g in render video; do getent group "$g" >/dev/null && sudo usermod -aG "$g" yomi; done
   ```

3. Download the tarball for your architecture (`uname -m`: `x86_64` is `amd64`, `aarch64` is
   `arm64`) and its checksum, check it and unpack it. For example for version `1.2.3` on arm64:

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

5. Edit `/etc/yomi/yomi.env`. Set `YOMI_MEDIA_DIR` to your media folder (default `/srv/media`;
   make it with `sudo mkdir -p /srv/media` if it does not exist yet); the `yomi` user must be
   able to read it (`sudo -u yomi ls /srv/media` shows whether it can). Libraries must be inside this folder, also after
   symlinks are followed, so a symlink to another disk does not work. Attach other disks
   there as a bind mount in `/etc/fstab` instead:

   ```
   /mnt/disk2/films  /srv/media/films  none  bind,ro  0 0
   ```

   Do not use `/` or `/mnt` as the media folder: the admin screen can browse everything under
   it. Config and transcode files go to `/var/lib/yomi` (systemd creates it); the transcode
   folder is emptied at every start, so never point `YOMI_TRANSCODE_DIR` at a folder with
   anything else in it. The service may only write in `/var/lib/yomi`. For a transcode
   folder elsewhere (a faster disk, say `/mnt/fast/yomi-transcode`), make it, give it to the
   `yomi` user and allow it with a drop-in:

   ```sh
   sudo install -d -m 0700 -o yomi -g yomi /mnt/fast/yomi-transcode
   sudo systemctl edit yomi-server   # add the two lines below, save
   ```

   ```
   [Service]
   ReadWritePaths=/mnt/fast/yomi-transcode
   ```

   Under `/home` this does not work (the service sees `/home` read-only).
6. Start the service and open `http://<ip-of-the-server>:8098/admin/` (then
   [First start](/docs/{{version}}/first-start)):

   ```sh
   sudo systemctl daemon-reload
   sudo systemctl enable --now yomi-server
   ```

Logs: `journalctl -u yomi-server -f`. Updating: download the new tarball (step 3), then
`sudo install -m 0755 yomi-server /usr/local/bin/ && sudo systemctl restart yomi-server`; also
copy `yomi-server.service` again when the release notes say it changed. Give the server a fixed
IP address; see [Why a fixed IP](/docs/{{version}}/network#why-a-fixed-ip).
