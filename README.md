# Chrome: Encrypted ClientHello off (macOS)

A macOS configuration profile that turns off Encrypted Client Hello (ECH) in Google Chrome. It sets one Chrome
policy, `EncryptedClientHelloEnabled`, to `false`.

Use it if Chrome shows **ERR_CONNECTION_RESET** ("This site can't be reached. The connection was reset.") at random
on sites behind Cloudflare, because your network blocks ECH.

## Check that this is your problem

In Terminal. These commands only read:

```sh
curl -sS https://crypto.cloudflare.com/cdn-cgi/trace | grep sni
curl -sS https://cloudflare-ech.com/cdn-cgi/trace | grep sni
```

If the first prints `sni=plaintext` and the second prints `Connection reset by peer`, your network blocks
`cloudflare-ech.com`, the name Chrome shows when it uses ECH on Cloudflare sites.

## What it changes

One setting, for Google Chrome only: `EncryptedClientHelloEnabled` = `false`. It applies to every Chrome profile on
the Mac. Read [chrome-ech-off.mobileconfig](chrome-ech-off.mobileconfig) before you install it. It isn't signed, so
that you can read it here, and macOS shows it as unverified.

## Install

1. Download `chrome-ech-off.mobileconfig`.
2. Open System Settings, then General, then Device Management.
3. Click **+**, choose the file, and install it. macOS asks for your password.
4. In Chrome, open `chrome://policy` and click **Reload policies**. `EncryptedClientHelloEnabled` shows `false`.

## Undo

In Device Management, select **Chrome: Encrypted ClientHello off** and click **−**. Then reload Chrome's policies.

## What you give up

Chrome sends the website's name in plain text again, as it did before ECH.
