<p align="center"><img src="icon.png" width="88" alt=""></p>
<h1 align="center">Elytra</h1>
<p align="center">An experimental character proportions editor for Dalamud, by Wes.</p>

Fine-tune proportions, compare changes against the original skeleton and save your favorite looks. Live edits work locally. You can also opt in to share proportions with friends nearby.

## Install through Dalamud

1. If you tested a development build, disable it and remove its Dev Plugin Location first. Keep your existing configuration.
2. Open `/xlsettings` → **Experimental** → **Custom Plugin Repositories**. Add this URL, enable it and save.

   ```text
   https://raw.githubusercontent.com/Wes-Oliver/Elytra/main/repo.json
   ```

3. Open `/xlplugins`, search for **Elytra** and install it. Open `/elytra` in game.

Keep the repository enabled for updates. For automatic installation, allow automatic updates for Elytra in Dalamud. If your settings only notify you or only update the main repository, use the plugin installer to update manually. The development build does not update through this feed.

### Moved from WesleyLvr/Elytra

This repository moved from `WesleyLvr/Elytra` to `Wes-Oliver/Elytra`. It is the same plugin, author, versions and packages. If you added the old URL, Elytra keeps working while GitHub redirects the old address, but that redirect is not guaranteed to last. To switch:

1. In **Custom Plugin Repositories**, add the new URL above, enable it and save.
2. In `/xlplugins`, disable Elytra, delete it and install it again from the list. Dalamud ties an installed plugin to the URL it came from, so this is what moves updates to the new address. Your settings and saved looks are kept unless you also choose to delete the plugin's data.
3. Remove the old `WesleyLvr` URL and save.

## First steps

- `/elytra shape` opens the editor. Use **Apply live** to see your changes in the world. Hold Space in the focused editor to compare.
- `/elytra live` starts Live. Closing the editor leaves Live running.
- `/elytra off` stops Live and disconnects sharing.
- `/elytra sync` opens the optional [online features](PRIVACY.md). **Online Sync starts off**, including after upgrading from older development builds.

## Add a friend

Stand nearby, enable online Sync and turn on Live on both clients. The recipient keeps the friends list open. The sender targets the recipient and selects **Add friend → Send request**.

Compare all eight characters of the seal through a trusted chat. Decline unexpected requests or mismatches. The sender selects **Confirm match & share** and the recipient selects **Accept & share**. Uncheck **Remember this friend** for a temporary pair. Saved pairs reconnect when nearby in Live with sharing enabled.

## Before you install

This is an unofficial alpha. Native animation changes can be affected by game updates or other plugins and can cause crashes. Back up your settings. [Square Enix prohibits third-party tools](https://na.finalfantasyxiv.com/lodestone/topics/detail/68f4c4d3bdea34f732ee8db3425122b8b8d6ec3b) and may take action against accounts that use them.

Only add repositories you trust. An update can run new code in your game. This repository distributes compiled packages and documentation only. Each version includes a SHA-256 checksum and the license notices for its bundled dependencies.
