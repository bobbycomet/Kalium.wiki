## Supported Games

Kalium fully supports the following games. These are the games that can be run via Steam + Proton, detected automatically, and some games can be backpatched when needed. (BP) Means you can Backpatch. Backpatch is still a Beta feature until further testing is done. 

>**NOTE:** If you Backpatch and the game CTD (Crashes To Desktop) after, uninstall, make sure all left over files are deleted, then reinstall the game. This may happen with games with DLC.

### Steam Games
| Game                        | AppID   | Notes |
|----------------------------|---------|-------|
| Skyrim Special Edition      | 489830  | **Primary game** — best mod support (BP) |
| Skyrim                      | 72850   | Classic SE |
| Skyrim VR                   | 611670  | VR |
| Enderal                     | 933480  | Dedicated Enderal mod |
| Enderal Special Edition     | 976620  | Dedicated Enderal SE |
| Fallout 4                   | 377160  | Excellent mod support (BP) |
| Fallout 4 VR                | 611660  | VR |
| Fallout New Vegas           | 22380   | Great legacy mod support |
| Fallout 3                   | 22300   | Classic |
| Morrowind                   | 22320   | Classic |
| Oblivion                    | 22330   | Classic |
| Starfield                   | 1716740 | Excellent mod support (BP) |
| The Witcher 3               | 292030  | Classic + Next-Gen (BP) |
| Cyberpunk 2077              | 1091500 | Excellent mod support (BP) |
| Baldur's Gate 3             | 1086940 | Excellent mod support |

>**NOTE:** Mod support means what MO2 controls, not what Kalium sets up. Kalium only sets up the environment and changes a few INI settings.
>
>Kalium will have a future feature to detect other games that MO2 handles, but the scope is low for now for targeted testing. 

### Heroic Launcher Games (GOG / Epic) Beta feature
Kalium also supports the following games when installed through **Heroic Games Launcher** (GOG or Epic):

- **Skyrim Special Edition**
- **Fallout 4**
- **Fallout New Vegas**
- **Starfield**
- **The Witcher 3**
- **Cyberpunk 2077**
- **Baldur's Gate 3**
- **Enderal** (GOG version)

---

**Backpatch Support** (Skyrim SE/AE, Fallout 4, Starfield, Cyberpunk 2077, The Witcher 3)

You can backpatch any of the above games to a specific version using Steam depots.  
Run:
```bash
/path/to/Kalium-1.1.0-x86_64.AppImage backpatch-skyrim -p /path/to/game/folder --game skyrim-se --target 1.6.1170
```