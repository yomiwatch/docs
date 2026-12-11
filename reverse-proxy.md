# Behind a Reverse Proxy

With an [own address](/docs/{{version}}/custom-url) and a proxy on your home network or on the
same machine, there is nothing to set: Yomi reads each visitor's address from the
`X-Forwarded-For` header the proxy sends.

Set `YOMI_TRUSTED_PROXIES` only:

- to reach the admin screen at home through the proxy (see
  [Network](/docs/{{version}}/network#details));
- when the proxy is not on your home network or the same machine. Otherwise every visitor
  seems to come from the proxy and they share one limit: ten wrong passwords from anyone lock
  you out too.

List the proxy's addresses or networks, separated by commas. For a proxy container in a Docker
network:

```
YOMI_TRUSTED_PROXIES=172.18.0.0/16
```

Only name addresses that really are your proxy: whatever connects from them can choose the
visitor address Yomi sees.

On a [VPS](/docs/{{version}}/vps), do not list `127.0.0.1`: the SSH tunnel to the admin screen
then stops working.

The proxy must send the `X-Forwarded-For` header. With your own domain, also see
[Custom URL](/docs/{{version}}/custom-url).
