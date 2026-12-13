# M-VI Launcher

A Windows launcher and runtime for playing your own Xbox Series copy on PC — built to fix the crashes that stop other launchers at the menu.

> **Unofficial fork of VODKA / larp.** Not affiliated with or endorsed by the game's developer or publisher. This repository and its releases contain no game files, game code, assets, saves, caches, or proprietary SDK binaries. Supply your own copy of the Xbox Series title.

**Support development:** https://ko-fi.com/djmurak (voluntary, unlocks nothing)

## Why M-VI Launcher?

### Crash fixes
- **Language selector crash** (`0xc0000005` at `+0x56edab`, read `0xe`): a built-in VEH guard catches the exact null-pointer fault and lets you into the game instead of freezing at the menu. Disable with `LARP_TITLE_GUARD=0`.
- **Loading crash** (`0x80000003` at `+0x4da6315`, dstorage zlib errors `0x8007000d`): game file verification detects damaged or incomplete files (including zero-filled holes) before you play, so a bad download is caught in seconds — not after 14 minutes of loading.

### Features
- Game file verification with per-file results and repair hints
- SSD / HDD storage modes for smooth loading on any drive
- 2560×1080 ultrawide support, plus standard resolutions (built-in VI-Ultrawide)
- Texture/streaming and VRAM-aware settings for stable performance
- Clean dark-blue interface: Play, PC Setup, Settings, Runtimes, Console, Donate
- Diagnostics toggles (`LARP_DSTORAGE_DIAG=1`) and one-click log export
- Standalone exe — no dev tools needed

## Requirements
- **NVIDIA GeForce RTX** is the tested Windows configuration. **AMD Radeon RDNA 2 and newer** support is experimental: start with FSR and leave NVIDIA features off. GPUs without mesh shaders may show missing objects. Intel graphics remain unverified.
- Windows 10 or 11 x64 and an x86-64-v3 CPU with AVX2.
- A Direct3D 12 GPU and driver with enhanced barriers, Shader Model 6.6, Resource Binding Tier 3, and 32-lane waves. Hardware ray tracing requires DXR.
- Microsoft Direct3D 12 Agility SDK beside the executable; the launcher's **Runtimes** page downloads DLSS, FidelityFX, Streamline, and SDL3 for the features you use, verifying pinned SHA-256 digests.

## Quick start
1. Download the release ZIP (and `SHA256SUMS.txt`) and extract it to a writable folder outside your game directory. Verify the hash with `Get-FileHash -Algorithm SHA256`.
2. Start the launcher, choose your game folder, and install the recommended files under **Runtimes**.
3. Run **Verify game files** on the PC Setup page.
4. Press **Play**. Set graphics options on the Play page and remap keys in **Settings → Controls**. Changes save automatically.
5. If the launcher reports a missing Microsoft Edge WebView2 Runtime, install or repair the Evergreen Runtime and reopen the launcher.

### Ultrawide
Turn on **Ultrawide** in the Graphics page (or set `LARP_ULTRAWIDE=1`) to play at your monitor's own resolution — 21:9, 32:9, or any other shape — with HUD and menus laid out for it. This is VI-Ultrawide by **outcome**, built into the runtime. Options live in `ultrawide\uw-options.ini` beside the executable.

### PC Setup
The **PC Setup** page checks the usual causes of crashes and low frame rates: pagefile, NVIDIA shader cache profile, GPU selection on dual-GPU PCs, hardware-accelerated GPU scheduling, driver version, game files, controller remappers, overlays, RAM and disk space, plus settings for your card's VRAM.

### Mods
Copy trusted `.dll` or `.asi` files into the `mods` folder beside the runtime executable and manage them on the **Mods** page. Mods can access your files and run code on your PC — only use mods you trust. Close the game before switching mods on or off.

### Command line
The runtime also works from PowerShell, for example:

```powershell
.\scripts\get-runtimes.ps1 -Components D3D12,DLSS,Streamline,MFG,FSR,SDL3
$env:LARP_RESOLUTION = '2560x1080'
.\vodka.exe run 'F:\Games\Xbox Series Title\game_scarlett_master.exe' --execute --console series-s
```

Data and cache default to `%LOCALAPPDATA%\larp\data` and `%LOCALAPPDATA%\larp\cache`; a `data` or `cache` folder beside the executable is used instead for portable installs. Set `LARP_DATA_DIR` / `LARP_CACHE_DIR` to override.

## Build from source
See the upstream VODKA build instructions and `scripts/` in this repository. Release builds publish the complete corresponding source alongside every binary.

## License and credits
GPL-3.0-or-later. M-VI Launcher is a modified, unofficial fork of **VODKA** by skuza (skuza-oss/vodka), itself a fork of **larp** (larpcity/larp), based on VIctory. VI-Ultrawide is by outcome. Original credits are preserved; see `LICENSE` and the in-app Credits page.
