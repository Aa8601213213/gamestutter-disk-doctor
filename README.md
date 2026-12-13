# GameStutter & Disk Doctor v1.0

> **Download & Support on itch.io ($0 or Donate):** [https://yjynkiaw.itch.io/gamestutter-disk-doctor](https://yjynkiaw.itch.io/gamestutter-disk-doctor)

![GameStutter & Disk Doctor v1.0](./poster_en.png)

> **Zero Memory Read | Zero Kernel Drivers | 1-Minute PC Game Checkup & Reversible Fix**

Stop guessing why your PC games stutter, crash to desktop, or fill up your C: drive. **GameStutter & Disk Doctor** runs a complete 1-minute local diagnostic and gives you safe, reversible one-click fixes.

## Download (Free Portable Windows EXE)

- **itch.io Page ($0 or Donate):** [GameStutter & Disk Doctor v1.0 on itch.io](https://yjynkiaw.itch.io/gamestutter-disk-doctor)

- **Direct Download (v1.0.0):** [GameStutter_Disk_Doctor_v1.0.exe](https://github.com/Aa8601213213/gamestutter-disk-doctor/releases/latest)
- Single standalone `.exe` - no installer, no background service, 100% offline local checkup.

## 4 Built-In Diagnostic & Rescue Modules

1. **Crash & GPU Driver Detective (Last 7 Days)**
   - Scans Windows Event Logs for GPU driver resets (Event 4101 TDR), application crashes (Event 1000), WHEA hardware errors, and unexpected Kernel-Power 41 shutdowns.
   - Identifies the root cause in plain English and lets you copy a clean diagnostic summary for Reddit, Discord, or Steam forums.

2. **Stutter Switch Checkup + Automatic Rollback Snapshot**
   - Inspects Windows MPO (`OverlayTestMode`), HAGS (`HwSchMode`), Game Mode, RAM/Pagefile sizing, and conflicting overlays.
   - Saves your original registry values to `rollback_snapshot.json` before applying safe fixes, with a one-click **Restore Factory Defaults** button.

3. **C: Drive Shader Cache Slimming & Atomic NTFS Junction Move**
   - Scans NVIDIA, AMD, DirectX, Steam shader caches, and CrashDumps to show exact reclaimable space.
   - Cleans only regenerable caches (never touches personal recordings) or moves bloated cache folders to `D:` / `E:` transparently using a 6-step atomic NTFS Junction flow - with one-click move-back support.

4. **4-Stage Packet Loss & Blame Locator**
   - Tests **Local Bandwidth Hogs -> Router Gateway -> Regional DNS -> Global Nodes + UDP STUN NAT**.
   - Pinpoints whether lag comes from a background downloader, your Wi-Fi router, your ISP, or international routing / Strict NAT.

## Safety & Transparency

- **Zero memory reading**, **zero DLL injection**, **zero kernel drivers** - safe alongside all anti-cheat systems.
- Every registry tweak writes a JSON rollback snapshot first.
- Every NTFS Junction move verifies file locks and byte sizes before switching.

## System Requirements

- Windows 10 / Windows 11 (64-bit)
- No Python or runtime installation required.
