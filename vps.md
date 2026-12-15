# VPS or Seedbox

- [What you need](#what-you-need)
- [Install](#install)
- [What is fixed on a VPS](#what-is-fixed-on-a-vps)
- [Troubleshooting](#troubleshooting)
- [Details](#details)

For when you have no server at home: a rented VPS, or a seedbox with your media on it.

<a name="what-you-need"></a>
## What you need

- **Root** on the machine. Shared seedboxes without root (several customers on one machine)
  are not supported.
- A public IPv4 address. An IPv6-only VPS does not work.
- Port 8098 (or your `YOMI_PORT`) open for TCP in the provider's firewall. This is often a
  separate setting in the provider's control panel, apart from `ufw` on the machine.
- With Docker: `network_mode: host`, as in the [compose file](/docs/{{version}}/docker).
- At least 2 GB of memory if 4K films must be converted. With 1 GB, copying films and
  converting up to 1080p works, but 4K conversion is stopped for lack of memory.

<a name="install"></a>
## Install

1. Install Yomi as described in [Linux binary](/docs/{{version}}/linux) or
   [Docker Compose](/docs/{{version}}/docker). Do **not** open the admin screen on
   `http://<ip>:8098`: from outside, plain http is refused, so no password crosses the
   internet unprotected.
2. Wait a minute or two. Yomi gets a secure address (`<id>.yomi.direct`) through Yomi Connect
   and checks that it can be reached from the internet.
3. Find the setup link in the log:

   ```sh
   journalctl -u yomi-server | grep "setup link" | tail -n 1     # binary
   docker compose logs | grep "setup link" | tail -n 1           # Docker
   ```

   The log keeps the links of earlier starts too; only the last one works.

   It looks like `https://<id>.yomi.direct:8098/admin/?setup=<token>`.
4. Open the link and create the first administrator
   ([First start](/docs/{{version}}/first-start)).

The setup link is secret: do not share it. It works only until the first administrator
exists, and is new every time the server starts.

<a name="what-is-fixed-on-a-vps"></a>
## What is fixed on a VPS

On a VPS everyone is outside, including you. So *Reachable via the internet* and *Admin
screen from outside* are always on: use a strong password. The address starts as *Automatic
via Yomi Connect*; you can switch to an [own address](/docs/{{version}}/custom-url) later, but
a wrong address locks you out of the admin screen. After a change of address in *Settings →
Network*, the admin screen opens at the new address; sign in there again.

<a name="troubleshooting"></a>
## Troubleshooting

No setup link in the log? Look at the lines before it:

- *"waiting for Yomi Connect to reach this server from the internet"* keeps coming back: the
  port is closed. Open it in the provider's firewall. Yomi checks again within 15 minutes.
- *"Yomi Connect does not support VPS hosting yet"*: wait for an update of Yomi Connect.

To get in without the setup link, use an SSH tunnel from your own computer:

```sh
ssh -L 8098:127.0.0.1:8098 user@vps
```

Then open `http://127.0.0.1:8098/admin/`.

<a name="details"></a>
## Details

**Clouds with a private address** (AWS, GCP, Azure, Oracle): the machine has a private
address behind the public one, so Yomi thinks it is on a home network. Set
`YOMI_HOSTING=public` (in `/etc/yomi/yomi.env`, or as an `environment` line in the compose
file). Do not combine it with `YOMI_ADVERTISE_IP`: the server then refuses to start.

**Home machine directly on the internet:** set `YOMI_HOSTING=home` to switch VPS mode off.
A set `YOMI_ADVERTISE_IP` also keeps Yomi in home mode.

**Docker bridge network:** Yomi cannot detect the VPS. Use host networking.

**Your own domain** instead of `yomi.direct`: put a reverse proxy (for example Caddy) on the
VPS in front of Yomi and set `YOMI_CUSTOM_URL=https://yomi.example.com` (in
`/etc/yomi/yomi.env`, or as an `environment` line in the compose file); see
[Custom URL](/docs/{{version}}/custom-url). Yomi then requests no certificate and the admin
screen only answers on your address (or through the SSH tunnel). Pairing with a code still goes
through Yomi Connect. The rest of this page still applies and the setup link uses your address.
Leave `YOMI_TRUSTED_PROXIES` empty: see [Behind a Reverse Proxy](/docs/{{version}}/reverse-proxy).
Yomi under a subpath (`https://domain/yomi`) is not supported.
