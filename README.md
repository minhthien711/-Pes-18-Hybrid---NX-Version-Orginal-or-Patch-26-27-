# ⚽ PES 18 Hybrid - NX | Nintendo Switch (Original & Patch 26-27)

<p align="center">
  <img src="./interview.png" alt="PES 18 Hybrid - NX Banner" width="100%">
</p>

**Pro Evolution Soccer 2018 — Hybrid Edition (Original PES 2018 + Season 2026–2027 Patch) for Nintendo Switch**

PES 18 Hybrid - NX is an unofficial customization and packaging project based on **[JohnJames29/PES18-NX](https://github.com/JohnJames29/PES18-NX)**. The upstream project brings the Xbox 360 version of Pro Evolution Soccer 2018 to Nintendo Switch through ahead-of-time recompilation (ReXGlue / reNut / deko3d) and a native Switch runtime.

- **Hybrid Packaging & Customization:** Minh Thien ([Facebook](https://www.facebook.com/minhthien0711/) · [LinkedIn](https://www.linkedin.com/in/minhthien0711))
- **Upstream Nintendo Switch Port:** [JohnJames29/PES18-NX](https://github.com/JohnJames29/PES18-NX)
- **Platform:** Nintendo Switch / Nintendo Switch Lite with Atmosphère custom firmware
- **Installation Path:** `sdmc:/switch/pes18-nx/`

---

## 🔀 Hybrid Edition — 2 Modes in One Single NRO

PES 18 Hybrid - NX integrates an interactive **3-Tab Launcher (`HOME` · `SETTING` · `ACTIVE`)** directly inside a single `pes18.nro`, allowing you to switch freely between two completely isolated editions with separate saves and data:

1. **PES 18 ORIGINAL** — Clean, unmodified Pro Evolution Soccer 2018 base experience.
2. **PES18 MOD 26-27** — Updated 2026–2027 season patch with updated squads, kits, transfers, faces, stadiums, and optional Vietnamese / English localization & FC26 / Original turf selection.

<p align="center">
  <img src="./Select%20Mode.jpg" alt="PES 18 Hybrid - Select Mode (Original or MOD 26-27)" width="100%">
</p>

### ⚙️ Built-in `SETTING` Tab (Language & Turf Switcher)
Use **`L` / `R`** in the launcher to switch to the **`SETTING`** tab and customize **MOD 26-27** before launching (settings are saved automatically for future launches):
- **Language:** Switch between **Vietnamese (VN)** (Vietnamese UI & Commentary) and **English (UK)** (Original English UI & Commentary).
- **Turf Option:** Switch between **Turf Mod FC26** (`ONFIRE06.cpk`) and **Turf Original** (classic PES 2018 grass from `dt30_x36.cpk`).

<p align="center">
  <img src="./Setting.jpg" alt="PES 18 Hybrid - Settings Tab (Language and Turf)" width="100%">
</p>

---

## 🎮 Key Features

- **60 FPS Performance Build (PGO + LTO + Release Shaders):** Optimized with Profile-Guided Optimization, Link-Time Optimization, and pre-compiled Switch release shaders for smooth 60 FPS gameplay.
- **No Crowd Optimization:** Built-in crowd rendering optimization for smoother, more stable frame pacing on Switch.
- **Dual-Mode Hybrid Launcher:** Switch between **PES 18 Original** and **PES18 MOD 26-27** from one single `pes18.nro` with isolated save/user directories.
- **In-Game Settings Menu (`-` + `R3`):** Press **Minus (`-`) + Right Stick Click (`R3`)** at any time in-game to open the live settings overlay and customize **graphics** (resolution, FPS cap, anti-aliasing, shadows, ambient occlusion) and **controller button mapping**.
- **Updated 2026–2027 Squads & Lineups:**

<p align="center">
  <img src="./doihinh.jpg" alt="PES 18 MOD 26-27 Squads and Lineup" width="100%">
</p>

---

## ⬇️ Download

Choose one of the following mirrors to download the installation package:

| Mirror | Download |
| --- | --- |
| Link 1 — Google Drive | [Download from Google Drive](https://shrinkme.click/pC70) |
| Link 2 — Mega | [Download from Mega](https://shrinkme.click/p2ik50bG) |

> **Distribution notice:** This project is built on top of [JohnJames29/PES18-NX](https://github.com/JohnJames29/PES18-NX). Please make sure you own a legal copy of Pro Evolution Soccer 2018 for Xbox 360 and follow all upstream license and distribution guidelines.

---

## 📋 Requirements

- A Nintendo Switch running Atmosphère custom firmware.
- A microSD card with sufficient free space.
- Your own legally obtained copy of Pro Evolution Soccer 2018 for Xbox 360.
- HBMenu in **Title Override mode**, or [Sphaira](https://github.com/NaGaa95/sphaira) to create a HOME Menu Forwarder (optional).

---

## 🛠️ Installation

1. Download the installation archive from one of the mirrors above.
2. Extract the archive on your computer.
3. Copy the extracted **`switch`** folder to the **root of your Nintendo Switch microSD card**.
4. Merge with the existing `switch` folder if prompted (do **not** create a nested `switch/switch/` folder).
5. Safely eject the microSD card, insert it into your Nintendo Switch, and boot Atmosphère.

Your directory structure should look like this:

```text
sdmc:/
└── switch/
    └── pes18-nx/
        ├── pes18.nro
        ├── pes18.toml
        ├── deko3d_glsl.bin
        ├── game_root/          # PES 2018 Xbox 360 base files
        ├── renut/              # MOD 26-27 user data, saves & DLC CPKs
        └── renut-original/     # Original PES 2018 user data & saves
```

Keep `pes18.nro`, `pes18.toml`, `deko3d_glsl.bin`, and `game_root/` in the same `sdmc:/switch/pes18-nx/` folder.

---

## 🎮 How to Play

### Method 1 — Launch from HBMenu (Recommended)

1. Return to the Nintendo Switch HOME Menu.
2. Press and hold the physical **`R`** button while launching any installed game.
3. Keep holding **`R`** until HBMenu opens in **Title Override mode**.
4. Select **PES 2018** (`sdmc:/switch/pes18-nx/pes18.nro`) and press **`A`**.
5. In the Hybrid Launcher:
   - Press **`←` / `→`** to choose **PES 18 ORIGINAL** or **PES18 MOD 26-27**, then press **`A`** to play.
   - Press **`L` / `R`** to switch between **`HOME`**, **`SETTING`** (Language & Turf), and **`ACTIVE`** tabs.
   - In-game, press **`-` (Minus) + `R3` (Right Stick Click)** to open the live **Graphics & Controller Settings Menu**.

> **Important:** Do **not** launch via the Album (Applet Mode). The game requires full application memory provided by **Title Override mode** or a properly configured HOME Menu Forwarder.

### Method 2 — Create a HOME Menu Forwarder (Optional)

1. Install or update [Sphaira](https://github.com/NaGaa95/sphaira/releases).
2. Open Sphaira in Title Override mode.
3. Highlight `pes18.nro`, open its options menu, and select **Install Forwarder**.
4. Recommended Forwarder settings:

   | Setting | Recommended Value |
   | --- | --- |
   | Display Name | PES 18 Hybrid - NX |
   | NRO Path | `sdmc:/switch/pes18-nx/pes18.nro` |
   | CPU Cores | 4 |
   | Address Space | 39-bit (64-bit) |
   | Icon | Use the embedded NRO icon |

5. Confirm installation and launch directly from the Nintendo Switch HOME Menu.

---

## 🔧 Troubleshooting

| Problem | Recommended Action |
| --- | --- |
| Game crashes immediately on launch | Make sure you launch via **Title Override mode** (hold `R` on a game), not Album (Applet Mode). |
| Cannot open in-game settings | Press and hold **`-` (Minus)** together with **`R3` (Right Stick Click)**. |
| Language or Turf did not change | Open the **`SETTING`** tab (`L`/`R`), toggle your option, and verify `37/38/39-Pes18VN.cpk`, `ONFIRE06.cpk`, and `TURF-ORIG.cpk` are present in `renut/B13EBABEBABEBABE/4A3007D3/00000001/`. |
| Forwarder does not boot | Verify the exact path `sdmc:/switch/pes18-nx/pes18.nro` and recreate the Forwarder in Sphaira. |

---

## ❤️ Support & Donate

If you enjoy **PES 18 Hybrid - NX** and appreciate my work, please consider supporting this project with a voluntary donation. Your support motivates me to continue improving the project and creating future updates for the Nintendo Switch community.

<p align="center">
  <img src="https://raw.githubusercontent.com/minhthien711/Pes13VN/main/Donate.jpg" alt="Donate to Minh Thien" width="350">
</p>

<p align="center">
  <b>Thank you for your support! ❤️</b>
</p>

You can also support this project by giving the repository a ⭐ **Star** and sharing it with the PES community!

---

## 👨‍💻 References & Credits

- **[JohnJames29/PES18-NX](https://github.com/JohnJames29/PES18-NX):** Upstream Nintendo Switch port of PES 2018, engine integration, shader pipeline, and runtime optimizations.
- **ReXGlue, reNut, XenosRecomp, deko3d, and devkitPro:** Upstream recompilation, graphics translation, and Nintendo Switch homebrew toolchain.
- **[Sphaira](https://github.com/NaGaa95/sphaira):** Optional HOME Menu Forwarder creation.
- **Minh Thien:** Hybrid dual-mode launcher, Language/Turf customization, packaging, and documentation.

## 🌐 Contact

- **Facebook:** [Minh Thien](https://www.facebook.com/minhthien0711/)
- **LinkedIn:** [Minh Thien](https://www.linkedin.com/in/minhthien0711)
- **GitHub:** [minhthien711](https://github.com/minhthien711)

## ⚖️ Legal & License

PES 18 Hybrid - NX is an unofficial fan project and is not affiliated with or endorsed by KONAMI or Nintendo. All third-party game assets, trademarks, graphics, and audio remain the property of their respective rights holders. Please respect upstream licensing terms from [JohnJames29/PES18-NX](https://github.com/JohnJames29/PES18-NX) and use your own legally obtained copy of PES 2018.

---

<p align="center">
  <b>⚽ PES 18 Hybrid - NX | Nintendo Switch</b>
</p>

<p align="center">
  Made with ❤️ by Minh Thien
</p>
