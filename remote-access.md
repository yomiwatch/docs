# Reachable Over the Internet

- [Introduction](#introduction)
- [Viewers outside the home](#viewers-outside-the-home)

<a name="introduction"></a>
## Introduction

With Yomi Connect (not with an own address) the TVs and the web version can also reach the
server from outside the home, for example on a phone on the go. It is off until you turn it
on in *Settings* (`PUT /admin/api/v1/internet`).

1. Make one rule in your router (port forwarding, often under *NAT* or *Virtual servers*):
   **TCP, external port 8098 → the server's LAN address (shown in Settings, e.g.
   `192.168.1.10`), port 8098**. Forward only this one port.
   With `YOMI_PORT` set, forward to that port instead.
2. Check it in *Settings* (`POST /admin/api/v1/internet/check`): Yomi Connect tries to reach
   the server from the internet, and the server tries to reach itself through its public
   address.
3. Turn it on. Yomi Connect first checks that this Yomi server answers on your public IP
   address and the external port (it connects there, needs the server's certificate and
   asks `GET /api/v1/connect-proof` for a signature with the server's Connect key), then
   points `<id>.yomi.direct` at your public IP address (and keeps it up to date when that
   changes, checking again on every change and once a day); `lan.<id>.yomi.direct` keeps
   pointing at the LAN address, so TVs at home keep the short way. Until the check passes
   the name stays on the LAN address and Settings says why (the port is closed, nothing
   answers, another device answers, ...). This keeps the names under `yomi.direct` from
   being used for anything but Yomi servers; report abuse to abuse@yomi.watch.

Another external port (for example 443) works too, but the address then becomes
`https://<id>.yomi.direct:<port>` (without `:443`), so invitations and password links given
out before no longer work: Settings shows how many are still open, to share again. If the
check says the server cannot reach itself through its public address, your router does not
do *NAT loopback*: TVs keep working, but at home the web version does not open through the
internet address. Some connections have no public IPv4 address of their own (CGNAT,
DS-Lite); Yomi Connect then reports `no_public_ip` and internet access cannot work.

**Turning it off:** also remove the port forwarding rule from your router. Turning it off
points `<id>.yomi.direct` back at the LAN address, and the port then answers only local
addresses (home network, VPN, Tailscale): any other client gets `403 internet_off` (after
the TLS handshake, so a TV outside the home shows a clear message). That covers a forgotten
rule, but the router rule is the real switch: without it nothing from outside reaches the
server at all. With Docker's bridge network, connections that Docker's userland proxy
passes on (or that loop back through the router) arrive with a local address and are
served.

Switching to an own address or to *not set up* turns internet access off too: first Yomi
Connect is told to point `<id>.yomi.direct` back at the LAN address, then Connect stops.
Coming back to Yomi Connect does not turn it on again by itself. Remove the router rule
then as well.

While internet access is on, the web address keeps the external port you set, also right
after a restart and while Yomi Connect is not reachable or refuses an update for a moment;
Settings shows whether Connect confirmed it. Only when Connect reports `no_public_ip` does
the address go back to the internal port.

While it is on, the web version and the TV API answer from outside over https only (plain
http gets `403 https_required`); the admin screen and its API stay on the home network
(`403 admin_lan_only`, see [Ports](/docs/{{version}}/network#ports)) unless you turn on *Admin screen from outside*
in *Settings* (`PUT /admin/api/v1/internet/admin {"enabled": true}`). That switch lets anyone
who knows the address try to sign in to the admin screen, so use a strong password. It is
off by itself, available with an own address and with Yomi Connect while internet access is on, and goes off again when you turn
internet access off or change the address mode (Yomi Connect, own address, not set up).

<a name="viewers-outside-the-home"></a>
## Viewers outside the home

At home nothing changes: TVs and browsers on the home network (and VPN, Tailscale, and a
router that loops back with the server's own public IP as the source) get the original as
before. A viewer outside the home shares your upload. Fill in your upload speed in
*Settings* (`uploadMbps`, from a speed test): remote streams together then use at most 80 %
of it. A newcomer gets what is left, running streams keep their quality, and with less left
than the lowest step it still gets 360p. A stopped stream frees its share at once; a paused
one keeps it until the server stops the idle session. A source that fits is copied
unchanged, otherwise it is transcoded to the highest step that fits: 1080p (8 Mbit/s),
720p (4), 480p (1.8) or 360p (0.9), plus audio. The app also sends the speed it measured
(`bandwidthKbps`); 80 % of that is a limit too, also when no upload speed is filled in
(without either there is no limit). Remote video transcodes together use at most one slot
fewer than *Transcodes at the same time (max.)* (`maxTranscodes`), so one stays free for
the home (with a maximum of 1 they may use that one); a remote request that would need
another gets `503 transcoder_busy`.
