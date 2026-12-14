# Elytra privacy guide

## Local use

Elytra starts with online Sync disabled. Editing, previewing, recording and applying local proportions do not require an Elytra account or an internet connection to a Sync server. Elytra has no analytics or crash upload service. Dalamud and GitHub handle repository checks, icon requests and downloads independently of the plugin. Those requests can expose your IP address and request metadata to GitHub.

Elytra stores data in its Dalamud plugin configuration directory.

| File | Contents |
| --- | --- |
| `proportions.json` and `library.json` | Local proportions, named looks and favorites. These are readable local files. Preset codes are encoded, not encrypted. |
| `online-sync.txt` | An opt-in marker shared across characters on this installation. |
| `pairs-*.dat` | Saved character names, home world IDs, private pair codes, nicknames and pause states. Protected with Windows DPAPI per character. The filename uses a hash of the owner's identity. Protection on Wine depends on the prefix and is not a guarantee against access by other programs on the same account. |
| `elytra-*.csv` | Only exported on request. Includes timing, transforms, positions, pose measurements and fingerprints. Treat these files as private. |

The manual code and preset tools use the clipboard when you click their buttons. Clipboard history or cloud sync can keep copies. Never post a private pairing code. Local Dalamud logs may contain render counters, plugin errors and diagnostic messages. Review logs and screenshots before sharing.

## Optional sharing

**Enable online Sync** allows Live to reconnect saved, unpaused friends while they are nearby. This preference applies across characters. The friends list and request screen listen for requests in Live. Closing the window does not stop existing pairs. An invitation can continue for up to 90 seconds, with a brief delivery retry after confirmation.

- The plugin uses [EMQX's public test broker](https://www.emqx.com/en/mqtt/public-mqtt5-broker) over TLS on port 8883. Availability is not guaranteed. The broker sees your IP address, connection times, topics, message sizes and traffic patterns. Public topics may be observed or interfered with by others.
- Request routing uses hashed addresses derived from character name, home world and in-game entity ID. These are pseudonyms. Someone who knows the inputs can match an address. Request traffic includes public key material and protocol data. The broker cannot verify a player's identity.
- The request exchanges ephemeral keys. Compare the seal with the intended person through another trusted channel before confirming. Decline unsolicited requests. Manual pairing instead uses a shared secret that must stay private.
- Paired clients exchange encrypted proportions and timestamps. Partners can see and copy received settings. Elytra does not send character names in plain text, account credentials, chat messages, screenshots, mod files, the saved library or pose recordings. Profile messages use AES-GCM. Anyone with a manual code and the corresponding identities may be able to read or impersonate that pair.

## Stop or delete

Use **Privacy** to stop requests, disconnect pairs and disable automatic reconnection across reloads. Check for a warning if saving the preference fails. Use `/elytra off` to end the current Live session. A peer may display the last profile for about 12 seconds after traffic stops.

**Pause** stops one pair. **Remove pair** forgets it locally. Neither action erases another person's copy. If a code was exposed, remove or replace it on both sides. To clear local data, disable Elytra first, then delete the specific files you no longer want from the plugin configuration directory. Check backups and clipboard history separately.
