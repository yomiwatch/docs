# Subtitles

- [What Yomi does](#what-yomi-does)
- [Set it up](#set-it-up)
- [Where the files go](#where-the-files-go)
- [Making the media folder writable](#making-the-media-folder-writable)
- [In the admin screen](#in-the-admin-screen)
- [Using Yomi next to Bazarr](#using-yomi-next-to-bazarr)
- [When a video is replaced](#when-a-video-is-replaced)
- [Limits](#limits)

Yomi can find subtitles for you and make sure they run in sync with your video. This page
explains what it does, how to turn it on and what you see in the admin screen. Which subtitle plays is set per profile: see
[Audio and subtitle language](/docs/{{version}}/households#audio-and-subtitle-language).

<a name="what-yomi-does"></a>
## What Yomi does

- It searches [OpenSubtitles](https://www.opensubtitles.com) for the languages you choose, for
  every movie and episode that has no good subtitle in that language yet.
- It checks every subtitle against the video: the ones it downloads, and also the ones that are
  already there, for example from Bazarr. For this it compares the timing with a text subtitle
  inside the video file, which is in sync with that file by definition.
- It fixes timing that is wrong: a subtitle that is early or late, that slowly drifts, or that
  jumps somewhere in the middle of the film.
- It never changes a file it did not write. When a subtitle you already have needs fixing, Yomi
  makes a corrected copy and shows that on your TV instead. The original stays as it is.
- When a subtitle cannot be fixed, Yomi tries the next one from OpenSubtitles.
- Newest titles come first, and a title that finds nothing is tried again after a week, so one
  hopeless film does not use up your daily downloads.

Subtitles that are inside the video file are assumed to be right and are not checked.

<a name="not-checked"></a>
### Not checked

Some subtitles cannot be checked, for example because the video has no text subtitle to compare
with. Yomi still offers such a subtitle, but your TV shows **Not checked** under its language, so
you know the timing may be off. A subtitle that is out of sync and could not be fixed gets the
same label, and is only offered while there is nothing better in that language.

<a name="set-it-up"></a>
## Set it up

Subtitles stay off until you save an OpenSubtitles API key.

1. Make a free account at [opensubtitles.com](https://www.opensubtitles.com).
2. Create an API key in your account on their website (look for "API consumers" or "API keys").
3. In the admin screen, open *Settings → Subtitles (OpenSubtitles)* and fill in:
   - *OpenSubtitles API key*: the key from step 2.
   - *Username* and *Password*: your OpenSubtitles account. Without logging in, you get only a few
     downloads a day.
4. Choose *Save*, then *Test*. The test uses the saved key and login, so save first. It says
   "Logged in" and how many downloads you have left today.
5. Under *Languages*, add the languages you want. By default this is the language of your
   [titles and descriptions](/docs/{{version}}/configuration#metadata-language). You can choose up
   to 6. Without languages nothing is downloaded.
6. Under *Search at*, choose when Yomi searches. The default is 03:00 and 15:00, in the time of
   the server. You can set up to 6 times.

To remove your key or password, use *Remove key* or *Remove password*. They are stored like your
TMDB key and are never shown again.

<a name="daily-limit"></a>
### The daily download limit

OpenSubtitles limits downloads per day, depending on your account. Roughly: a few without
logging in, about 20 with a free account, and about 1000 with a VIP account. Yomi reads the real
number from OpenSubtitles. Settings shows *Downloaded today*, the *Next search*, and
*Searching now…* while a search runs.

When the limit is reached, Yomi stops and continues at the next search time. Searching does not
cost downloads. A search run stops after 2 hours and the next run carries on.

<a name="where-the-files-go"></a>
## Where the files go

- **Media folder writable:** the subtitle is saved next to the video, as `Name.<language>.srt`
  (for example `Film (2020).nl.srt`). Other players find it too.
- **Media folder read-only:** the subtitle is saved in Yomi's `/config` folder instead. It works
  the same on your TV. The admin screen says "in the data folder (the media folder is
  read-only)".
- **A file with that name is already there** and Yomi did not write it: the new subtitle goes to
  the config folder, so your file is never overwritten.
- Corrected copies of subtitles from other programs always go to the config folder, so other
  players do not see two subtitles in one language.

Read-only keeps working and stays the advice if you do not need subtitles next to your videos.
Only make the folder writable if you want the files in your media folder.

<a name="making-the-media-folder-writable"></a>
## Making the media folder writable

Yomi only needs this to write next to your videos. The user Yomi runs as must be allowed to write
to the files and folders too (`PUID` and `PGID` in Docker).

<a name="writable-docker"></a>
### Docker Compose

In `compose.yaml`, remove `:ro` from the media line:

```yaml
- /path/to/media:/media
```

Do the same for every extra folder. Then run `docker compose up -d`.

<a name="writable-unraid"></a>
### Unraid

Open the container, choose *Edit* and change the access mode of the *Media* path from *Read
Only* to *Read/Write*. Choose *Apply*.

<a name="writable-linux"></a>
### Linux binary

The service file protects the whole system against writing. Allow your media folder with a
drop-in:

```sh
sudo systemctl edit yomi-server
```

Add:

```ini
[Service]
ReadWritePaths=/srv/media
```

Use your own media folder. Save, then run `sudo systemctl restart yomi-server`. Make sure the
`yomi` user may write there.

<a name="in-the-admin-screen"></a>
## In the admin screen

See [Media browser](/docs/{{version}}/media-browser) for the *Movies* and *Series* pages. With
subtitles on, you also get:

- **Subtitle chips** per movie and series for each language you chose. *synced* means a text
  subtitle in the video or a checked file, *not checked* means only files that are not checked,
  *none* means nothing yet and *some episodes* (series) means part of the episodes have one.
- **Without <language> subtitles:** a filter to show only the titles that lack a subtitle in your
  first language.
- **Subtitles** on a title's page: every subtitle per file, with its source (*embedded*,
  *separate file*, *downloaded* or *corrected*), where it is saved and its state: *synced*, *not
  checked*, *replaced by a corrected copy*, *out of sync* or *rejected*. For a corrected subtitle
  it shows what was fixed, such as the offset and the number of jumps.
- **Why nothing was found:** per language the last search says *nothing found*, *nothing that
  fits*, *waiting for the daily limit*, *could not check against the audio track*, *could not
  save* or *rejected*.
- **Search subtitles:** in the options menu of a movie, episode, season or series. It searches
  now, within your daily limit.
- **Try another:** next to a subtitle. It rejects that subtitle and takes the next candidate. A
  file Yomi downloaded or corrected is deleted. A subtitle from another program is only marked
  rejected and stays on your disk.

After a run, *Recent* on the *Overview* page shows a line like "Subtitles: 14 found, 3 not
found".

<a name="using-yomi-next-to-bazarr"></a>
## Using Yomi next to Bazarr

You can use both. Yomi checks the subtitles Bazarr saves next to your videos and never edits
them. If one is out of sync, Yomi shows its own corrected copy to your TV. If the subtitle cannot
be fixed, Yomi downloads another one.

To avoid doing double work, let Bazarr and Yomi look for different languages, or turn off
Bazarr's download for the languages Yomi handles.

<a name="when-a-video-is-replaced"></a>
## When a video is replaced

When a video file is replaced by another one (for example a better quality), the subtitles
Yomi downloaded for the old file are checked again against the new one. A subtitle that no longer
fits is corrected or replaced. When Yomi finds a different file as the one to play (for example a
4K version), that file gets its own search.

<a name="limits"></a>
## Limits

- Only a **text subtitle inside the video** can serve as the reference. Image subtitles (PGS,
  VobSub) cannot, and neither can a video without any subtitle. Such subtitles are offered as
  *Not checked*.
- Syncing against the **audio** is not there yet.
- A jump of **more than 2 minutes** is not synced.
- Only OpenSubtitles is used, and the languages are the same for the whole server.
- Yomi only handles the file your TV would play. Other versions of a movie get no subtitles.
- Forced subtitles (only for foreign-language parts) do not count as a subtitle in that language.
