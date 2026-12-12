# Households and Age Limits

- [Households](#households)
- [Age limits](#age-limits)
- [Only titles for children](#only-titles-for-children)
- [Hide spoilers](#hide-spoilers)
- [Audio and subtitle language](#audio-and-subtitle-language)

Use households when two families share one server, and age limits to keep children's profiles
to suitable titles.

<a name="households"></a>
## Households

A TV only shows the profiles of its own household. Setup makes the first one, named after the admin screen's language ("Home", or "Thuis" in Dutch).

- Add or rename households on the *Profiles* page.
- When you pair a TV or add a profile, choose its *Household*.
- You can only delete a household without profiles and TVs.

<a name="age-limits"></a>
## Age limits

A profile with an *Age limit* only sees titles rated at or below that age. Titles without a
rating are hidden too. The ages follow your [rating country](/docs/{{version}}/configuration#age-ratings).

Ratings come from TMDB. To rate titles TMDB has no rating for, open *Movies* or *Series*, choose
the *Without age rating* filter and use *Fill in* (or *Edit*) to set the *Age rating*. See
[Media browser](/docs/{{version}}/media-browser#filters).

<a name="only-titles-for-children"></a>
## Only titles for children

A profile with *Only titles for children* on only sees movies and series for children: titles
with the TMDB genre Animation, Family or Kids. The age limit applies too. Switch it on in the
*Profile* dialog on the *Profiles* page, or under *Household* in the web app.

When the genres are wrong for a title, set *For children* in [*Edit title*](/docs/{{version}}/media-browser#edit-title)
to *Yes* or *No*. *Automatic* goes by the genres again.

<a name="hide-spoilers"></a>
## Hide spoilers

Each profile has a *Hide spoilers* setting. It is on by default. Episodes the profile has not
started then show a blurred image and no description, on the TV and in the web app. Home shows
everything: there it is the episode you are watching or the next one. Turn it off per profile in
the *Profile* dialog on the *Profiles* page.

<a name="audio-and-subtitle-language"></a>
## Audio and subtitle language

Each profile has two language settings. Yomi uses them to pick the audio and the subtitles when
someone starts a film or episode. A kids profile can always play in Dutch, while an adult watches
the original.

<a name="audio-language"></a>
### Audio language

- *Original*: the audio in the language the film or series was made in, according to TMDB. When
  TMDB does not know it, or the file has no track in that language, the track the file marks as
  default.
- A language, for example Dutch: Yomi plays the audio in that language.

If a film has no audio in that language, it plays the original language, and otherwise the
file's default track.

<a name="subtitles-setting"></a>
### Subtitles

- *Off*: no subtitles.
- *Always*: subtitles in the language you choose.
- *Only when the audio is in another language*: subtitles in the language you choose, but only
  when the audio is not in that language. With Dutch, an English film gets Dutch subtitles and a
  Dutch-spoken film gets none.

If there is no subtitle in that language, the film plays without subtitles.

<a name="where-to-set-them"></a>
### Where to set them

- In the admin screen: open the *Profile* dialog on the *Profiles* page.
- In the web app: open *Household* in the profile menu and choose a profile. This works for
  whoever may edit that profile.

<a name="choosing-while-watching"></a>
### Choosing other tracks while watching

You can pick other audio or subtitles while watching, or on the title page in the web app. Yomi
remembers that choice on the server, for that film, or for the whole series. It holds on every
device. The profile setting does not change.

To forget the choice, choose *Use profile default* on the title page in the web app, or in the
*Audio & subtitles* menu of the player, on the TV and in the web app.

<a name="player-menus"></a>
### Player menus

The player on the TV and in the web app has two menus:

- *Audio & subtitles*: shows the audio and subtitle tracks with their details, and lets you pick
  another one or choose *Use profile default*.
- *Settings*: *Quality* (only shows what is used, you cannot change it), *Subtitle size*,
  *Subtitle background*, *Playback speed* and *Autoplay*. Under the heading *PLAYBACK INFO* it
  shows how the title is played: the method, the video, the audio and the subtitles.

At the end of an episode a card shows the next episode. With *Autoplay* on, its button fills and
the next episode starts when it is full. With *Autoplay* off, the button waits until you choose it.

<a name="tv-apps"></a>
### TV apps

A TV app uses these settings once it is updated. An older TV app keeps its own behaviour.
