# Behind a Reverse Proxy

Limits and the sign-in lockout count per client address. Behind a reverse proxy every
request seems to come from the proxy, so all visitors would share one limit: someone who
types a wrong password ten times would lock you out too. Name your proxy in
`YOMI_TRUSTED_PROXIES`, as addresses or networks separated by commas, for example
`YOMI_TRUSTED_PROXIES=172.18.0.0/16` for a proxy container in that Docker network.

For requests from those addresses the server reads `X-Forwarded-For` (admin API and TV
API). It reads the list from the right and takes the first address that is not itself a
trusted proxy; anything left of that can be made up by the client and never counts.
Without the setting, a request that carries `X-Forwarded-For` counts as from outside (see
[Ports](/docs/{{version}}/network#ports)): the admin screen refuses it with `403 admin_lan_only`, plain http gets
`403 https_required` and, while internet access is off, everything gets
`403 internet_off`. For the limits per address on the TV API it then counts only as
described under [Custom URL](/docs/{{version}}/custom-url). Only name addresses that really are
your proxy: whoever connects from them can choose the address the server sees.
