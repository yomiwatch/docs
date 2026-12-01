# Pairing

- [Introduction](#introduction)
- [Pairing from the web version](#pairing-from-the-web-version)

<a name="introduction"></a>
## Introduction

1. The TV app shows a 6-character code.
2. Enter that code on the *Devices* page of the admin screen (or during the first start).
   That calls `POST /admin/api/v1/devices/claim` with
   `{"code":"ABC123"}` (add `"householdId"` when you have more than one household; the
   TV joins that household and only sees its profiles). On the *Devices* page you can also
   lock the TV to one profile of that household (`"lockedProfileId"`; *All profiles* is the
   default); the list of TVs shows which profile a TV is locked to and who paired it (an
   administrator, or later a user). The server first checks whether
   it is a local code (then the TV talked to the server directly). Otherwise the server
   claims the code at Yomi Connect.
3. The TV gets the server address, fetches a device token and shows the profiles.

A code is bound to the TV that asked for it. The TV makes a secret, sends only its hash
when it asks for the code (to the server directly, or through Yomi Connect, which hands it
to the server that claims the code), and must show the secret itself when it exchanges the
approved code. Someone who only saw the code on the screen can therefore not take the TV's
place by exchanging it first. Codes from older TV apps carry no hash and are exchanged as
before.

You remove a paired device with *Unpair* on the *Devices* page
(`DELETE /admin/api/v1/devices/{id}`).

<a name="pairing-from-the-web-version"></a>
## Pairing from the web version

Users pair their own TVs, without an administrator and without a password:

- **Typing the code.** In the web version, *Account → Devices* (`/account/devices`) has a
  *Pair a TV* card with six boxes for the code (`POST /api/v1/web/devices/claim`). The TV
  joins the user's household. For a user who has a single profile, the TV is locked to that
  profile; the card says so, and also that the TV asks for the PIN when the profile has one.
  The *Paired devices* list then shows the TV with *Unpair*. Only a household manager can lock
  or unlock TVs (the profile select).
- **The QR code.** The TV's pairing screen also shows a QR code of
  `https://connect.yomi.watch/p/<code>`. A phone camera opens Yomi Connect's pairing page,
  which lists the servers this browser has used before. Choosing one, or typing its address,
  opens `<server>/web/pair?code=<code>`. That lands on the pairing card with the code filled in
  (after signing in, when needed). *Scan QR code* on the card reads the code with the camera
  inside the web version (the browser's `BarcodeDetector`, or else the `qr-scanner` library).

In `web/app/e2e`, `smoke.spec.ts` also walks through this path against the real server. A
profile-only user opens `/web/pair?code=…` while signed out, signs in, and pairs the TV
without a password. The TV, a plain `fetch` client there, then sees only that profile, locked.
After *Unpair*, its device token gets `401`. `qr.spec.ts` renders the TV's QR code (the shared
generator `yomi-tv/src/core/qr.ts`) in Chromium and decodes it with `qr-scanner`.
`connect.spec.ts` builds and starts the sibling `yomi-connect` checkout (or `YOMI_CONNECT_DIR`)
with in-memory DNS on a local port. It then opens `/p/K7MQ2F`, `/go` and a refused
`/remember` under their CSP, and fails on any console error or CSP violation. It is skipped
without that checkout or without `go`.
