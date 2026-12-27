# Configuration

- [Ports and Paths](#ports-and-paths)
- [Environment variables](#environment-variables)
- [TMDB](#tmdb)
- [Metadata language](#metadata-language)
- [Subtitles](#subtitles)
- [Age ratings](#age-ratings)
- [Log](#log)
- [Check for updates](#check-for-updates)

A reference of Yomi's port, folders, environment variables and a few settings. Look here when
you want to change something the admin screen does not cover, or want to know what a setting does.

<a name="ports-and-paths"></a>
## Ports and Paths

| Port | Use |
|------|-----|
| 8098 | The only port: the admin screen (home network only), the web version and the TV app. |

| Path in the container | Linux install | Content |
|-----------------------|---------------|---------|
| `/config`    | `/var/lib/yomi/config`    | The database, server key, certificates and images. |
| `/media`     | `/srv/media`              | Your media, read-only by default; every library folder must be inside it. For subtitles next to your videos it must be writable, see [Subtitles](/docs/{{version}}/subtitles#where-the-files-go). |
| `/transcode` | `/var/lib/yomi/transcode` | Temporary video files, emptied at every start: use a folder only for Yomi and leave it out of backups. |

<a name="environment-variables"></a>
## Environment variables

| Variable | Default | Meaning |
|----------|---------|---------|
| `PUID` / `PGID` | `99` / `100` | Docker only: the user and group the server runs as. |
| `YOMI_ADVERTISE_IP` | automatic | The server's home network address; needed with bridge networking. |
| `YOMI_HOSTING` | `auto` | `home` or `public` forces home or VPS mode; `auto` chooses, see [Hosting on a VPS](/docs/{{version}}/vps). |
| `YOMI_CUSTOM_URL` | empty | Your own https address behind your own proxy, see [Custom URL](/docs/{{version}}/custom-url). |
| `YOMI_ADMIN_HOSTS` | empty | Extra names browsers use for the server, separated by commas, see [Custom URL](/docs/{{version}}/custom-url). |
| `YOMI_TRUSTED_PROXIES` | empty | Your reverse proxy's addresses, see [Behind a reverse proxy](/docs/{{version}}/reverse-proxy). |
| `YOMI_PORT` | `8098` | The one port Yomi listens on. |
| `YOMI_MAX_TRANSCODES` | `2` | How many videos may be converted at once; the admin screen setting wins. |
| `YOMI_TMDB_KEY` | empty | A spare TMDB key; normally not needed. |
| `YOMI_CONFIG_DIR` / `YOMI_MEDIA_DIR` / `YOMI_TRANSCODE_DIR` | `/config` / `/media` / `/transcode` | The three folders above. |
| `YOMI_FFMPEG` / `YOMI_FFPROBE` | `ffmpeg` / `ffprobe` | The video programs Yomi uses. |
| `YOMI_CONNECT_URL` | `https://connect.yomi.watch` | The pairing service's address; must be https. |
| `YOMI_INSTALL` | automatic | `unraid`, `docker`, `synology` or `linux`: how Yomi was installed, so the update steps in the admin screen fit. The template, image and service file set it; normally leave it. |
| `YOMI_UPDATE_URL` | `https://yomi.watch/versions.json` | Where Yomi looks for the newest version. Only for testing. |
| `YOMI_ACME_STAGING` | empty | `1` uses Let's Encrypt test certificates; does not work on a VPS. |
| `YOMI_LOG_LEVEL` | `info` | `debug` logs more detail, for example the cost of every file a background task handles; `warn` or `error` logs less. |

<a name="tmdb"></a>
## TMDB

Yomi gets titles, descriptions, images and age ratings from TMDB. You can enter your own TMDB
key under *Settings → Providers → TMDB → Set up*, field *Own API key*, but you normally do not
need one; *Settings → Metadata* shows which key is used. Without any key your files still play,
just without titles, descriptions and images from TMDB.

- Missing age ratings are looked up again after every scan.
- An episode TMDB has no image for gets a frame from its own video, taken in the background
  after a scan. An image that appears on TMDB later replaces it.
- You can set a title's *Age rating* yourself. Yours always wins over TMDB's.
- Seasons and episodes use the rating of their series.
- See [Households and Age Limits](/docs/{{version}}/households) for what a profile with an age
  limit sees.

This product uses the TMDB API but is not endorsed or certified by TMDB.

<a name="metadata-language"></a>
## Metadata language

*Language of titles and descriptions* in *Settings → General* sets the language of titles,
descriptions, episode names, posters and logos from TMDB. The setup page suggests one from your
browser. It is separate from the language of the admin screen itself.

- Anything TMDB does not have in your language is shown in English.
- Changing the language fetches all titles and descriptions again in the background. The
  *Overview* page shows this while it runs.
- It does not change which movie or series a file is matched to, and keeps age ratings.
- If the round is interrupted (a restart, no TMDB key), it continues later where it stopped.

<a name="subtitles"></a>
## Subtitles

*Settings → Subtitles* sets up downloading and checking of subtitles. OpenSubtitles is on by
default and needs no key of your own; its account is under *Settings → Providers*. Downloaded subtitles go next to your videos when the
media folder is writable, otherwise to `/config`. Keeping `/media` read-only keeps working. See
[Subtitles](/docs/{{version}}/subtitles).

<a name="age-ratings"></a>
## Age ratings

*Age ratings* in *Settings → General* chooses whose ratings Yomi uses. The setup page suggests
a country from your browser.

| Country | System | Labels → age |
|---------|--------|--------------|
| `NL` | Kijkwijzer | AL 0, 6, 9, 12, 14, 16, 18 |
| `US` | MPA / TV Parental Guidelines | G / TV-Y / TV-G 0, TV-Y7 7, PG / TV-PG 10, PG-13 13, TV-14 14, R / TV-MA 17, NC-17 18 |
| `GB` | BBFC | U 0, PG 8, 12A / 12 12, 15 15, 18 18 (R18 → 18) |
| `DE` | FSK | FSK 0, FSK 6, FSK 12, FSK 16, FSK 18 |
| `FR` | CNC / CSA | TP 0, 10, 12, 16, 18 |
| `BE` | Kijkwijzer | AL 0 (also KT, EA), 6, 9, 12, 14, 16 (also KNT, ENA), 18 |

- When TMDB has no rating for your country, Yomi uses the US rating and rounds it up to the
  next label in your system (stricter). Without either, the title stays unrated.
- Changing the country fetches all ratings again in the background. A title TMDB has no rating
  for in the new country becomes unrated, and is hidden from profiles with an age limit.
- Ratings you set yourself and profile age limits stay the same.
- Playback that is no longer allowed after a change stops.

<a name="log"></a>
## Log

Show the log with:

```sh
docker logs yomi-server
```

Yomi also keeps the log in the `logs` folder of its data folder (`/config/logs`), one file per
day: `yomi-2026-12-16.log`. Today's file and those of the 7 days before it are kept; older ones
are removed. These files stay after an update or a new container, when `docker logs` starts
empty.

| Install | Folder |
|---|---|
| Docker | `logs` in the folder mapped to `/config` (Unraid: `/mnt/user/appdata/yomi/logs`) |
| Linux | `logs` in the data folder (`YOMI_CONFIG_DIR`) |

Passwords, PINs, keys and tokens are never written to the log. A page that loads slowly (over
half a second) is logged as `slow request`. To see which:

```sh
docker logs yomi-server 2>&1 | grep "slow request"
```

The background tasks (text in the picture, segments, subtitles, episode stills, resized images and
the faces in backdrops) log what they cost:

| Field | Meaning |
|---|---|
| `ms` | How long their ffmpeg runs took |
| `cpuMs` | The processor time they used; `cpuMs` divided by `ms` is about the number of busy cores |

A single file that took 10 minutes of processor time or more gets a line of its own with its path;
with `YOMI_LOG_LEVEL=debug` every file of text in the picture, segments and subtitles does.
To see them:

```sh
docker logs yomi-server 2>&1 | grep cpuMs
```

A power cut can lose the last few seconds of changes, but never the database itself.

<a name="check-for-updates"></a>
## Check for updates

*Check for updates* in *Settings → General* is on by default. Once a day Yomi asks yomi.watch for the newest
version and shows a banner in the admin screen when there is one. Nothing about you or your
library is sent. Turn it off to stop the check. See [Updating](/docs/{{version}}/updating).
