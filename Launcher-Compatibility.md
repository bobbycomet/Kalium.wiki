# Kalium Launcher Compatibility Wiki  
**Native Steam · Flatpak / Snap Steam · Heroic (GOG / Epic) · Bottles**

**Audience:** Users who want Mod Organizer 2 (MO2) working reliably on Linux via Kalium.  
**Last updated:** 2026-09

---

## Support Matrix (read this first)

| Platform              | Detection | MO2 Host       | Game Binding     | NXM | Backpatch |
|-----------------------|-----------|----------------|------------------|-----|-----------|
| **Native Steam**      | ✅         | ✅ First-class | ✅ Automatic     | ✅   | ✅         |
| Flatpak Steam         | ✅         | ❌             | 🟡 Manual / auto | 🟡  | ❌         |
| Snap Steam            | ✅         | ❌             | 🟡 Manual / auto | 🟡  | ❌         |
| Heroic (GOG / Epic)   | ✅         | ❌             | 🟡 Manual / auto | 🟡  | ❌         |
| Bottles               | ✅         | ❌             | 🟡 Manual / auto | 🟡  | ❌         |

**Important:**  
Non-Steam platforms (and sandboxed Steam variants) can **provide game installations** to Kalium.  
Kalium’s **MO2 runtime is always hosted by native Steam**.

Kalium does **not** try to become a universal launcher abstraction.  
It is a **Steam-first Linux integration layer for the Windows MO2 ecosystem**, with discovery and binding support for other game sources.

---

## Architecture at a glance

```
                    KALIUM
                       │
        ┌──────────────┼──────────────┐
        │              │              │
   Native Steam     Heroic        Bottles
        │          GOG/Epic          │
        │              │              │
        ▼              ▼              ▼
   FIRST-CLASS     DETECTION       DETECTION
        │
        ▼
   MO2 + Proton
        │
 ┌──────┼───────────┐
 │      │           │
NXM   LOOT      MO2 Plugins
 │                  │
 └────────┬─────────┘
          ▼
      Game files
```

Flatpak / Snap Steam fit the same pattern as Heroic and Bottles:

```
Flatpak / Snap Steam
        │
        ▼
   Game detection
        │
        ▼
 Native Steam  ← MO2 host
        │
        ▼
      MO2
```

### The key separation

| Concern              | Owned by                          |
|----------------------|-----------------------------------|
| MO2 process + prefix | Native Steam + Proton             |
| NXM, LOOT, USVFS     | Native Steam prefix               |
| Game files on disk   | Wherever they already live        |
| Game discovery       | Steam / Heroic / Bottles / browse |

**Do not point MO2 at a Heroic or Bottles Wine prefix.**  
The MO2 prefix is always the Steam/Proton one. Game paths are registered as `Z:` paths inside that prefix.

---

## Why native Steam is the MO2 host

Kalium’s **MO2 hosting and Steam integration** depend on a native (non-sandboxed) Steam installation. The reasons are concrete:

| Feature                    | Why native Steam is required |
|----------------------------|------------------------------|
| Non-Steam shortcuts        | Written into `userdata/<id>/config/shortcuts.vdf`. Sandboxed userdata lives in a different namespace and is often reset or inaccessible. |
| Proton selection           | Written into `config/config.vdf` (`CompatToolMapping`). Flatpak/Snap keep isolated copies. |
| Prefix location            | Non-Steam prefixes always live under the **primary** Steam install’s `steamapps/compatdata/<appid>/pfx`. |
| `STEAM_COMPAT_MOUNTS`      | Injected so Proton can see secondary drives. Sandboxed pressure-vessel has stricter rules. |
| Registry injection         | `Z:` paths for known games are written into the MO2 Proton prefix so MO2 can find them. |
| NXM handler                | Desktop file + Proton launch of `ModOrganizer.exe` against the managed prefix. |
| Repair / diagnostics       | `repair-shortcut`, `check-steam`, `list-mo2`, etc. assume the classic layout. |

Other Kalium features (game detection, Heroic/Bottles scanning, Proton discovery, LOOT install, diagnostics, manual binding) do **not** inherently require native Steam as the only game source. They simply feed information into the native-Steam-hosted MO2 instance.

---

## Recommended permanent setup

```
Native Steam              ← host for MO2 + Proton + shortcuts + NXM
  ├── Proton 10+ / Experimental / GE-Proton
  └── non-Steam shortcut “My MO2 Instance”

Flatpak / Snap Steam      ← optional game library source
Heroic                    ← GOG & Epic Windows games
Bottles                   ← extra Windows prefixes

Kalium                    ← detects games from all of the above,
                            always installs MO2 under native Steam
```

You can keep games wherever they already are. Kalium only needs the folder that contains the game executable (and, for automatic binding, the corresponding metadata/registry).

---

## Native Steam (first-class)

### Install

```bash
# Ubuntu / Debian / Pop!_OS / Linux Mint
sudo apt update && sudo apt install steam

# Fedora
sudo dnf install steam

# Arch / EndeavourOS / CachyOS
sudo pacman -S steam

# openSUSE
sudo zypper install steam
```

Or use the official installer from https://store.steampowered.com/about/.

### First launch checklist

1. Log in.
2. Let Steam download Proton Experimental (or any Proton 10+).
3. Fully exit Steam (`Steam → Exit`).

### Verify

```bash
kalium check-steam
kalium list-protons
```

You should see a valid Steam path, at least one Proton 10+, and a `shortcuts.vdf` location.

---

## Flatpak Steam – workflow

Flatpak Steam is a **valid game source**. It is **not** used as the MO2 host.

Kalium already scans:

```
~/.var/app/com.valvesoftware.Steam/data/Steam
~/.var/app/com.valvesoftware.Steam/.local/share/Steam
```

### Steps

1. Install **native** Steam (required for the MO2 host).
2. Keep Flatpak Steam if you want; many users leave the main library there with other tools.
3. In Kalium → **MO2** tab → Install New or Setup Existing.
4. Choose an install folder **outside** any Flatpak directory (e.g. `~/MO2` or `~/Kalium/MO2-Skyrim`).
5. On the “Game to manage” step, select a detected Flatpak install or browse to the game folder.
6. Select a Proton 10+ that belongs to the **native** Steam install.
7. Finish the install.
8. **Fully exit native Steam**, then start it again. The non-Steam shortcut appears under the native library.

### Launch rule

Always start MO2 from the **native** Steam client (or from the `Launch MO2.sh` script Kalium creates).  
Do not launch the same `ModOrganizer.exe` through Flatpak Steam.

### Common issues

| Symptom                         | Cause                              | Action |
|---------------------------------|------------------------------------|--------|
| Shortcut missing after restart  | Steam was running during write     | Fully exit Steam → `kalium repair-shortcut -p /path/to/MO2` |
| Proton not applied              | Wrong `config.vdf`                 | Native Steam → right-click MO2 → Properties → Compatibility |
| Secondary drive invisible       | Mount not visible to Proton        | `kalium check-steam` → confirm `STEAM_COMPAT_MOUNTS` |
| “Steam not detected”            | Only Flatpak present               | Install native Steam; set custom path in Kalium Settings if needed |

Attempting to use Flatpak Steam as the MO2 host can result in shortcuts, Proton configuration, or filesystem visibility not being managed correctly. Kalium does not treat it as a host.

---

## Snap Steam – workflow

Same model as Flatpak: detection yes, MO2 host no.

Paths Kalium knows:

```
~/snap/steam/common/.local/share/Steam
```

### Steps

1. Install native Steam.
2. (Optional) Keep Snap Steam for the game library.
3. If native Steam is not auto-detected, set the custom Steam path in Kalium Settings to the native install (`~/.steam/steam` or `~/.local/share/Steam`).
4. Create the MO2 instance exactly as in the Flatpak workflow.
5. Fully exit **native** Steam and relaunch.

Snap may reset files under `~/snap/steam/` on refresh. Never place the MO2 install or shortcut data there.

---

## Heroic (GOG / Epic) – workflow

Heroic is fully supported for **game detection**. The MO2 instance still lives under native Steam.

### Paths scanned

```
~/.config/heroic
~/.var/app/com.heroicgameslauncher.hgl/config/heroic   # Flatpak Heroic
```

Kalium reads GOG and Legendary/Epic installed-game JSON and per-game Wine prefix config.

### Steps

1. Native Steam + Proton 10+ must be present.
2. In Heroic, install the **Windows** version of the game (not a native Linux build).
3. Kalium → MO2 tab → Install New / Setup Existing.
4. On the “Game to manage” step you should see entries such as:
   ```
   Skyrim Special Edition  (/home/user/Games/Heroic/Skyrim Special Edition)
   ```
5. Select the entry or browse to the folder that contains the game `.exe`.
6. Finish with a native-Steam Proton.
7. Kalium writes `gameName` + `gamePath=Z:/...` into `ModOrganizer.ini` and registers the necessary keys inside the **MO2 Proton prefix**.
8. Exit Steam fully, relaunch, start MO2 from the non-Steam shortcut.

### Important

Kalium records the Heroic Wine prefix when present (useful for diagnostics).  
**The MO2 prefix remains the Steam/Proton one.** Do not point MO2 at the Heroic prefix.

Kalium does not talk to the Windows GOG Galaxy or Epic clients. Only Heroic’s Linux-side metadata is used. Games installed with those clients inside a Bottle or manual Wine prefix should be bound by browsing to the folder (or via Bottles detection).

---

## Bottles – workflow

### Paths scanned

```
~/.local/share/bottles/bottles
~/.var/app/com.usebottles.bottles/data/bottles/bottles
```

Kalium looks for known Bethesda / CDPR / Larian registry keys and converts install paths.

### Steps

1. Native Steam must be present.
2. The bottle should use a Windows runner.
3. Detected installs appear in the game selector when registry keys match.
4. Select the entry or browse to the `drive_c/...` folder that contains the game executable.
5. Finish MO2 installation as usual.
6. The Bottle is left untouched; MO2 uses its own Steam/Proton prefix.

If detection misses a bottle, just browse to the game folder. Kalium only needs the directory that contains the `.exe`; registry injection happens later inside the MO2 prefix.

---

## Multi-drive / secondary libraries

Regardless of source:

1. Native Steam should know about every library that contains games you want MO2 to see (or rely on `STEAM_COMPAT_MOUNTS`).
2. Kalium builds `STEAM_COMPAT_MOUNTS` from:
   - every `libraryfolders.vdf` entry
   - `/mnt`, `/media`, `/run/media` and their children
   - common top-level non-system volumes
3. Verify:

   ```bash
   kalium check-steam
   ```

   Look for:

   ```
   STEAM_COMPAT_MOUNTS candidates (N): /mnt/...:/media/...
   ```

4. Launch options on the non-Steam shortcut already include this variable. The `Launch MO2.sh` script also exports it.

If a game on an external drive is still invisible inside MO2, add the mount point to native Steam’s library folders and re-run install or `kalium repair-shortcut`.

---

## Troubleshooting

| Problem                              | Likely cause                          | Action |
|--------------------------------------|---------------------------------------|--------|
| “Steam not detected”                 | Only Flatpak/Snap present             | Install native Steam; set custom path in Settings if needed |
| Shortcut missing after restart       | Steam was running during write        | Fully exit Steam → `kalium repair-shortcut -p /path/to/MO2` |
| Wrong Proton                         | Sandboxed config used                 | Native Steam → Properties → Compatibility |
| Game folder not found by MO2         | Missing `gamePath` / registry         | Re-select game in Kalium or use “Fix Game Registry.sh” |
| Secondary drive invisible            | Mounts not visible to Proton          | `kalium check-steam` → repair shortcut |
| LOOT / USVFS / vcrun issues          | Wrong prefix                          | Always use `steamapps/compatdata/<kalium-appid>/pfx` |
| Heroic game not listed               | Linux build or missing JSON           | Install Windows version in Heroic; refresh game list |

---

## Positioning (short version)

> Kalium is a **Steam-first** Linux integration layer for the Windows MO2 ecosystem.  
> It discovers games from native Steam, Flatpak/Snap Steam, Heroic, and Bottles,  
> but always hosts MO2, Proton, NXM, LOOT, and related tooling under native Steam.

This keeps the hard part (MO2 + Proton + USVFS + NXM + Windows LOOT + plugins + Steam management) rock-solid, without promising to own every launcher on the system.

---

## Quick reference commands

```bash
# Steam path, libraries, mounts, shortcuts
kalium check-steam

# Proton versions Kalium will offer
kalium list-protons

# Managed MO2 instances
kalium list-mo2

# Re-create non-Steam shortcut
kalium repair-shortcut -p /path/to/MO2 -n "My MO2"

# Full health report (for GitHub issues)
kalium diagnose
```

---

*Part of the Kalium project. For source and issue tracking, see the project repository.*