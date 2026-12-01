# Behind a Reverse Proxy

If Yomi runs behind a reverse proxy, tell Yomi the proxy's address. Otherwise every visitor
seems to come from the proxy and they share one limit: ten wrong passwords from anyone lock
you out too.

Set `YOMI_TRUSTED_PROXIES` to the proxy's addresses or networks, separated by commas. For a
proxy container in a Docker network:

```
YOMI_TRUSTED_PROXIES=172.18.0.0/16
```

Only name addresses that really are your proxy: whatever connects from them can choose the
visitor address Yomi sees.

The proxy must send the `X-Forwarded-For` header. Without `YOMI_TRUSTED_PROXIES`, requests
through the proxy count as [from outside](/docs/{{version}}/network#ports), so the admin screen
refuses them. With your own domain, also see [Custom URL](/docs/{{version}}/custom-url).
