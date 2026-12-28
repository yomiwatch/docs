# Media Browser

- [Movies and Series](#movies-and-series)
- [Filters](#filters)
- [A title's page](#a-titles-page)
- [Edit title](#edit-title)
- [Movie versions](#movie-versions)
- [In the web version](#in-the-web-version)

The admin screen shows everything Yomi found in your libraries on the *Movies* and *Series*
pages. Use them to see what is there, fix titles that were not recognized and check subtitles.

<a name="movies-and-series"></a>
## Movies and Series

- Choose *List* or *Grid* under *View*. Yomi remembers your choice in this browser.
- The list shows quality, age and when a title was added. A series shows its seasons and
  episodes. With [subtitles](/docs/{{version}}/subtitles) on, it also shows each language you
  search subtitles in and whether the title has one.
- The grid shows posters with the year and quality.
- *Search movies* or *Search series* looks for part of a title. *Sort* by *Recently added*,
  *Title* or *Year*, and limit the list to one *Library*.
- Titles Yomi could not match are shown too, with their file name and *Not recognized*. Choose
  *Match yourself* to open [*Edit title*](#edit-title).
- *Load more* shows the next titles in a large library.
- The ⋯ menu on a title (*Options*) has *Edit* and *Refresh files*.
- *Refresh files* reads only that title's files on disk again (new, changed and removed files)
  and says what changed. To scan a whole library, use *Scan now* on the *Libraries* page.

<a name="filters"></a>
## Filters

The chips under the search box show how many titles match:

- *All*
- *Not recognized*: no match at TMDB yet. Fix them with [*Edit title*](#edit-title).
- *Without age rating*: hidden from profiles with an [age limit](/docs/{{version}}/households#age-limits).
  *Fill in* in the *Age* column opens *Edit title* to set one.
- *Without <language> subtitles*: only with [subtitles](/docs/{{version}}/subtitles) on.

<a name="a-titles-page"></a>
## A title's page

Click a title to open it.

- **Movie:** the file Yomi plays on your TV is shown first (*Plays on TV*), with the same details
  as an episode: picture and codec, duration and size, and one line per audio and subtitle track.
  Other versions are shown below it; *Show tracks* opens one. A file that cannot be played shows
  why.
- **Series:** choose a season (*Specials* last) and open an episode for its files. An episode
  TMDB has no image for gets a frame from its own video.
- **Wrong episode number:** when a file name gives the wrong season or episode, choose *Set
  episode number…* in the episode's options menu. The number survives rescans. *Use number from
  file name* undoes it.
- *Details* shows what TMDB matched it as, its *Age* (from TMDB or set by hand), the library and
  when it was added.
- With [subtitles](/docs/{{version}}/subtitles) on, the page also lists every subtitle, and has
  *Search subtitles* and (for a movie or an episode) *Sync subtitles*.

<a name="edit-title"></a>
## Edit title

Use *Edit* when a title was not recognized or matched wrong: on a title's page, or in the ⋯ menu
in the list. It opens the *Edit title* dialog.

A title that is already matched shows its match, with *View on TMDB*. Choose *Search for another
match* to change it.

1. Check the title and the optional year, then choose *Search*.
2. Pick the right result from TMDB.
3. Optionally set the *Age rating*. Yours always wins over TMDB's.
4. Optionally set *For children*: *Yes* or *No* overrides the genres for profiles with
   [Only titles for children](/docs/{{version}}/households#only-titles-for-children).

<a name="movie-versions"></a>
## Movie versions

Two files of one film, such as a 1080p and a 4K file, become one movie with versions. Yomi does
this when:

- the files are in the same folder with the same title and year, or
- they have the same TMDB match and the same year.

Yomi picks the version that plays on your TV. Watch progress and favorites of both are kept.
Two files with different years stay separate, so a remake that TMDB mixed up does not merge.

If you match a movie by hand with *Edit* and that title is already in the library, Yomi
asks first: "This becomes an extra version of …. Continue?". After you continue, they are merged
whatever the years. *Recent* on the *Overview* page shows a line when versions were merged.

<a name="in-the-web-version"></a>
## In the web version

Besides your own *Continue watching*, the home page of the web version can show rows for:

- **New episodes:** a series you watched has a new episode.
- **Collections:** movies that belong together, such as a trilogy, when at least two are in your
  library.
- **Favorites**
- **Discover:** a random pick of titles you have not started. It changes once a day.

Empty rows are hidden. The TV app shows the same rows; there you open a collection to see all
its films together. Use *Mark as watched* (or *Mark as unwatched*) on a movie, episode or
season to set it by hand. Each profile has its own watched state and favorites. See
[Households and Age Limits](/docs/{{version}}/households#hide-spoilers) for *Hide spoilers*.

To take a title out of *Continue watching*, use *Remove from Continue watching*: in the web
version in the "⋯" menu on its card, in the TV app by holding OK on the card, and in the iPhone
app by long-pressing the card. Your place is kept, so the title page still offers to continue. A series
goes out as a whole. It comes back by itself when you play that film or any episode of the series
again. It only leaves this row, so *New episodes* is not affected. This is per profile. The TV
app and iPhone app offer it only with a server that has this feature, so update the server first.
