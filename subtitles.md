# Subtitles

- [What Yomi does](#what-yomi-does)
- [Set it up](#set-it-up)
- [Where the files go](#where-the-files-go)
- [Making the media folder writable](#making-the-media-folder-writable)
- [How subtitles look](#how-subtitles-look)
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
  inside the video file. That subtitle can itself be a little off, so with *Check against the
  audio* on, Yomi first checks it against the audio and corrects it where needed. A video without
  such a subtitle is checked against its audio instead.
- It fixes timing that is wrong: a subtitle that is early or late, that slowly drifts, that
  jumps somewhere in the middle of the film, or that shifts a little further at every ad break
  (made for a version with or without short pauses there).
- It never changes a file it did not write. When a subtitle you already have needs fixing, Yomi
  makes a corrected copy and shows that on your TV instead. The original stays as it is.
- When a subtitle cannot be fixed, Yomi tries the next one from OpenSubtitles.
- Newest titles come first, and a title that finds nothing is tried again after a week, so one
  hopeless film does not use up your daily downloads.

Subtitles that are inside the video file are assumed to be right and are not checked.

<a name="not-checked"></a>
### Not checked

Some subtitles cannot be checked, for example because the audio has too little speech to compare
with. Yomi still offers such a subtitle, but your TV shows **Not checked** under its language, so
you know the timing may be off. A subtitle that is out of sync and could not be fixed shows **Not
in sync**, and is only offered while there is nothing better in that language.

<a name="set-it-up"></a>
## Set it up

Subtitles work out of the box: OpenSubtitles is on and needs no key of your own. The settings are
in the admin screen under *Settings → Subtitles*; the OpenSubtitles account is under *Settings →
Providers*.

1. Under *Languages*, add the languages you want. By default this is the language of your
   [titles and descriptions](/docs/{{version}}/configuration#metadata-language). You can choose up
   to 6. Without languages nothing is downloaded.
2. Under *Providers*, OpenSubtitles is on. Optionally, in *Settings → Providers*, choose *Set up*
   next to OpenSubtitles and fill in the *User name* and *Password* of a free account at
   [opensubtitles.com](https://www.opensubtitles.com): without an account you get only a few
   downloads a day. *Test* says how many downloads you have left today. This is saved at once.
3. Under *Search times*, choose when Yomi searches. The default is 03:00 and 15:00, in the time of
   the server. You can set up to 6 times. New films and episodes are searched right after they
   have been added and recognised; the search times cover the rest of your library. A large batch,
   such as a whole new library, still waits for the search times.
4. Choose *Save*.

To stop downloading, switch OpenSubtitles off under *Providers* and save. To remove your login,
use *Remove* in its *Set up* dialog on *Settings → Providers*. It is stored like your TMDB key and
is never shown again. *Remove* next to OpenSubtitles on that page takes it off altogether, login
included; *Add provider* brings it back.

*Check against the audio* is on by default. It checks subtitles of videos without a built-in text
subtitle against the audio, and checks a built-in text subtitle against the audio before other
subtitles are compared with it. It reads the audio once per video. Turn it off on slow hardware.

While someone watches, the automatic runs do not read audio: that subtitle is checked a few
minutes after watching stops. Audio Yomi read before is used at once. *Sync subtitles* and
*Search subtitles* always check at once.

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

<a name="how-subtitles-look"></a>
## How subtitles look

In the player, on the TV and in the web app, open *Settings → Subtitle background* and choose:

- *None* (the default): white text with a dark outline.
- *Box*: the text on a black box.

*Settings → Subtitle size* (*Small*, *Normal*, *Large*) is there in both. See also [Player menus](/docs/{{version}}/households#player-menus).

<a name="text-in-the-picture"></a>
### Text in the picture

Some videos have their own text at the bottom of the picture, such as an English translation
when someone speaks Italian. For that moment Yomi shows the subtitle at the top instead, so the
two do not overlap. This works in the web app, on the TV and on iPhone and iPad.

- Yomi looks at each video once, in the background: the played file of every movie and episode
  with a subtitle in one of your languages, newest first. It waits while someone watches, so the
  first run takes a while.
- In the admin screen, *Settings → Subtitles* shows the progress, for example "Checked 120 of 800 videos".
- To stop it, switch off *Move subtitles away from text in the picture* there and choose *Save*.
  Subtitles then stay at the bottom.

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
  *separate file*, *downloaded* or *corrected*), where it is saved and its state: *synced*, *synced
  to audio*, *not checked*, *replaced by a corrected copy*, *out of sync* or *rejected*. For a
  corrected subtitle it shows what was fixed, such as the offset and the number of jumps. A
  subtitle that stays *not checked* says why, for example "no language in the file name (e.g.
  .nl.srt)" or "the audio gave no clear match".
- **Why nothing was found:** per language the last search says *nothing found*, *nothing that
  fits*, *waiting for the daily limit*, *the audio could not be read*, *could not
  save* or *rejected*.
- **Search subtitles:** on a title's page, and in the options menu of a season or episode. It
  searches now, within your daily limit, and then says what it found, or why nothing.
- **Sync subtitles:** on a movie's page (⋯ menu) and in an episode's options menu. It checks the subtitle files next
  to the video and the subtitles Yomi downloaded again right away, also ones that were checked
  before, and corrects them where needed. A download that no longer fits is replaced at the next
  search. It downloads nothing, so it also works with OpenSubtitles off.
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

- Only a **text subtitle inside the video** or the **audio** can serve as the reference. Image
  subtitles (PGS, VobSub) cannot. With *Check against the audio* off, a video without a text
  subtitle inside gets its subtitles offered as *Not checked*.
- A subtitle file over 16 MB is not read.
- A jump of **more than 2 minutes** is not synced.
- A subtitle needs **at most 3 jumps**, or at most **7 small ones** (10 seconds or less each).
- OpenSubtitles is the only provider so far, and the languages are the same for the whole server.
- Yomi only handles the file your TV would play. Other versions of a movie get no subtitles.
- Forced subtitles (only for foreign-language parts) do not count as a subtitle in that language.
