# Custom URL

Do you have your own domain with a reverse proxy and certificate (Nginx Proxy Manager,
SWAG, Caddy)? Then the pairing service can hand out that address instead of an
`yomi.direct` address:

- Choose *Own address* in the admin screen (`PUT /admin/api/v1/settings` with
  `{"addressMode": "custom", "customUrl": "https://yomi.example.com"}`); it takes effect
  right away. Or set `YOMI_CUSTOM_URL=https://yomi.example.com`: the environment variable
  always wins and makes the address read-only in the admin screen.
- The port then speaks plain **http** to your proxy: no certificate, no https on 8098. Your
  proxy provides https and forwards to `http://<server-ip>:8098`. Let the proxy send
  `X-Forwarded-For`: for the limits per address the server trusts its last element only if
  the request comes from the local network (your proxy).
- The proxy must pass the original `Host` (the default in Nginx Proxy Manager, SWAG and
  Caddy; plain nginx needs `proxy_set_header Host $host;`). Requests on the custom URL's host
  are what the server treats as coming through the proxy, so from outside: they may use plain
  http, but do not reach the admin screen (`403 admin_lan_only`) unless you turn on
  *Admin screen from outside* in *Settings* (`PUT /admin/api/v1/internet/admin`; it goes off
  again when you change the address mode). A proxy that rewrites `Host`
  to the server's IP address (or another name) is not supported and unsafe: its requests
  look like requests from the home network.
- In this mode reach the app through the custom URL or the server's IP address, not through the
  custom host name on another port (split DNS pointing `http://yomi.example.org:8098` at the
  server): that counts as proxied, and changes fail with `origin_mismatch`.
- No certificate is requested then. Pairing with a code keeps working.
- If your proxy runs in a Docker network rather than on the local network, also set
  `YOMI_TRUSTED_PROXIES` (below).

Against DNS rebinding, browser requests are only answered on known names (otherwise
`403 host_not_allowed`): the admin screen and its API, the web version's pages,
`/api/v1/web/...` and every request with the user cookie. The TVs' bearer-token API answers
on any name. Known are IP addresses, names without a dot (`tower`), `.local` names, the host
of the custom URL, the Yomi Connect names and the names in `YOMI_ADMIN_HOSTS` (separated by
commas). The Yomi Connect LAN name (`lan.<id>.yomi.direct`) is for the TVs only: the admin
screen, the web version and their APIs answer `403 wrong_address` there. Put a name in `YOMI_ADMIN_HOSTS` when:

- you reach the admin screen under your own name (through a proxy at home, for example);
- browsers use a second name for the server, such as a Tailscale address
  (`nas.tailXXXX.ts.net`).
