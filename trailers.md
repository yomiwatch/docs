# Trailers

- [How it works](#how-it-works)
- [Trailer files](#trailer-files)
- [Trailers from YouTube](#trailers-from-youtube)
- [Playing by itself](#playing-by-itself)
- [For the whole server](#for-the-whole-server)

A movie or series page plays its trailer on the TV, in the web version and in the iPhone app.

<a name="how-it-works"></a>
## How it works

- After a moment on a title's page, the trailer plays **muted** in place of the big picture.
  Turn the sound on with *Sound on*.
- *Trailer* plays it with sound, also when it does not play by itself.
- At the end, the picture comes back.
- A trailer file comes first; without one, Yomi plays the trailer from TMDB.

<a name="trailer-files"></a>
## Trailer files

Yomi recognizes the names Plex, Jellyfin and Kodi use:

| Where | Example |
|---|---|
| Next to the movie, with `-trailer` | `Dune (2021)/Dune (2021)-trailer.mkv` |
| In the movie's folder | `Dune (2021)/trailer.mkv` |
| In a `trailers` folder | `Dune (2021)/trailers/Official Trailer.mkv`, `Severance/trailers/Season 2.mkv` |

- A series needs a `trailer` file or a `trailers` folder in its own folder.
- Trailer files are not shown as movies or versions.
- They play like any other video, converted when the device needs it.

<a name="trailers-from-youtube"></a>
## Trailers from YouTube

- Without a trailer file, Yomi plays the trailer TMDB lists for the title. It prefers a trailer
  in your metadata language, then English.
- Yomi gets the video from YouTube itself and plays it in its own player, so **without ads** and
  without YouTube's player.
- The video passes through your server, so it uses your server's internet connection.
- Not every video works: if YouTube does not give it, the page just keeps its picture.

<a name="playing-by-itself"></a>
## Playing by itself

- Turn it off per device with *Play trailers automatically*: on the TV and in the web version
  under *Settings* in the player, in the iPhone app under *Account → Playback*.
- It never starts by itself when the device asks for less motion (*Reduce motion*), and in
  the iPhone app not on mobile data or in Low Data Mode. *Trailer* still plays it.

<a name="for-the-whole-server"></a>
## For the whole server

In the admin screen under *Settings → Metadata*, *Trailers*, choose *Play trailers* and *Save*:

| Choice | What happens |
|---|---|
| *Automatically* | The trailer plays by itself on a title's page, and with *Trailer*. |
| *Only with the Trailer button* | It never plays by itself; *Trailer* still plays it. |
| *Off* | No trailers at all, also no trailer files, and no *Trailer* button. |
