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

> **Hardware Testing Note:** I only own a **Nintendo Switch Lite**, and this build has been tested and runs perfectly on my Switch Lite. I have **not personally tested** it on **Nintendo Switch V1, V2, or OLED**, so I cannot guarantee whether device-specific bugs (such as docked output or detachable Joy-Con rail behavior) may occur on those models. Feedback and bug reports from V1/V2/OLED users are always welcome!

---

## 🔀 Hybrid Edition — 2 Modes in One Single NRO

PES 18 Hybrid - NX integrates an interactive **4-Tab Launcher (`HOME` · `SETTING` · `ACTIVE` · `CONTACT`)** directly inside a single `pes18.nro`, allowing you to switch freely between two completely isolated editions with separate saves and data:

1. **PES 18 ORIGINAL (Final Version)** — Classic Pro Evolution Soccer 2018 upgraded with **Full Licenses, Full DLC, Licensed Kits & Club Emblems, Stadiums, Faces, and Legends Teams**.
2. **PES18 MOD 26-27** — Updated 2026–2027 season patch with updated squads, kits, transfers, faces, stadiums, and optional Vietnamese / English localization & FC26 / Original turf selection.

<p align="center">
  <img src="./Select%20Mode.jpg" alt="PES 18 Hybrid - Select Mode (Original or MOD 26-27)" width="100%">
</p>

### ⚙️ Built-in `SETTING` Tab (Language, Turf, Crowd & Cheat Money ML)
Use **`L` / `R`** in the launcher to switch to the **`SETTING`** tab and customize your setup before launching (settings are saved automatically for future launches):
- **Language:** Switch between **Vietnamese (VN)** (Vietnamese UI & Commentary) and **English (UK)** (Original English UI & Commentary).
- **Turf Option:** Switch between **Turf Mod FC26** and **Turf Original** (classic PES 2018 grass).
- **Crowd:** Switch between **Crowd Disable** (Best 60 FPS — hides stadium crowd via No Crowd V5 & `NO-CROWD-NX.cpk`) and **Crowd Enable** (shows full stadium crowd).
- **Cheat Money ML (v3):** Switch between **OFF** (normal budget) and **ON (800M)** to automatically boost Master League Transfer & Salary Budget.

<p align="center">
  <img src="./Setting.jpg" alt="PES 18 Hybrid - Settings Tab (Language, Turf and Crowd)" width="100%">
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

**Final Version v1.1 (Universal Joy-Con & External Controller Fix, Full Licenses + Full DLC + Legends Teams)**

| Mirror | Download |
| --- | --- |
| Link 1 — Google Drive (Final Version v1.1) | [Download from Google Drive](https://shrinkme.click/pC70) |
| Link 2 — Akira (Final Version v1.1) | [Download from Akira](https://shrinkme.click/5nvHX6JR) |
| **Hotfix v1.1 ( Other Vietnam) — English Callname 26-27 + Joy-Con Fix + Test Sharp 1080p and Test FSR Docked Mod TV (~815 MB)** | **[Download Hotfix v1.1 (Callname + Joy-Con + 1080p TV Fix)](https://shrinkme.click/rgJT4ANf)** |

### 🔊 How to Install Hotfix v1.1 (Fix English Callnames 26-27, Joy-Con & Sharp 1080p Docked TV)
This lightweight hotfix (`Pes18NX_Hotfix_v1.1_Joycon_Callname_fix Dock_1080.rar`) combines **3 key upgrades** in one small package without needing to redownload the full 20 GB archive:
- **Accurate 2026–2027 English Player Callnames:** Updated `dt40_all.cpk` & `dt41_eng_all.cpk` for **MOD 26-27** in English commentary mode.
- **Universal Joy-Con & External Controller Fix:** Latest `pes18.nro` + `pes18.toml` fixing attached Joy-Cons (Handheld / ReverseNX) and seamless TV ↔ Handheld controller switching.
- **Sharp Native 1080p Docked TV Output:** Pre-configured `pes18.toml` with `1080p` Docked display output, `Dynamic Resolution = OFF`, `SMAA`, `Anisotropy 8x`, and `FSR Full` upscaling for crisp TV visuals *(while keeping Handheld 60 FPS unchanged for Switch Lite)*.

1. Download **Hotfix v1.1** from [https://shrinkme.click/rgJT4ANf](https://shrinkme.click/rgJT4ANf) and extract it on your PC.
2. Copy the extracted **`switch`** folder to the **root of your Nintendo Switch microSD card** (`sdmc:/switch/pes18-nx/`) and choose **Merge / Replace** when prompted (do **not** create a nested `switch/switch/` folder).
3. Delete `sdmc:/switch/pes18-nx/cache/vfs_index_game_root.bin` (if present) so the game cleanly refreshes the updated callname files on next launch.
4. Keep all your existing saves, `renut/`, `renut-original/`, and your **4-Core / 39-bit Forwarder** untouched.
5. Launch **PES 2018**, select **`ENGLISH`** in the **`SETTING`** tab if desired, and enjoy accurate 2026–2027 English player callnames, fixed Joy-Con controls, and crisp 1080p TV output! *(Vietnamese commentary and PES 18 Original mode remain completely unaffected.)*

> **TV 60 FPS Tip (No Overclock):** If you notice slight FPS dips on TV during heavy night rain or with `CROWD ENABLE`, press **`-` + `R3`** in-game and switch **Docked anti-aliasing** to **`Off`**, or set **Docked resolution** to **`1600x900`** (with **`FSR Full`** or **`MAKO`** upscale filter) to stay sharp at a rock-solid **60 FPS**.

---

## 🆕 Final Version v1.1 — Universal Joy-Con & External Controller Fix

**Final Version v1.1** resolves all **Joy-Con** and **external controller** switching issues across Switch V1/V2, OLED, and Switch Lite — with zero FPS impact:

### What's Fixed in v1.1
- **Attached Joy-Cons Always Work in Handheld Mode:** Fixed an issue where attaching Joy-Cons to the console rails (including when using **ReverseNX Docked mode** or third-party rail controllers) caused the attached Joy-Cons not to respond.
- **Seamless Switching (External Controller / TV ↔ Handheld Joy-Cons):** When switching from an external controller or Docked TV back to attached Joy-Cons, the console's Joy-Cons automatically reclaim **Player 1** without needing to close and restart the game.
- **Docked / Tabletop Wireless Support (Up to 8 Players):** When Joy-Cons are detached or the Switch is docked, wireless controllers `No1–No8` automatically map to **Player 1–8**.
- **Preserve 26-27 Rosters with Multiple Controllers:** All controller slots share signed-in profiles so connecting an external controller or playing 2-Player mode never resets `EDIT00000000` squads.
- **In-Game Controller Pairing:** Press **`-` (Minus) + `R3`** anytime and select **Controllers** to open the Switch Controller Applet safely without accidental button combos during matches.

### `pes18.toml` Universal Controller Settings (Pre-Configured in v1.1)
If you are updating manually from an earlier Final Version without redownloading, simply add these 3 lines to the bottom of `sdmc:/switch/pes18-nx/pes18.toml`:
```toml
# Universal Fix: Joy-Con / External Controller / ReverseNX / Docked <-> Handheld
xam_all_users_signed_in = true
input_switch_pairing_plan = false
input_handheld_player_one = true
```

### 📺 TV (Docked) Sharpness & 60 FPS Tips (`-` + `R3`)
**Hotfix v1.1** comes pre-configured for **sharp Native 1080p TV output** (`1080p` Docked display/render, `Dynamic Resolution = Off`, `SMAA`, `Anisotropy 8x`, and `FSR Full` upscaling) while keeping **Handheld 60 FPS** unchanged for Switch Lite.
- If you play on a TV **without overclocking** and notice slight FPS dips during heavy night rain or with **`CROWD ENABLE`**, press **`-` + `R3`** in-game and adjust either:
  - **Docked anti-aliasing:** change `SMAA` → **`Off`** *(stays very sharp at 1080p while reducing GPU load)*, **or**
  - **Docked resolution:** change `1920x1080` → **`1600x900`** *(paired with `1080p` output + **`FSR Full`** or **`MAKO`** upscale filter, it stays crisp on TV while locking a smooth 60 FPS)*.
- You can also switch **Upscale filter** between **`FSR Full`**, **`FSR Lite`**, or **`MAKO`** (with adjustable **MAKO sharpness** `0.0–1.0`) directly in the **`-` + `R3`** menu.

---

## 🏆 Final Version — PES 18 Original (Full Licenses + Full DLC + Legends Teams)

The **Final Version** upgrades the **PES 18 ORIGINAL** edition (alongside all **MOD 26-27** v3 features in one complete package) with:
- **Full Official Licenses:** Complete licensed club emblems, kits, and league branding for the classic PES 2018 season.
- **Full DLC & Stadiums:** Official Data Pack content, faces, boots, balls, adboards, and expanded stadiums.
- **Classic & Legends Teams:** Includes legendary squads and iconic players ready to play in **PES 18 ORIGINAL** mode.
- **Complete Hybrid Experience:** Includes every feature from v2 & v3 (`HOME` · `SETTING` · `ACTIVE` · `CONTACT` 4-Tab Launcher, Language VN/EN, Turf FC26/Original, Crowd Disable/Enable, Cheat Money ML, controller fixes, and 60 FPS PGO + LTO optimization).

<p align="center">
  <img src="./update%20Original.PNG" alt="PES 18 Original Final Version - Full Licenses and DLC" width="100%">
</p>

<p align="center">
  <img src="./update%20Original%202.PNG" alt="PES 18 Original Final Version - Licensed Kits and Emblems" width="100%">
</p>

<p align="center">
  <img src="./update%20Original%203.PNG" alt="PES 18 Original Final Version - Legends Teams" width="100%">
</p>

---

## 🆕 Cheat Money ML & Contact Tab (Included in Final Version)

<p align="center">
  <img src="./v3.png" alt="PES 18 Hybrid - NX Setting Tab (Cheat Money ML)" width="100%">
</p>

### Features
- **`CHEAT MONEY ML: OFF / ON` in the `SETTING` tab:** Automatically boosts Master League Transfer Budget & Salary Budget (**800M USD `$`** / **~560M GBP `£`** depending on your in-game currency) for both **PES 18 Original** and **MOD 26-27**.
- **`CONTACT` tab (4th Tab):** Quick-access author info and a scannable **GitHub QR Code** linking directly to this repository for future updates and setup guides.

### How to Use Cheat Money ML
1. Launch **PES 2018**, press **`R`** to open the **`SETTING`** tab, highlight **`CHEAT MONEY ML`**, and switch it to **`ON (800M)`**.
2. Start **PES 18 Original** or **PES18 MOD 26-27**, create a new **Master League** (or use an existing ML save), and **Save** it in-game.
3. Exit and **relaunch the game** (while **`CHEAT MONEY: ON`** is enabled), then load your Master League save — your Transfer Budget & Salary Budget will automatically be boosted!

> **Save Safety Note:** When set to `OFF`, no save files are ever touched. When `ON`, only Master League budget bytes in `ML000000xx/data.bin` are updated; your `EDIT00000000` roster and all other saves remain completely untouched.

---

## 🏟️ Crowd Option & 60 FPS Optimization (Included in Final Version)

<p align="center">
  <img src="./update.PNG" alt="PES 18 Hybrid - NX Crowd Option" width="100%">
</p>

- **`CROWD: Disable / Enable` option in the `SETTING` tab:** Easily toggle stadium crowds on or off directly from the launcher (**Crowd Disable** for maximum 60 FPS stability, or **Crowd Enable** to show full stadium crowds).
- **Disabled runtime log file generation (`log_file_writer = false`, `log_level = "off"`):** Stops continuous `deko3d.log` and `renut_*.log` SD card writes during matches for smoother, stutter-free gameplay.

### ⚡ Performance Tip (Smoother 60 FPS with `CROWD ENABLE`)
> **Tip:** If you enable **`CROWD ENABLE`** and want even smoother performance, press **`-` (Minus) + `R3` (Right Stick Click)** in-game and adjust:
> - **MSAA:** change from **`2x`** to **`Off` (`1x`)** *(biggest GPU boost for maintaining 60 FPS)*
> - **Handheld AA:** change from **`SMAA`** to **`FXAA`** or **`Off`**
>
> These two changes keep gameplay at a rock-solid **60 FPS** even with full stadium crowds enabled!

---

## 📋 Requirements

- A Nintendo Switch running Atmosphère custom firmware.
- A microSD card with sufficient free space.
- Your own legally obtained copy of Pro Evolution Soccer 2018 for Xbox 360.
- **[Sphaira](https://github.com/ITotalJustice/sphaira)** (required to install a **4-Core / 39-bit** HOME Menu Forwarder).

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

## 🎮 How to Play (Required: 4-Core & 39-bit Forwarder)

> **Important:** PES 18 Hybrid - NX **requires** a HOME Menu Forwarder configured with **4 CPU cores** and a **39-bit address space**. Launching from Album (Applet Mode) or standard 3-core / 36-bit defaults will fail or crash.

### Step 1 — Create the Forwarder with Sphaira (Required)

1. Install or update **[Sphaira](https://github.com/ITotalJustice/sphaira/releases)**.
2. Open Sphaira in Title Override mode (hold **`R`** while launching any installed game).
3. Select **PES 2018** (`sdmc:/switch/pes18-nx/pes18.nro`), open its options menu, and choose **Install Forwarder**.
4. **Before installing**, change these two required options (Sphaira's defaults are `3` cores and `36-bit`):

   | Option | Set to | Sphaira's default |
   | --- | --- | --- |
   | **CPU Cores** | **4 (Advanced)** | 3 |
   | **Address Space** | **39-bit** | 36-bit |

5. Confirm the installation and return to the Nintendo Switch HOME Menu.

### Step 2 — Launch & Controls

1. Launch the installed **PES 2018** icon directly from the Nintendo Switch HOME Menu.
2. In the Hybrid Launcher:
   - Press **`←` / `→`** to choose **PES 18 ORIGINAL** or **PES18 MOD 26-27**, then press **`A`** to play.
   - Press **`L` / `R`** to switch between **`HOME`**, **`SETTING`** (Language, Turf, Crowd & Cheat Money ML), **`ACTIVE`**, and **`CONTACT`** tabs.
   - In-game, press **`-` (Minus) + `R3` (Right Stick Click)** to open the live **Graphics & Controller Settings Menu**.

### 🎮 Joy-Con & External Controller Tips (Switching Without Closing the Game)

- **Keep 26-27 Transfers When Using External Controllers / 2-Player Mode:** Make sure `xam_all_users_signed_in = true` is set in `sdmc:/switch/pes18-nx/pes18.toml` so all controllers share the main profile and `EDIT00000000` roster (no Guest profile conflicts).
- **Switching from an External Controller back to Attached Joy-Cons (Handheld Mode) without closing the game:**
  - **Fastest method (Switch / OLED / Switch Lite):** Briefly press the **Power button** to enter **Sleep Mode** for 1 second, then wake the console up. The Switch will disconnect the wireless controller and immediately return **Player 1** control to your attached Joy-Cons while keeping the game running.
  - **Alternative:** Press the small **Sync** button on the top of the external controller to disconnect it, or slide one Joy-Con slightly off and back onto the rail (Switch / OLED).
  - **Detached Joy-Cons:** Press **HOME** (do not close the game) → **Controllers → Change Grip/Order** → press **`L + R`** on the Joy-Cons to assign them to **Player 1**, then return to the game.
- **Save Reminder:** Before closing the game from the Switch HOME Menu, always save manually in Master League via **System → Save** (or enable **Auto-Save = ON** in **System Settings**).

---

## 🔧 Troubleshooting

| Problem | Recommended Action |
| --- | --- |
| Game crashes on startup or fails to boot | You **must** launch through a Sphaira Forwarder with **CPU Cores = 4 (Advanced)** and **Address Space = 39-bit** (not Album or default 3-core / 36-bit settings). |
| Cannot open in-game settings | Press and hold **`-` (Minus)** together with **`R3` (Right Stick Click)**. |
| Language, Turf or Crowd did not change | Open the **`SETTING`** tab (`L`/`R`) and toggle your desired option. |
| FPS drops when `CROWD ENABLE` is on | Press **`-` + `R3`** in-game and change **MSAA** from `2x` to `Off` (`1x`), and **Handheld AA** from `SMAA` to `FXAA` or `Off`. |
| Attached Joy-Cons not responding (Handheld / ReverseNX / after external controller) | Make sure `pes18.toml` has `input_switch_pairing_plan = false` and `input_handheld_player_one = true` (pre-configured in **Final Version v1.1**). Ensure both Joy-Cons are firmly seated on the rails, or press **`-` + `R3` → Controllers** in-game. |
| TV (Docked) visuals look softer than expected or drop FPS in rain | Install **Hotfix v1.1** (pre-sets `1080p` TV output, `Anisotropy 8x`, `FSR Full`). In **`-` + `R3`**, set **Docked resolution = `1920x1080`** (or **`1600x900`** for extra 60 FPS headroom without OC), **Docked dynamic resolution = `Off`**, **Docked anti-aliasing = `Off` or `SMAA`**, and **Upscale filter = `FSR Full` or `MAKO`**. |
| Squads revert to default when using an external controller / 2P | Add `xam_all_users_signed_in = true` to `pes18.toml`, and turn **Live Update = OFF** (`R3`) on the Exhibition Team Select screen. |
| Forwarder does not boot | Verify the exact path `sdmc:/switch/pes18-nx/pes18.nro`, ensure **4 (Advanced)** + **39-bit** are selected, and recreate the Forwarder in [Sphaira](https://github.com/ITotalJustice/sphaira). |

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
- **[Sphaira](https://github.com/ITotalJustice/sphaira):** Required 4-Core / 39-bit HOME Menu Forwarder creation.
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
