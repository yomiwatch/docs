# First Start

- [Setting Up the Server](#setting-up-the-server)
- [After Setup](#after-setup)
- [Naming Your Files](#naming-your-files)
- [Upgrading from an earlier version](#upgrading-from-an-earlier-version)

The first time you open the admin screen, it walks you through three steps: an account, a library
and how the TVs reach the server. This page explains each step.

<a name="introduction"></a>
<a name="setting-up-the-server"></a>
## Setting Up the Server

1. Open the admin screen in a browser on your home network:
   `http://<server-ip>:8098/admin/` (for example `http://192.168.1.10:8098/admin/`).

   On a [VPS](/docs/{{version}}/vps), open the setup link from the log instead. Find it with:

   ```sh
   journalctl -u yomi-server | grep "setup link"
   ```

2. **Account:** give the server a name (the TV shows it) and create the first server
   administrator, with a password of at least 10 characters. Under *Language and region* you
   choose the language of the admin screen, the language of titles and descriptions (see
   [Metadata language](/docs/{{version}}/configuration#metadata-language)) and the age ratings
   (see [Age ratings](/docs/{{version}}/configuration#age-ratings)). These are filled in from
   your browser, so usually there is nothing to change.
3. **Add a library:** choose movies or series, click through the folders inside `/media` to
   your files, and choose *Add and scan*. Add as many libraries as you like. *Do this later*
   skips this step.
4. **Address:** choose how TVs reach the server:
   - *Automatic via Yomi Connect* (recommended): Yomi sets up a secure address for you.
   - *Own address*: your own https address behind your own proxy; see
     [Custom URL](/docs/{{version}}/custom-url).
   - *Set up later*: the server contacts nobody and TVs cannot pair yet. Choose an address
     later in *Settings → Network*.

   On a VPS there is no choice here: it is always *VPS: automatic via Yomi Connect*.

Then pair your first TV: open Yomi on the TV and enter the code it shows on the *Devices* page
(see [Pairing](/docs/{{version}}/pairing)).

With Yomi Connect, the first connection can take a few minutes while the server gets its
secure address. The log then says *"requesting a certificate…"*. After that the address is
kept and renewed automatically.

<a name="after-setup"></a>
## After Setup

You land on the *Overview*. The menu on the left (behind the menu button on a phone) has
*Movies*, *Series*, *Libraries*, *Profiles*, *Users*, *Devices* and *Settings*. *Settings* has the
pages *General*, *Metadata*, *Subtitles*, *Transcoding* and *Network*.

- **Signing in.** The administrator is a normal user with the *Server admin* right. You sign in
  on the web version's sign-in page, and that also opens the admin screen. *My account* (your
  name at the bottom of the menu) changes your password; *Sign out* signs you out of both.
- **Password before changes.** Turn on *Ask for the password before changes* in *Settings →
  General* to have the admin screen ask for your password before a change to users, households,
  TVs, settings or internet access, and then not again for 10 minutes. A browser that stays
  signed in is then not enough to change anything. It is off by default.
- **More administrators.** Turn on *Server admin* for another user on the *Users* page. This
  works only for a user of a whole household. *Manage household* is something else: it lets a
  user manage their own household in the web version.
- **Scanning.** The server scans your libraries at startup, every 15 minutes, and when you
  start a scan on the *Libraries* page. New titles are then looked up at TMDB.

<a name="naming-your-files"></a>
## Naming Your Files

- Movies: `Title (2020).mkv` or `Title (2020)/Title (2020).mkv`.
- Series: `Series/Season 1/Series S01E01.mkv` (Dutch folder names such as `Seizoen 1` work
  too).

A shortcut (symlink) to a file is only picked up when it points to somewhere inside the media
folder.

<a name="upgrading-from-an-earlier-version"></a>
## Upgrading from an earlier version

Earlier versions had separate administrator accounts. **These are removed when you upgrade**,
and you need to run the setup once more:

1. Open `http://<server-ip>:8098/admin/`.
2. Create a new first administrator with a password of at least 10 characters. Use a username
   that no user has yet.
3. Check the server name and the language choices under *Settings → General* afterwards.

Your libraries, households, profiles, users and paired TVs stay as they were.

Age ratings keep using the Dutch Kijkwijzer unless you choose another country under *Settings →
General* (see [Age ratings](/docs/{{version}}/configuration#age-ratings)). After the upgrade the server
looks up the ratings of all titles once more in the background; ratings you set by hand stay.
