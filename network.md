# Network and Ports

- [Why a fixed IP](#why-a-fixed-ip)
- [Ports](#ports)
    - [Changing the port](#changing-the-port)
    - [Home network or outside](#home-network-or-outside)
    - [Details](#details)

What Yomi needs from your home network: a fixed address for the server, and one port.

<a name="why-a-fixed-ip"></a>
## Why a fixed IP

Give the server a fixed IP address, or a DHCP reservation in your router, so its address on
the home network never changes. (On a [VPS](/docs/{{version}}/vps) you can skip this: it
already has a fixed address.)

With *Automatic via Yomi Connect*, the TVs follow a new IP address by themselves within a few
minutes. These do **not** follow it:

- `YOMI_ADVERTISE_IP`, if you set it;
- the port forwarding rule in your router for
  [Reachable over the internet](/docs/{{version}}/remote-access). It keeps pointing at the old
  address until you change it; the admin screen shows that the server can no longer be
  reached from outside;
- bookmarks with the IP address. Use the server's name instead, such as
  `http://tower.local:8098/admin/`.

<a name="ports"></a>
## Ports

Yomi uses one port, **8098**, for everything: the admin screen (`/admin/`), the web version
(`/web/`) and the TVs. It does not clash with Jellyfin or Emby, so Yomi can run next to them.

<a name="changing-the-port"></a>
### Changing the port

If the port is already taken, Yomi stops at startup with a message that says so. Then:

- **Host network (the default):** set `YOMI_PORT` to another port. On Unraid the *WebUI* link
  still points to 8098, so type your own port in the address bar.
- **Bridge network:** change the *host* port in the container settings (the *Yomi* port
  entry). Keep the container port as it is.

<a name="home-network-or-outside"></a>
### Home network or outside

Yomi treats your home network, a VPN and Tailscale as "home". Everything else is "outside"
(on a [VPS](/docs/{{version}}/vps), everything except the machine itself is outside). From
outside:

- only https works, so passwords never cross the internet unprotected;
- nothing works while internet access is off (see
  [Reachable over the internet](/docs/{{version}}/remote-access));
- the admin screen is refused, unless *Admin screen from outside* is on. You can only change
  that from home.

With a **bridge network**, some connections from outside can arrive looking like they come
from home. Forward only the one port in your router, and only while internet access is on.

<a name="details"></a>
### Details

For a reverse proxy:

- Yomi treats a request through a proxy as coming from outside, unless the proxy is listed in
  `YOMI_TRUSTED_PROXIES` and sends `X-Forwarded-For`.
- A request to your [own address](/docs/{{version}}/custom-url) always counts as outside, and
  your proxy does the https.
- To reach the admin screen through a proxy at home, list the proxy in
  `YOMI_TRUSTED_PROXIES`, let it send `X-Forwarded-For`, and use a name other than your own
  address: the IP address, or a name in `YOMI_ADMIN_HOSTS`.
