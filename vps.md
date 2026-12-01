# VPS or Seedbox

For when you have no server at home: a rented VPS, or a seedbox in a data center with your
media on it, such as a server set up with [swizzin](https://swizzin.ltd/). You need **root**
on the machine. Shared seedboxes without root (several customers on one machine) are not
supported.

Requirements:

- a public IPv4 address (an IPv6-only VPS does not work);
- the Yomi port (8098, or your `YOMI_PORT`) open for TCP in the provider's firewall (often a
  separate setting in the provider's control panel, apart from `ufw` on the machine);
- with Docker, `network_mode: host`, as in the [compose file](/docs/{{version}}/docker);
- at least 2 GB of memory if films have to be converted from 4K. Converting 4K needs about
  700 MB for ffmpeg alone; on a 1 GB VPS the kernel stops it, and the admin screen then
  shows the 4K speed as unknown. Copying films and converting up to 1080p works with 1 GB.

Install Yomi as described in [Installing the Linux binary](/docs/{{version}}/linux) or
[Installing with Docker Compose](/docs/{{version}}/docker), but do not open the admin
screen on `http://<ip>:8098`: from outside, plain http is refused (`403 https_required`), so
no password crosses the internet in the clear. Yomi notices that the machine has only a
public address and starts in VPS mode (the log line `hosting` says `mode=vps` and why). Then:

1. The server registers with Yomi Connect by itself and requests a certificate for
   `<id>.yomi.direct`. That usually takes a minute or two; the log says *"waiting for the
   certificate before showing the setup link"*. Right after the certificate arrives, the
   server hands Yomi Connect its address, and Connect checks from the internet that the
   server answers on its port; meanwhile the log says *"certificate obtained; waiting for
   Yomi Connect to reach this server from the internet"*, with the port and, once known, the
   result of that check (`publicCheck`, such as `timeout` or `refused`).
2. Then the log shows the setup link. Find it with:

   ```sh
   journalctl -u yomi-server | grep "setup link"     # binary
   docker compose logs | grep "setup link"           # Docker
   ```

   It looks like `https://<id>.yomi.direct:8098/admin/?setup=<token>`.
3. Open it in your browser and create the first administrator
   ([First start](/docs/{{version}}/first-start)). The link works only until that administrator exists (after that it
   just opens the admin screen, where you sign in); it is secret, never stored, and new at
   every start of the server. Do not share it.

**What is fixed in VPS mode.** Everyone is outside here, including you, so:

- the address is *Automatic via Yomi Connect* from the first start (you can switch to an
  [own address](/docs/{{version}}/custom-url) later), and *Reachable over the internet* is on, with the
  public port equal to `YOMI_PORT`: there is no router and no port forwarding;
- *Admin screen from outside* is on, because otherwise you would lock yourself out. The
  protection stays: https only, and sign-in rate limits and lockouts, so use a strong
  password. Changing either setting gives `409 vps_fixed`;
- *Not set up* is not offered for the address: it would switch internet access off and
  lock everyone out (`PUT /settings {"addressMode":"unset"}` gives `409 vps_fixed`). Before
  switching to an own address Settings asks first: a wrong URL makes the admin screen
  unreachable from outside;
- only loopback counts as local. Private, Docker and Tailscale addresses count as outside,
  because on a VPS they are other containers or machines, and none of them may create the
  first administrator without the setup link.

**Clouds with NAT** (AWS, GCP, Azure, Oracle) give the machine a private address with the
public IP in front of it, so Yomi sees a home network. Set `YOMI_HOSTING=public` (in
`/etc/yomi/yomi.env`, or as an `environment` line in the compose file). The opposite,
`YOMI_HOSTING=home`, switches VPS mode off, for example for a home machine that is directly
on the internet. `public` cannot be combined with `YOMI_ADVERTISE_IP`: the server refuses
to start. With `auto`, a set `YOMI_ADVERTISE_IP` keeps home mode (a server that reaches its
TVs over WireGuard, a provider's private network or a second network card stays as it was). With Docker's bridge network Yomi sees a 172.x address and detects nothing, so use
host networking.

**Does it not work?** Look at the log lines above: the admin screen cannot be opened before
the setup link appears. When the log keeps saying *"waiting for Yomi Connect to reach this
server from the internet"* with `publicCheck` `timeout` or `refused`, the port is closed:
open it in the provider's firewall (Yomi Connect then checks again within a quarter of an
hour). If your Yomi Connect is older than this version, the log says "Yomi Connect does
not support VPS hosting yet" (`vps_unsupported`), and so does the admin screen later; wait
for an update of the pairing service. As a way in without the setup link you can use an SSH tunnel:
`ssh -L 8098:127.0.0.1:8098 user@vps`, then open `http://127.0.0.1:8098/admin/`. Loopback
counts as local, so this works without a token.

**Your own domain** instead of `yomi.direct`: put a reverse proxy in front of Yomi and use
[Custom URL](/docs/{{version}}/custom-url). The server then makes no contact with Yomi Connect, but the
other VPS rules above hold, and the setup link uses your URL. Serving Yomi under a subpath
(`https://domain/yomi`) is not supported.
