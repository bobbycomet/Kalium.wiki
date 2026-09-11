### Symptoms
- Launching `SkyrimSE.exe` from MO2 starts the game, but no mods are active (game behaves completely vanilla).
- Alternate Start/USSEP (and other plugins) are ignored.
- Every launch from MO2 asks to download Creation Club content, even though it is already installed.
- Launching Skyrim SE normally from Steam works fine.
- Common on secondary Steam libraries (`/mnt/sdb1`, etc.) + recent Proton (GE-Proton 10.x/Proton Experimental).

### Root Causes
1. **USVFS version** – Stock USVFS 0.5.6.x is broken on Wine/Proton 10.20+. Update to **0.5.7.2**.
2. **Secondary drive/first-run mount issue** – Proton has not fully initialized the pressure-vessel mounts for the secondary library. A one-time vanilla launch of the real game is often required before MO2’s USVFS can see the game folder correctly.
3. Leftover wineserver/SkyrimSE.exe processes are preventing clean injection.
4. Skyrim's EXE `gamepath=` is set to `gamePath=@ByteArray(Z:\\path\\to\\SteamLibrary\\steamapps\\common\\Skyrim Special Edition)` in MO2's ini file. If this happens, set it to `gamePath=@ByteArray(Z:/path/to/SteamLibrary/steamapps/common/Skyrim Special Edition)`
5. You have a different Proton on Skyrim than you do on MO2, e.g., Skyrim on Proton 9.0.4, MO2 on GE-Proton 10-25. They must match. MO2 is locked to the Proton you chose when building the instance, and changing that in Steam makes it think it is running two versions of Proton. Make Skyrim Match MO2.

> **NOTE** If you use SKSE, you may also need to fix the path in the ini file. The helper should fix it automatically, but it may miss it. Always double-check.

---

### Quick Fix Checklist

1. **Update USVFS to 0.5.7.2**
   - Kalium → Settings → select your MO2 instance → **Update USVFS to 0.5.7.2**
   - Or confirm manually:
     ```bash
     ls -l /path/to/MO2/usvfs_x64.dll
     # Should be the 0.5.7.2 binary (Kalium status will also show “USVFS: 0.5.7.2”)
     ```

2. **Kill leftover processes**
   ```bash
   killall -9 wineserver ModOrganizer.exe SkyrimSE.exe skse64_loader.exe 2>/dev/null
   ```

3. **One-time vanilla launch (very important on secondary drives)**
   - Launch **Skyrim Special Edition** normally from Steam (just reach the main menu, then quit).
   - This finishes Proton’s container/mount setup for the game library.

4. **Then launch MO2** and run the game from inside MO2.

---

### Diagnostic Commands

You can right-click and copy the appimage location to get the /path/to/Kalium.AppImage

**Check current USVFS + instance status**
```bash
/path/to/Kalium.AppImage list-mo2
/path/to/Kalium.AppImage status
```

**Confirm gamePath**
```bash
grep -E 'gameName|gamePath' /path/to/MO2/ModOrganizer.ini
```

**Check real game Data folder is clean** (should only contain base + CC files)
```bash
ls "/path/to/SteamLibrary/steamapps/common/Skyrim Special Edition/Data/" | head -30
```

**Inspect executable entries**
```bash
grep -A20 -E 'title=.*Skyrim|binary=.*Skyrim|workingDirectory' /path/to/MO2/ModOrganizer.ini | head -40
```

**USVFS logs (most important)**
```bash
ls -lt /path/to/MO2/logs/usvfs*.log | head -3
echo "========== newest log =========="
tail -200 $(ls -t /path/to/MO2/logs/usvfs*.log | head -1)
```

**What a healthy USVFS log should eventually show**
- `usvfs dll 0.5.7.2 initialized`
- Attachment to the game process (not only MO2)
- File operations/proxy activity when the game launches

---

### Critical Manual Check Inside MO2
1. Enable your mods (Alternate Start, USSEP, etc.).
2. Right-click the **Skyrim Special Edition** executable → **Explore Virtual Folder**.
3. Open the `Data` folder.

- **Mods visible** → USVFS is working. Problem is elsewhere (wrong executable, profile, or load order).
- **Only base/CC files** → USVFS is not overlaying. Update to 0.5.7.2 + do the vanilla-first launch sequence.

---

### Permanent Notes
- On secondary-drive installs you will often need the “launch vanilla Skyrim once after reboot/Proton update → then use MO2” sequence.
- Keep `STEAM_COMPAT_MOUNTS` populated (Kalium sets this automatically on the non-Steam shortcut).
- Avoid deleting the real game’s compatdata (`.../compatdata/489830`) unless necessary; it forces the first-run dance again.
- `kalium fix-paths -p /path/to/MO2` only cleans custom executable paths; it does **not** rewrite `gamePath`.

---

### Related Versions
- Fixed more reliably in **Kalium 1.1.1.21** (improved USVFS 0.5.7.2 reliability on multi-library setups).