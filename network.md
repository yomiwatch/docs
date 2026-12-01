# Network and Ports

- [Why a fixed IP](#why-a-fixed-ip)
- [Ports](#ports)

<a name="why-a-fixed-ip"></a>
## Why a fixed IP

On a [VPS](/docs/{{version}}/vps) this does not apply: it has a fixed public IP address by itself.

Give the server a fixed IP address, or a DHCP reservation in your router, so its address on
the home network never changes. With the automatic address (Yomi Connect) the server notices a
new IP within 5 minutes and passes it on, and TVs follow after that. These do **not** follow a
new IP:

- `YOMI_ADVERTISE_IP`, which is fixed by design (in a bridge network you need it);
- a port forward in your router for [Reachable over the internet](/docs/{{version}}/remote-access):
  it points at the old address until you change it (the admin screen shows that the server
  is no longer reachable from outside);
- bookmarks with the IP address: use the name instead, such as
  `http://tower.local:8098/admin/` (names without a dot and `.local` always work for the
  admin screen).

<a name="ports"></a>
## Ports

Yomi uses one port, **8098**, for the admin screen (`/admin/`), the web version (`/web/`) and the
TV API. It speaks plain http on the home network and https for the TVs: the server tells the
two apart per connection. 8098 is not 8096 or 8443 on purpose: Jellyfin and Emby use 8096, and
8443 is used by many other programs (UniFi, for example), and Yomi is meant to run next to
them. The port is open from the start, also before an address for the TVs is chosen (then it
serves plain http only). If the port is taken, the server stops at startup with a message that
names the port and the setting (`YOMI_PORT`) to change.

**From outside the home network.** One rule decides whether a request comes from outside.
A client is local when its address is loopback, private, link-local or 100.64.0.0/10
(Tailscale) (not in [VPS mode](/docs/{{version}}/vps): there only loopback is local); from a proxy in `YOMI_TRUSTED_PROXIES` the client that `X-Forwarded-For` names
counts. The rule fails closed behind a proxy: a request with `X-Forwarded-For` or
`Forwarded` from a peer that is not in `YOMI_TRUSTED_PROXIES` comes through an unknown
proxy and counts as outside, and so does a request from a trusted proxy without a usable
`X-Forwarded-For`. With an [own address](/docs/{{version}}/custom-url), a request whose `Host` is the custom
URL's host counts as outside whatever the peer: it came through your proxy, which usually
sits on the home network itself. A request from outside:

- must use https: plain http gets `403 https_required`, so a router forward straight to the
  port never takes passwords in the clear. The one exception is the custom URL's host, where
  your proxy already did the https;
- gets `403 internet_off` while internet access is off: before an address is chosen, and with
  Yomi Connect until [Reachable over the internet](/docs/{{version}}/remote-access) is on (an own
  address leaves this to your proxy);
- never reaches the admin screen or the admin API: `403 admin_lan_only`, unless *Admin screen
  from outside* (*Beheer van buitenaf*) is on (only changeable from the home network).

To reach the admin screen through a proxy at home, list that proxy in
`YOMI_TRUSTED_PROXIES`, let it send `X-Forwarded-For` and use a name other than the custom
URL's host (the IP address, or a name in `YOMI_ADMIN_HOSTS`).

- **Bridge network:** change the *host* port in the container settings (the *Yomi* port
  entry); keep the container port as it is. On Linux, Docker normally
  keeps the client's own address (iptables), but connections passed on by Docker's
  userland proxy, and traffic that loops back through the router, arrive from the bridge
  gateway, a local address. The admin screen (and the rest while internet access is off)
  then counts them as local, so forward only the one port, and only with internet access on.
- **Host network (the default):** set the `YOMI_PORT` variable. The WebUI link in the template
  always points to 8098, so open the admin screen on your own port by hand.
