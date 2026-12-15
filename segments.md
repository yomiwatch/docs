# Intros, Recaps and Credits

- [What viewers see](#what-viewers-see)
- [Where the times come from](#where-the-times-come-from)
- [Sure or not](#sure-or-not)
- [In the admin screen](#in-the-admin-screen)
- [Audio analysis](#audio-analysis)
- [TheIntroDB](#theintrodb)
- [Limits](#limits)

Yomi knows where the intro, the recap ("Previously on…") and the credits of an episode are. Viewers
can then skip an intro with one button, a recap is skipped by itself, and *Next episode* shows up as
soon as the credits start. These parts of a video are called segments.

<a name="what-viewers-see"></a>
## What viewers see

This works on the TV and in the web version:

- **Intro:** while the intro plays, a *Skip intro* button appears. On the TV it has the focus, so
  *OK* skips it. Movies get this button too.
- **Recap:** when Yomi is sure where the recap is, it is skipped by itself and Yomi shows *Recap
  skipped*. Go back into it and it plays. When Yomi is not sure, a *Skip recap* button appears
  instead.
- **Credits:** *Next episode* appears when the credits start, instead of 30 seconds before the end.
  With *Autoplay* on, the *Next episode* button fills with white and the next episode starts when it
  is full. It waits while the video is paused or loading, or while a menu is open. With *Autoplay*
  off, the button waits until you choose it. When Yomi is not sure where the credits start, the card
  still appears there, but the button only starts filling 30 seconds before the end, as before.
- **Watched:** an episode counts as watched once you reach credits Yomi is sure about, so leaving at
  the credits no longer keeps it in *Continue watching*. Otherwise it counts from 90 %, as before.

Without segments, everything works as before.

<a name="where-the-times-come-from"></a>
## Where the times come from

Yomi looks for segments in the background, for every movie and episode, in this order:

1. **Chapters in the file.** Many files have chapters. A chapter named *Intro*, *Opening*, *Recap*,
   *Previously*, *Credits*, *Ending* or *Preview* (also in Dutch) becomes that segment.
2. **[TheIntroDB](https://theintrodb.org)**, a free database where people share these times. See
   [TheIntroDB](#theintrodb).
3. **Audio analysis.** Yomi compares the audio of the episodes of a season. See
   [Audio analysis](#audio-analysis).

Per kind of segment (intro, recap, credits), the first source that is sure about it wins. Only when
no source is sure, the first source that has an unsure time wins. A later source also fills in what
is still missing. The times belong to your file: a replaced file, or a title you match again under *Edit title*, is looked
up again.

<a name="sure-or-not"></a>
## Sure or not

Yomi only skips something by itself, or starts filling the *Next episode* button, when it is sure:

- A chapter in the file is always sure.
- A time from TheIntroDB is sure when it was made for a file of the same length as yours (within 5
  seconds) and several people agree on it.
- A time from audio analysis is sure when several other episodes of the season agree on it.

A time Yomi is sure about wins over one it is not sure about, also when the unsure one comes from a
source higher in the list. So audio analysis can correct a time from TheIntroDB that is not sure.

A time from TheIntroDB for a file that differs more than 30 seconds in length from yours is not used
at all: it probably belongs to another version, such as an extended cut.

<a name="in-the-admin-screen"></a>
## In the admin screen

*Settings → Segments* has three parts:

- **Find segments:** two switches, *Find segments for movies* and *Find segments for series*, both on by
  default. Switch one off, then choose *Save*, and Yomi stops looking for segments of that kind, with
  every source: chapters, TheIntroDB and audio analysis. Handy to save TheIntroDB's daily limit. Segments
  already found keep working, and the *Status* counts only the kinds that are on.
- **Sources:** *Chapters in the file*, TheIntroDB and *Audio analysis*, in the order Yomi uses them. Switch a source
  off or change the order, then choose *Save*. A source you switch off is ignored right away; its
  times are kept, so switching it on again needs no new lookups. To add or remove TheIntroDB, choose
  *Manage providers*.
- **Status:** how many of your episodes and movies have segments, and how many wait to be looked
  up. With audio analysis on, it also says how many episodes it has checked.

On a title's page (*Movies* or *Series*, then the title):

- **Tags on episodes:** an episode row shows a tag for each kind of segment the TV uses: *Intro*,
  *Recap*, *Credits* or *Preview*.
- **Segments block:** open an episode, or look at the file of a movie. The block lists the segments
  the TV uses, each with its times, its source, and *Skips by itself* or *Asks*. Without any, it
  says *No segments*.
- **Per source:** below that, each source says what it found:
  - *Off*: the source is switched off.
  - *Not looked up yet*: Yomi has not asked this source yet.
  - *Not found*: the source has nothing for this file.
  - *Unknown to this source*: the source does not know this title or episode. Without a TMDB match
    or an episode number Yomi cannot ask it either.
  - *Lookup failed*: the lookup went wrong; Yomi tries again later.
  - Next to the status is when Yomi last asked that source.
  - Times: what the source found. A time is marked *unsure* when Yomi is not sure of it, *not
    used* when another source won. *does not fit* means the time lies outside the video, or in the
    wrong half: an intro or recap must end in the first half, credits or a preview must start in
    the second. Yomi ignores such a time.

<a name="audio-analysis"></a>
## Audio analysis

Many files have no chapters, and TheIntroDB does not know every series. *Audio analysis* finds intros,
recaps and credits by listening: it compares the audio of the episodes of a season. What they all
have in common near the start is the intro; near the end, the credits, so credits are only found
when the episodes end on the same music. A recap is made of scenes from the episodes before it and
opens the episode: those scenes must start in the first 15 seconds, and the recap then runs from the
start. It gets a *Skip recap* button, or is skipped by itself, only when those scenes form one block
of 15 seconds to 5 minutes.

- **On by default.** For servers that already used segments it comes last in the list. Switch it
  off under *Settings → Segments*.
- **Episodes only.** It needs a season with at least 2 episodes. Movies are not covered. It only
  checks episodes of regular seasons, so movies and specials do not list it in the admin screen.
- **The first time takes a while.** Yomi works through your seasons one at a time, at the lowest
  priority, so it uses some CPU for a while. It pauses while someone is watching and goes on later.
  The *Status* shows how many episodes are checked.
- **Needs the ffmpeg that comes with Yomi.** If you set another ffmpeg, it must support Chromaprint.
  Without it, *Audio analysis* is listed as not available and cannot be switched on.
- Episodes of a season with different audio (a dub next to the original, for example) do not match
  each other and get no times from this.

<a name="theintrodb"></a>
## TheIntroDB

TheIntroDB is on by default and needs no account. For each episode or movie Yomi sends its TMDB id,
season and episode number and the length of the file; nothing else.

- **Turn it off:** switch it off under *Settings → Segments*, or remove it under *Settings →
  Providers*. Chapters in your files keep working.
- **API key:** without a key, TheIntroDB allows about 5000 lookups a day. A big library can take more
  than a day the first time; Yomi goes on by itself after the limit resets, and the *Status* says
  when. A free key from [theintrodb.org](https://theintrodb.org) raises the limit: enter it under
  *Settings → Providers → TheIntroDB → Set up*, field *API key*, and choose *Test*.
- An episode or movie that is opened on a TV is looked up first. Titles that are not recognized at
  TMDB yet wait until they are.
- Times nobody has shared yet are asked again after a week.

<a name="limits"></a>
## Limits

- Only recognized titles can be looked up at TheIntroDB. For the others, only chapters in the file
  count.
- An intro is never skipped by itself, only with the button.
- Credits that would start before 80 % of the video are ignored for *Next episode* and for counting
  the episode as watched.
- Audio analysis needs at least 2 episodes in a season and does not look at movies.
