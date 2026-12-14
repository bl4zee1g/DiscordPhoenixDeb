# [Discord Phoenix Deb](https://github.com/bl4zee1g/DiscordPhoenixDeb)

A tool to get a working Discord Phoenix build for desktop and Android.

It downloads Phoenix from Discord's server, then applies a patch to remove the account access gate. The Phoenix build is otherwise identical to the official Discord release, apart from a small compatibility provider that restores Android rich presence (Discord's RPC service still reads a cache the Phoenix client no longer fills on fresh installs).

## Linux builds

This repository publishes the patched Linux x64 desktop app as a Debian package and a tarball. A GitHub runner checks Discord every hour and creates a release when the Linux build changes. Tags look like `v2.0.101081`.

Install the Debian package with:

```sh
sudo apt install ./discord-phoenix_<version>_amd64.deb
```

The tarball contains the extracted app directory; run `DiscordDevelopment` from it.

Android releases live in [DiscordPhoenixPatcher](https://github.com/bl4zee1g/DiscordPhoenixPatcher).

Please do check out the [original repository](https://github.com/Vendicated/DiscordPhoenixPatcher) to see how exactly the patching and stuff works.
