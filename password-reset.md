# Forgot Your Password?

- [Ask an administrator](#ask-an-administrator)
- [Reset it from the console](#reset-it-from-the-console)
- [Locked out after wrong passwords](#locked-out-after-wrong-passwords)

How to get back into Yomi when you forgot your password.

<a name="ask-an-administrator"></a>
## Ask an administrator

Ask a server administrator (or, for a user, the household's manager) for a *Password link*.
They make one on the *Users* page.

<a name="reset-it-from-the-console"></a>
## Reset it from the console

For when no administrator can sign in. It works for every user, while the server runs.

1. In Unraid, open the *Docker* tab, click the Yomi container icon and choose **Console**.
2. Run:

   ```sh
   yomi-server reset-password <username>
   ```

3. Sign in with the temporary password it prints, at `http://<server-ip>:8098/web/login`.
4. Choose your own password.

This also signs the user out on every device.

<a name="locked-out-after-wrong-passwords"></a>
## Locked out after wrong passwords

After 10 wrong passwords in 15 minutes, Yomi blocks that device for a while. A password reset
does not lift this. Sign in from another device, wait 15 minutes or restart the container.

Behind a reverse proxy, set [`YOMI_TRUSTED_PROXIES`](/docs/{{version}}/reverse-proxy), or all
visitors share one block.
