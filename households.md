# Households and Age Limits

- [Households](#households)
- [Age limits](#age-limits)
- [Hide spoilers](#hide-spoilers)
- [Audio and subtitle language](#audio-and-subtitle-language)

Use households when two families share one server, and age limits to keep children's profiles
to suitable titles.

<a name="households"></a>
## Households

A TV only shows the profiles of its own household. Setup makes the first one ("Home").

- Add or rename households on the *Profiles* page.
- When you pair a TV or add a profile, choose its *Household*.
- You can only delete a household without profiles and TVs.

<a name="age-limits"></a>
## Age limits

A profile with an *Age limit* only sees titles rated at or below that age. Titles without a
rating are hidden too. The ages follow your [rating country](/docs/{{version}}/configuration#age-ratings).

Ratings come from TMDB. To rate titles TMDB has no rating for, open *Without age rating* on the
*Libraries* page and use *Set rating*.

<a name="hide-spoilers"></a>
## Hide spoilers

Each profile has a *Hide spoilers* setting. It is on by default. Episodes the profile has not
watched then show no image or description. Turn it off per profile in the *Profile* dialog on the
*Profiles* page.

<a name="audio-and-subtitle-language"></a>
## Audio and subtitle language

Each profile has two language settings. Yomi uses them to pick the audio and the subtitles when
someone starts a film or episode. A kids profile can always play in Dutch, while an adult watches
the original.

<a name="audio-language"></a>
### Audio language

- *Original*: the audio track the file marks as default. This is normally the original language.
- A language, for example Dutch: Yomi plays the audio in that language.

If a film has no audio in that language, it plays the original.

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
- In the web app: open the account's household (*Manage household*) and choose a profile. This
  works for whoever may edit that profile.

<a name="choosing-while-watching"></a>
### Choosing other tracks while watching

You can pick other audio or subtitles while watching, or on the title page in the web app. Yomi
remembers that choice on the server, for that film, or for the whole series. It holds on every
device. The profile setting does not change.

To forget the choice, open the title page in the web app and choose *Use profile default*.

<a name="tv-apps"></a>
### TV apps

A TV app uses these settings once it is updated. An older TV app keeps its own behaviour.
