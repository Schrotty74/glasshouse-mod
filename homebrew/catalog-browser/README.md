# Homebrew Channel catalog browser mod 1.1.1

A frontend modification for **Homebrew Channel 0.8.0** on a rooted LG TV. It adds:

- **Updates (count):** entries whose catalog version is newer than the installed version. Multiple sources for one app count as one update.
- **Installed / All apps:** show installed catalog apps or every catalog entry.
- **Newly discovered:** catalog entries first seen since the previous app visit. The first launch records a baseline; it does not mark every app as new. A version change alone is an update, not a new app.
- **Search:** match an app title, app ID or catalog name.
- **Catalog filter** and **A-Z / Z-A sorting**.

All apps keeps entries from different catalogs. Installed and Updates show one row per app ID, choosing the highest available version among matching catalogs. The round controls stay on the right, with search on the left. Installed status is checked through the existing Homebrew service. Older catalog versions are not advertised as updates.

The mod replaces only the Homebrew app's `index.html`. Its existing root service, startup hooks, app ID and repository settings stay in place. Discovery history is stored under the separate `catalogBrowserSeen.v1` localStorage key. An official Homebrew app update can replace this frontend; this installer refuses versions other than 0.8.0.

## Install the IPK

Download the [IPK](https://github.com/Schrotty74/glasshouse-mod/releases/download/v0.149.1/Homebrew-Channel_0.8.0_Catalog-Browser-Mod-1.1.1_all.ipk) ([SHA-256](https://github.com/Schrotty74/glasshouse-mod/releases/download/v0.149.1/Homebrew-Channel_0.8.0_Catalog-Browser-Mod-1.1.1_all.ipk.sha256)). It replaces the existing Homebrew Channel app because the app ID stays the same.

## Install the frontend only

Download and extract [homebrew-catalog-browser-mod_1.1.1.zip](https://github.com/Schrotty74/glasshouse-mod/releases/download/v0.149.1/homebrew-catalog-browser-mod_1.1.1.zip) on a computer. In Terminal, enter the extracted folder, replace `TV_IP` with the TV's address and copy these files:

```sh
ssh root@TV_IP 'mkdir /tmp/hbc-catalog-browser-mod'
scp -O index.html.gz index.html.gz.sha256 install.sh restore.sh root@TV_IP:/tmp/hbc-catalog-browser-mod/
ssh -t root@TV_IP 'sh /tmp/hbc-catalog-browser-mod/install.sh'
```

The script verifies the compressed file's SHA-256, checks Homebrew version 0.8.0, saves the previous frontend once and installs the mod. It closes Homebrew if it is running and leaves the active TV input alone. Open Homebrew manually when ready. The app does not need a TV reboot.

After installation, remove the uploaded installer and payload:

```sh
ssh root@TV_IP 'rm -f /tmp/hbc-catalog-browser-mod/index.html.gz /tmp/hbc-catalog-browser-mod/index.html.gz.sha256 /tmp/hbc-catalog-browser-mod/install.sh /tmp/hbc-catalog-browser-mod/restore.sh; rmdir /tmp/hbc-catalog-browser-mod'
```

The saved frontend remains at:

```text
/media/developer/apps/usr/palm/applications/org.webosbrew.hbchannel/index.html.pre-catalog-browser-0.8.0
```

To restore it later, upload `restore.sh` again and run it on the TV:

```sh
ssh root@TV_IP 'mkdir /tmp/hbc-catalog-browser-mod'
scp -O restore.sh root@TV_IP:/tmp/hbc-catalog-browser-mod/
ssh -t root@TV_IP 'sh /tmp/hbc-catalog-browser-mod/restore.sh'
ssh root@TV_IP 'rm -f /tmp/hbc-catalog-browser-mod/restore.sh; rmdir /tmp/hbc-catalog-browser-mod'
```

Restoring the frontend retains catalog settings and discovery history.

## Original project

This mod is based on the [official Homebrew Channel](https://github.com/webosbrew/webos-homebrew-channel) by webOSBrew. The original download is not required when using the mod IPK.

## Rebuild from source

`source.patch` applies to [webosbrew/webos-homebrew-channel](https://github.com/webosbrew/webos-homebrew-channel) commit `18932f07c5ac74b5638b99c5e6889ea540760511`. The frontend remains ES5. Use Node 20, as the upstream Enyo build tools rely on APIs removed from newer Node versions.

```sh
git clone --recursive https://github.com/webosbrew/webos-homebrew-channel.git
cd webos-homebrew-channel
git checkout 18932f07c5ac74b5638b99c5e6889ea540760511
git submodule update --init --recursive
git apply /path/to/source.patch
npm ci
node tools/test-catalog-browser.js
npm run build -- --production
```

The result is `dist/index.html`. This package uses only that frontend, not the service files emitted or copied by the build. The original project is maintained by webOSBrew; this modification is distributed separately by the Glasshouse Mod fork. Component licenses are in `licenses/`.

## Validation

Built from the official Homebrew Channel v0.8.0 tag. The original filter patch applies without changes to the frontend source. The production bundle parses as ES5. The helper tests and a local browser test with fixture data passed for updates, installed and newly discovered views, catalog filtering, reverse sorting, duplicate app handling, live search and toolbar layout at 720p and 1080p. Installer and restore were tested against a simulated TV filesystem. The owner confirmed this version on their LG.
