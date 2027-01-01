# Satellite Sim — Jellyfin plugin repository

This repository is the [Jellyfin plugin repository](https://jellyfin.org/docs/general/server/plugins/)
feed for **Satellite Sim**, a virtual satellite TV plugin (genre stations, random episode
rotations, funny station names, station cover art, a satellite-style schedule screen in the
dashboard menu, no ads).

## Install in a minute

1. In Jellyfin, open **Dashboard → Plugins → Repositories** and click **+**.
2. Give it a name (for example `Satellite Sim`), paste this repository URL and save:

   ```
   https://raw.githubusercontent.com/teelwood/satellitesim-plugins/main/manifest.json
   ```

3. Open the **Catalog** tab, find **Satellite Sim** and click **Install**.
4. Restart Jellyfin. **Dashboard → Plugins** now lists **Satellite Sim** as *Active*.
5. Open **Dashboard → Plugins → Satellite Sim**, pick how many stations you want, press
   **Save settings**, then **Generate new lineup**, then **Refresh TV Guide**.
6. In any Jellyfin client open **Live TV → Guide**, pick a station and press play.

Works with **Jellyfin 12.x** and **Jellyfin 10.11.x**: the repository carries a build for
each, and Jellyfin installs the one that matches its version.

## What is in this repository

| File | What it is |
|---|---|
| `manifest.json` | The Jellyfin plugin repository manifest (what you paste into Repositories). |
| `satellitesim-1.3.0.0-jf12.4.zip` | Plugin package for Jellyfin 12.x (net10.0 build, targetAbi 12.4.0.0). |
| `satellitesim-1.3.0.0-jf10.11.zip` | Plugin package for Jellyfin 10.11.x (net9.0 build, targetAbi 10.11.0.0). |

Jellyfin verifies each package against the MD5 checksum in `manifest.json` before installing it.

Full documentation (settings, how it works, troubleshooting): the source repository
`teelwood/jellyfin-plugin-satellitesim` (private).
