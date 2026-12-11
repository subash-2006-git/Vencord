# MutualServersBadge

Vencord / Equicord plugin. Adds a mutual server count next to every member in the member list. Click the number to see the list, click a server to jump to it.

▸ Counts show instantly from the local cache, then correct themselves from the profile API

▸ Hex color field for the badge

▸ Toggle to hide the badge on bots

## Install (Windows)

```powershell
irm https://raw.githubusercontent.com/ItzMeShadow999/mutualServersBadge/main/install.ps1 | iex
```

The installer clones Vencord or Equicord if needed, drops the plugin into `src/userplugins`, builds, injects and enables it.

Unattended: set `MSB_CLIENT` (`vencord` or `equicord`), `MSB_DIR` and `MSB_YES=1` before running.

## Manual

Copy `index.tsx` into `src/userplugins/mutualServersBadge/` in your Vencord or Equicord source, then:

```
pnpm build
```

Restart Discord and enable MutualServersBadge in Settings > Plugins.

## Disclaimer

Client mods are against Discord's ToS. Use at your own risk.
