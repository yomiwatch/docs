# Custom URL

- [Set it up](#set-it-up)
- [Good to know](#good-to-know)
- [Other names for the server](#other-names-for-the-server)

Have your own domain with a reverse proxy and certificate (Nginx Proxy Manager, SWAG, Caddy)?
Then Yomi can give TVs your address instead of a `yomi.direct` one.

<a name="set-it-up"></a>
## Set it up

1. In your proxy, forward your address (say `https://yomi.example.com`) to
   `http://<server-ip>:8098`. The proxy handles https.
2. Let the proxy pass the original host name. Nginx Proxy Manager, SWAG and Caddy do this by
   default; plain nginx needs `proxy_set_header Host $host;`.
3. In *Settings → Network*, under *Address and pairing*, choose *Own address* and enter your HTTPS address.

Or set `YOMI_CUSTOM_URL=https://yomi.example.com` in the container settings (Linux binary:
`/etc/yomi/yomi.env`). That always wins and locks the field in the admin screen. A proxy
elsewhere than your home network or the server itself also needs
[`YOMI_TRUSTED_PROXIES`](/docs/{{version}}/reverse-proxy).

<a name="good-to-know"></a>
## Good to know

- Yomi requests no certificate in this mode. Pairing with a code still works.
- Visits through your address count as from outside: the admin screen only works there with
  *Admin screen from outside* on (in *Settings → Network*). It turns off when you change the address
  setting.
- Never let the proxy replace the host name with the server's IP or another name. Every visitor
  would then look like someone on your home network.
- Open Yomi through your address or the server's IP, not your host name on port 8098 (split
  DNS): changes fail there.

<a name="other-names-for-the-server"></a>
## Other names for the server

As a safety measure, the admin screen and web version only answer on names Yomi knows: IP
addresses, names without a dot (`tower`), `.local` names, your own address and the Yomi
Connect addresses (`lan.<id>.yomi.direct` is for the TV and iPhone apps only). TVs work on any name.

Add other names to `YOMI_ADMIN_HOSTS`, separated by commas, for example:

- your own name for the admin screen through a proxy at home;
- a Tailscale address (`nas.tailXXXX.ts.net`).
