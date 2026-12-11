# Intros, Recaps and Credits

- [What viewers see](#what-viewers-see)
- [Where the times come from](#where-the-times-come-from)
- [Sure or not](#sure-or-not)
- [In the admin screen](#in-the-admin-screen)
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
  With autoplay on, the TV counts down from there. When Yomi is not sure where the credits start,
  the card still appears there, but the countdown (and the button in the web version) waits until
  30 seconds before the end, as before.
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

The first source that has a segment wins; a later source only fills in what is still missing. The
times belong to your file: a replaced file, or a title you match again under *Edit title*, is looked
up again.

<a name="sure-or-not"></a>
## Sure or not

Yomi only skips something by itself, or counts down to the next episode, when it is sure:

- A chapter in the file is always sure.
- A time from TheIntroDB is sure when it was made for a file of the same length as yours (within 5
  seconds) and several people agree on it.

A time from TheIntroDB for a file that differs more than 30 seconds in length from yours is not used
at all: it probably belongs to another version, such as an extended cut.

<a name="in-the-admin-screen"></a>
## In the admin screen

*Settings → Segments* has two parts:

- **Sources:** *Chapters in the file* and TheIntroDB, in the order Yomi uses them. Switch a source
  off or change the order, then choose *Save*. A source you switch off is ignored right away; its
  times are kept, so switching it on again needs no new lookups. To add or remove TheIntroDB, choose
  *Manage providers*.
- **Status:** how many of your episodes and movies have segments, and how many wait to be looked
  up.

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
- Yomi does not detect intros or credits from the video itself yet.
