# Rotary for Business – website plugin

This repository holds the latest release of the **Rotary for Business – Core** WordPress plugin used on rotary4business.co.za.

| File | What it is |
| --- | --- |
| `r4b-core.zip` | The plugin, ready to upload in wp-admin |
| `r4b-core.json` | Version information that the live site reads to update itself |

## Automatic updates (from version 1.0.5)

The live site checks `r4b-core.json` in this repository about twice a day. When the version in it is newer than the one installed, WordPress downloads `r4b-core.zip` from here and installs it automatically.

To publish a new version, upload **both** files here (Add file → Upload files → Commit changes). Upload the zip first, then the json. The json's `version` must match the version inside the zip.

Version 1.0.5 must be installed by hand once (Plugins → Add New Plugin → Upload Plugin → Replace current with uploaded), because earlier versions do not have the updater. After that, updates are automatic.

To force a check: wp-admin → Rotary for Business → Settings → Updates → "Save and check for updates now".
