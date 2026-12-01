# Forgot Your Password?

First ask a server administrator (or, for a user, the household's manager): they can
give you a password link (`POST /users/{id}/password-link`) to choose a new password.

If you are the only administrator (or none of them can sign in), open the console of the
container in Unraid (Docker tab, click the container icon, **Console**) and run it there.
It needs no extra flags or variables, and works for every user:

```sh
yomi-server reset-password <username>
```

It prints a new temporary password and the address to sign in with it,
`http://<server-ip>:8098/web/login` (the IP from `YOMI_ADVERTISE_IP`). Sign in there and
choose your own password (opening the admin screen with the temporary password leads to the
same page, `/web/new-password`): until you do, that session can only show who you are
(`GET /web/me`), change the password (`PUT /web/me/password`) and sign out; everything
else, the admin screen included, answers `403 password_change_required`. It also signs
that user out everywhere. Before the setup has made an administrator it only says to open
`/admin/` and set the server up. The command works while the server is running.
The command does not clear the sign-in lockout, which is kept in the running server. The
lockout only applies to the address the failed attempts came from (10 per username within
15 minutes): sign in from another device, wait 15 minutes or restart the container. Behind
a reverse proxy, set `YOMI_TRUSTED_PROXIES` (see [Behind a reverse proxy](/docs/{{version}}/reverse-proxy)),
or every visitor counts as the proxy's address and shares one lockout.
