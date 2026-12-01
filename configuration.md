# Configuration

- [Ports and Paths](#ports-and-paths)
- [Environment variables](#environment-variables)
- [TMDB](#tmdb)
- [Metadata language](#metadata-language)
- [Age ratings](#age-ratings)
- [Log](#log)

<a name="ports-and-paths"></a>
## Ports and Paths

| Port | Protocol | Use |
|------|----------|-----|
| 8098 | http, and https for the TVs (per connection) | admin web UI `/admin/` and admin API `/admin/api/v1/...` (only on your home network), TV API `/api/v1/...` and the web version `/web/` (`/` redirects there); open from the start |

| Path in the container | Linux binary (`yomi.env.example`) | Content |
|-----------------------|-----------------------------------|---------|
| `/config`    | `/var/lib/yomi/config`    | database `yomi.db`, server key, certificates, images (with their resized WebP versions) |
| `/media`     | `/srv/media`              | libraries (read-only); library folders must be inside it |
| `/transcode` | `/var/lib/yomi/transcode` | temporary HLS sessions and subtitles; emptied at every start |

<a name="environment-variables"></a>
## Environment variables

| Variable | Default | Meaning |
|----------|---------|---------|
| `PUID` / `PGID` | `99` / `100` | Docker only: user and group the server runs as (the binary runs as the systemd `User=`) |
| `YOMI_ADVERTISE_IP` | automatic | LAN address handed to Yomi Connect (needed with bridge) |
| `YOMI_HOSTING` | `auto` | `auto`: VPS mode when the machine has only a public IPv4 address and `YOMI_ADVERTISE_IP` is not set, otherwise home; `home`: never VPS mode; `public`: always VPS mode (for NAT clouds); cannot be combined with `YOMI_ADVERTISE_IP`; see [Hosting on a VPS](/docs/{{version}}/vps) |
| `YOMI_CUSTOM_URL` | empty | your own https address behind your own proxy |
| `YOMI_ADMIN_HOSTS` | empty | extra hostnames for browsers (the admin screen and the web version), such as your own name for the admin screen behind a proxy at home or a Tailscale `ts.net` address, separated by commas; see [Custom URL](/docs/{{version}}/custom-url) |
| `YOMI_TRUSTED_PROXIES` | empty | reverse proxies (addresses or networks such as `172.18.0.0/16`, separated by commas) whose `X-Forwarded-For` counts; see [Behind a reverse proxy](/docs/{{version}}/reverse-proxy) |
| `YOMI_PORT` | `8098` | the one port (admin screen, web version, TV API) |
| `YOMI_MAX_TRANSCODES` | `2` | concurrent video transcodes (a value set in the admin UI wins) |
| `YOMI_TMDB_KEY` | empty | fallback TMDB key (normally built in at build time) |
| `YOMI_CONFIG_DIR` / `YOMI_MEDIA_DIR` / `YOMI_TRANSCODE_DIR` | `/config` / `/media` / `/transcode` | paths |
| `YOMI_FFMPEG` / `YOMI_FFPROBE` | `ffmpeg` / `ffprobe` | programs |
| `YOMI_CONNECT_URL` | `https://connect.yomi.watch` | address of the pairing service; must be https (http only for `localhost`) |
| `YOMI_ACME_STAGING` | empty | `1` = test certificates from Let's Encrypt (staging). Not in VPS mode: Yomi Connect only accepts a real certificate, so the setup link never appears |

<a name="tmdb"></a>
## TMDB

The server uses the own key from the settings (`tmdbKey` via `PUT /admin/api/v1/settings`).
If there is none, the key from Yomi Connect, and otherwise the built-in one. Without a key
files are still scanned and can be watched, but without titles, overviews and images from
TMDB. Metadata comes in the metadata language, see [Metadata language](/docs/{{version}}/configuration#metadata-language).
Movies and series also get an age rating, see [Age ratings](/docs/{{version}}/configuration#age-ratings).
Ratings that are missing are looked up again after each scan (up to 2000 per scan, so a
library upgraded from an earlier version fills in after the first scan). An
administrator can set a rating by hand (`PUT /admin/api/v1/items/{id}/rating`); that
one always wins over TMDB's. Seasons and episodes use the rating of their series.
A profile with an age limit (`maxAge`) only sees titles whose rating is known and at most
that limit, on every TV route: home, overviews, search, favourites, detail and up next
leave other titles out (a direct id answers `404 item_not_found`, also for favourites and
progress), `POST /play` answers `403 age_restricted` and their subtitles `404
subtitle_not_found`. Favourites and progress from before the limit stay stored but hidden.
Changing a profile's limit or a title's rating stops running playback that is no longer
allowed. Profiles without a limit see everything.
This product uses the TMDB API but is not endorsed or certified by TMDB.

<a name="metadata-language"></a>
## Metadata language

The **metadata language** (`metadataLanguage` in the settings, *Settings → General* in the
admin screen) is the language of the titles, overviews, season and episode names and
logos from TMDB, and of the manual TMDB search (*Match manually*). It is separate from the
language of the admin screen, which each browser keeps for itself (*Settings → Language*). It is a TMDB language code: an ISO 639-1
language and an ISO 3166-1 country, such as `nl-NL`, `en-US`, `de-DE`, `fr-FR` or
`pt-BR`; the admin screen offers a list of common ones. At the first start the setup
page suggests one from the browser's languages (`metadataLanguage` in `POST /setup`;
without it Dutch → `nl-NL`, otherwise `en-US`); servers set up before the setting
keep `nl-NL` (stored on upgrade). Without a stored language `en-US` applies.

English (`en-US`) is the fallback: a title, overview, or season or episode name that TMDB
does not have in the chosen language is taken from `en-US` (no second request when the
language is `en-US`). A logo is picked in the chosen language, else in English, else
one without text (language-neutral). Posters are the ones TMDB gives for the chosen
language. Sort titles skip a leading article of the chosen language (Dutch, English,
German, French, Spanish, Italian and Portuguese; English ones always), so *Das Boot* sorts
under B.

Changing the metadata language fetches the title, overview, poster and logo of every
matched movie and series again in the background, with the names and overviews of their
matched seasons and episodes (shown as `metadataRefetch` in `GET /status`; a second change
stops the first round and starts over). An image whose TMDB source did not change is kept
rather than downloaded again (the server stores each image's source since schema version
8; images from before that are downloaded once more). The round handles one title at a
time, so *Match manually* and the matching after a scan never wait for the whole round. It never changes which TMDB title an item is
matched to, and leaves age ratings (also those set by hand), years, backdrops, stills and
season posters alone. A lookup that fails (TMDB unreachable, server error, timeout, also
of one season) keeps the old text; a title TMDB no longer knows stays as it is. As with
age ratings the server remembers how far the round got and which titles failed (setting
`metadata_refetch`, `{language, after, failed}`), so a round cut off by a restart or a
missing or rejected TMDB key continues where it stopped, and only the failed titles are
tried again (at most 100 are remembered; a round that reaches that stops and continues
later): at startup, after the next TMDB matching (scan) and when a TMDB key is set.

<a name="age-ratings"></a>
## Age ratings

The server has one **rating country** (`ratingCountry` in the settings). It decides whose
certifications are taken from TMDB and which labels the admin screen shows. At the first
start the setup page suggests one from the browser's languages (`ratingCountry` in `POST
/setup`; without it Dutch → `NL`, otherwise `US`); servers set up before rating countries
keep `NL` (stored on upgrade). Without a stored country `US` applies. Every system maps
its labels to an age, and titles and profiles store that age, so stored ratings and limits
stay valid when the country changes.
`GET /admin/api/v1/rating-systems` lists the systems:

| Country | System | Labels → age |
|---------|--------|--------------|
| `NL` | Kijkwijzer | AL 0, 6, 9, 12, 14, 16, 18 |
| `US` | MPA / TV Parental Guidelines | G / TV-Y / TV-G 0, TV-Y7 7, PG / TV-PG 10, PG-13 13, TV-14 14, R / TV-MA 17, NC-17 18 |
| `GB` | BBFC | U 0, PG 8, 12A / 12 12, 15 15, 18 18 (R18 → 18) |
| `DE` | FSK | FSK 0, FSK 6, FSK 12, FSK 16, FSK 18 |
| `FR` | CNC / CSA | TP 0 (TMDB's `U`), 10, 12, 16, 18 (also `-10` … `-18`) |
| `BE` | Kijkwijzer | AL 0 (also KT, EA and TMDB's `KT/EA`), 6, 9, 12, 14, 16 (also KNT, ENA and `KNT/ENA`), 18 |

A movie gets the certification of the rating country (of the theatrical release if it
has one, else any other), a series that country's content rating. When TMDB has none for
the country, the US one is used, converted to the country's system by taking the lowest
label at or above its age (the stricter choice; for example PG-13 (13) becomes 14 in the
Netherlands and R (17) becomes 18). Without either the title stays unrated.

The valid stored ages are the union of all systems: ratings `0`, `6`, `7`, `8`, `9`, `10`,
`12`, `13`, `14`, `15`, `16`, `17`, `18`; profile limits the same without `0` and `18`.
A stored age without an exact label in the current system (after a change of country)
is shown with the nearest lower label.

Changing the rating country looks up the TMDB rating of every matched movie and series
again in the background (shown as `ratingRefetch` in `GET /status`; a second change stops
the first round and starts over). A title for which TMDB answers without a usable
certification for the new country becomes unrated until a later lookup finds one; a
lookup that fails (TMDB unreachable, server error, timeout) keeps the old rating and is
retried. Ratings set by hand stay, and so do the profiles' limits. Playback that is no
longer allowed afterwards stops. The server remembers how far the round got and which
lookups failed (setting `rating_refetch`, `{country, after, failed}`), so a round cut off
by a restart or a missing or rejected TMDB key continues where it stopped, and only the
failed lookups are tried again (at most 100 are remembered; a round that reaches that
stops and continues later): at startup, after the next TMDB matching (scan) and when a
TMDB key is set. The round handles one title at a time.

<a name="log"></a>
## Log

The log consists of JSON lines (`log/slog`) on stderr: `docker logs yomi-server`. Tokens,
keys, PINs and passwords are never logged. Paths under `/api/v1/stream/` (playlists,
segments and subtitles) contain a session key and are redacted. The container has a health check
(`yomi-server -healthcheck`) on the port.

A request (admin or TV API) that takes longer than 500 ms is logged as `"msg":"slow
request"` with its `route` (e.g. `GET /admin/api/v1/status`), `path`, `status` and `ms`;
streams, subtitles and images are left out. Routes that are slow by design (setup, sign-in,
password changes, `POST /hardware/test`, starting playback, selecting a
profile) are only logged beyond 10 s. `docker logs yomi-server 2>&1 | grep "slow request"`
shows which page is slow.

The database (`/config/yomi.db`) runs in WAL mode with one writer connection (migrations,
scans, enrichment, every change) and four read-only connections for the admin pages, the
TV catalogue and token checks. The "last seen" times of sign-ins and TVs are written in the
background, so a page that only reads does not wait behind a scan that is writing (signing
out an expired session and every change still go through the writer). It uses
`synchronous=NORMAL`: a commit does not wait for the disk, which matters on Unraid's array;
the trade-off is that a power cut can lose the last few seconds of changes, never the
database itself.
