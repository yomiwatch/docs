# First Start

- [Introduction](#introduction)
- [Upgrading from an earlier version](#upgrading-from-an-earlier-version)

<a name="introduction"></a>
## Introduction

1. The server empties `/transcode` and opens the admin screen right away; the hardware test
   (a few seconds) runs in the background. Until you choose an address for the TVs (the
   *Address* step below, or *Settings*), the server contacts nobody: no Yomi Connect, no
   certificate request, and the port (8098) serves plain http only.
2. **Certificate:** once you choose *Automatic via Yomi Connect*, the server registers with
   Yomi Connect and requests a certificate for `<id>.yomi.direct` through it, without a
   restart. The log then says *"requesting a certificate…"*. The TV can only connect once
   the certificate is there, and the first time that can take a few minutes. After that the
   certificate is kept in `/config` and renewed automatically. The certificate library
   (CertMagic) also writes its own lines to the log. An install upgraded from an earlier
   version keeps working as before: it starts with Yomi Connect when it was registered, or
   with its own address when a custom URL was stored.

   The registration is kept in `/config/identity.key` (the server's key) and
   `/config/identity.json` (its id). If `identity.json` is lost but the key is kept, Yomi
   Connect refuses the key (`public_key_taken`); the server then makes a new key and
   registers again, under a new `<id>.yomi.direct`. Yomi Connect removes a registration
   that never set an address after 7 days. When every signed call is then refused, the
   server registers again by itself. A registration that ever had an address is never
   dropped this way, because the same error can also mean that the clock is wrong. Check
   the server's clock if the status keeps showing `invalid_signature`.
3. Open the admin screen in a browser on your home network: `http://<server-ip>:8098/admin/`
   (for example `http://192.168.1.10:8098/admin/`). On a [VPS](/docs/{{version}}/vps) open the
   setup link from the log instead (`journalctl -u yomi-server | grep "setup link"`): the
   admin screen only answers with it, over https. On the first start it walks you through these steps:
   1. **Account:** give the server a name (the TV shows it) and create the first
      server administrator with a username and a password of at least 10 characters. Below that,
      *Language and region* holds the language of the admin screen (it switches right
      away), the language of titles and descriptions (see
      [Metadata language](/docs/{{version}}/configuration#metadata-language)) and the age ratings (see
      [Age ratings](/docs/{{version}}/configuration#age-ratings)). They are filled in from your browser's languages (for
      example `de-AT` gives German titles and FSK ratings, `nl-BE` Flemish titles and
      Belgian ratings), so usually there is nothing to change; all three can be changed
      later. You are then signed in.
   2. **Libraries:** choose the type (movies or series) and click through the folders
      inside `/media` to the folder with your files, then *Add and scan*. Add as many
      libraries as you like; the scan continues in the background. *Do this later* skips
      this step.
   3. **Address:** (on a VPS this step only shows *VPS: automatic via Yomi Connect*; it is not a
      choice) how TVs reach the server: *Automatic via Yomi Connect* (pre-selected),
      *Own address* (an https URL behind your own proxy, see [Custom URL](/docs/{{version}}/custom-url)) or
      *Set up later* (then nothing is contacted and TVs cannot pair yet; set it up later
      in *Settings*).
   4. **Pair a TV** (only after choosing an address): open Yomi on the TV and enter the
      6-character code it shows (see [Pairing](/docs/{{version}}/pairing)), or choose *Do this later*.

   After that you land on the overview. In the menu on the left (behind the menu button on
   a phone) you manage libraries, profiles and households, users, devices and settings.
   Everything the admin screen does goes through the admin API (see
   [API overview](https://github.com/yomiwatch/yomi-server#api-overview)), which you can also use directly, for example with curl.

   There is one kind of account: the user. The first administrator is a user of the
   default household (for the whole household, no profile) with the *server
   administrator* right; it signs in like every user, on the web version's sign-in page
   (`/web/login`), and that one session (the user cookie) also opens the admin screen. A
   user without the right gets `403 admin_required` on the admin API, and a profile (who
   watches on the TV) never gives access to it.

   The admin screen has no sign-in page of its own. Opened without a session, it sends the
   browser to `/web/login?next=/admin/…` and comes back to the same page after signing in;
   with a temporary password still to change, to `/web/new-password?next=/admin/…`. A user
   without the right sees a *No access* page with a link to the web version and *Sign out*.
   *My account* (your name at the bottom of the menu) opens the web version's account page
   (`/web/account`: password, where you are signed in), and *Sign out* signs out of both.
   Give the right to another user, or take it away, with the **Server admin** switch
   (*Serverbeheer*) on the *Users* page: only for a user of a whole household, never for
   yourself, and the last server admin keeps it (`PUT /users/{id}/admin`). It is a different
   thing from **Manage household** (*Huishouden beheren*), which lets a user manage their own
   household in the web version.
4. The server scans at startup, then every 15 minutes, and whenever you start a scan on
   the *Libraries* page. After every scan new movies and series are looked up at TMDB.

A symlinked video file is only picked up when it points inside the media folder; a library
folder that has become a link out of the media folder is not scanned.

File names, inside the library folder: movies as `Title (2020).mkv` or
`Title (2020)/Title (2020).mkv`, series as `Series/Season 1/Series S01E01.mkv` (Dutch
folder names such as `Seizoen 1` are recognised too).

<a name="upgrading-from-an-earlier-version"></a>
## Upgrading from an earlier version

Earlier versions had separate administrator accounts (and before that one admin
password). **There is no upgrade path from administrator accounts:** the upgrade removes
them with their sessions, and the server counts as not set up again until a user has the
server administrator right. Open `http://<server-ip>:8098/admin/` and run the setup once
more: it creates the new first administrator, a user of household 1 (or, when that
household was deleted, the oldest one), with a password of at least 10 characters. Use a
username no user has yet. Libraries, households, profiles, users and paired TVs stay as
they were. Like a first setup it sets the server name and the language choices of the
*Account* step (metadata language and age ratings); check them under *Settings*
afterwards. Invitations made by an administrator account stay valid but no longer show
who made them.

Age ratings keep using the Dutch Kijkwijzer: the upgrade stores rating country `NL` (and
metadata language `nl-NL`) for a server that has no choice stored; choose another country
under Settings (see [Age ratings](/docs/{{version}}/configuration#age-ratings)). Because a US certification is now
converted to the stricter Kijkwijzer age (for example PG-13 becomes 14 instead of 12), the
first start after the upgrade looks up the ratings of all matched titles once more in the
background; ratings set by hand stay.
