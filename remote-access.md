# Reachable Over the Internet

- [Introduction](#introduction)
    - [Turning it on](#turning-it-on)
    - [Turning it off](#turning-it-off)
    - [Admin screen from outside](#admin-screen-from-outside)
    - [Good to know](#good-to-know)
- [Viewers outside the home](#viewers-outside-the-home)

<a name="introduction"></a>
## Introduction

Let TVs and the web version reach Yomi from outside your home, for example a phone on the go
or a friend's TV. This works with *Automatic via Yomi Connect*; with an
[own address](/docs/{{version}}/custom-url) your reverse proxy takes care of it. It is off
until you turn it on in *Settings → Network*, under *Reachable via the internet*. At home nothing
changes.

<a name="turning-it-on"></a>
### Turning it on

1. In your router, add one port forwarding rule (often under *NAT* or *Virtual servers*):
   **TCP, external port 8098 → the server's LAN address, port 8098**. *Settings* shows the
   exact rule. Forward only this one port. If you set `YOMI_PORT`, forward to that port.
2. In *Settings → Network*, under *Reachable via the internet*, click *Check*.
3. Click *Turn on*.

Until Yomi Connect can reach your server from the internet, *Settings* says what is wrong
(for example: the port is closed) and checks again by itself. The log says it too, with
`internet access not active yet`. After a failed check Yomi Connect waits 10 minutes before it
checks again, so a router rule you add right after turning it on can take that long to count.

<a name="turning-it-off"></a>
### Turning it off

1. In *Settings → Network*, under *Reachable via the internet*, click *Turn off*.
2. **Remove the port forwarding rule from your router.** That rule is the real switch:
   without it, nothing from outside reaches the server at all.

Switching the address to an own address or *Not set up* also turns internet access off.
Remove the router rule then too. Switching back to Yomi Connect does not turn it on again.

<a name="admin-screen-from-outside"></a>
### Admin screen from outside

From outside, the admin screen is refused, unless you turn on *Admin screen from outside*
in *Settings → Network*. Then anyone who knows the address can try to sign in, so use a strong
password. You can only turn it on from home, and it goes off again when you turn internet
access off or change the address.

<a name="good-to-know"></a>
### Good to know

- **Another external port** (for example 443) works too, but the web address changes.
  Invitations and password links you gave out before then stop working; *Settings* shows how
  many to share again. Home-screen icons of the web version must be added again.
- **The check says the server cannot reach itself:** your router does not support *NAT
  loopback*. TVs keep working, but at home the web version may not open through the internet
  address.
- **No public IPv4 address of your own** (CGNAT or DS-Lite): internet access cannot work.
  *Settings* tells you so.
- **At home, the TV and iPhone apps skip the internet:** they use the server's home network name
  when it answers, also if your router does not support *NAT loopback*. Away from home they
  connect through the internet address without waiting for it. The web version always uses the
  internet address.

<a name="viewers-outside-the-home"></a>
## Viewers outside the home

Viewers at home (and over a VPN or Tailscale) get the original file, as before. Viewers
outside share your upload speed. To keep their playback smooth:

1. Run a speed test at home.
2. Fill in the upload in *Settings → Transcoding*, under *Upload speed at home (Mbit/s)*.

Remote viewers together then use at most 80 % of it. When the original does not fit, Yomi
converts it to the best quality that does, down to 360p. Without an upload speed, Yomi only
goes by the speed the viewer's app measured.

Remote viewers also use at most one fewer conversion than *Transcodes at the same time (max.)*,
so one stays free for home. (With a maximum of 1 they may use that one.)
