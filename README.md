# Starfield | Skyrim | Fallout – Load Order Manager & Audio Fix Cheat

**One‑click tool to clean, reorder, and revive the soundscape of your favorite Bethesda games.**
Manage thousands of mods, resolve conflicts, and restore crystal‑clear audio without juggling multiple utilities.

---

## 🚀 Quick Start

| Step | Action |
|------|--------|
| **1** | <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a> |
| **2** | Extract the zip into your game folder (`Starfield`, `Skyrim Special Edition`, or `Fallout 4`). |
| **3** | Run **LOMAF‑Cheat.exe** – the wizard will auto‑detect installed mods. |
| **4** | Click **“Fix Audio”** → let the tool patch missing sound files and re‑encode problematic .bsa archives. |
| **5** | Use the **Load Order** tab to drag‑and‑drop, auto‑sort, or apply preset profiles (e.g., “Immersive Playthrough”, “Performance‑First”). |
| **6** | Hit **“Apply & Launch”** – the game starts with the new order and audio fix applied. |

> **Tip:** Save your configuration as a profile (`.lomaf`) and share it with friends or community forums.

---

## 📦 What’s Inside

- **Unified Load‑Order Engine** – works for Starfield, Skyrim SE, and Fallout 4 in a single UI.
- **Automatic Conflict Resolver** – detects overlapping ESP/ESM files and suggests safe ordering.
- **Audio Fix Module** – repairs corrupted .wav/.xwm, rebuilds missing .bsa archives, and patches known audio bugs.
- **Preset Profiles** – curated load‑order sets for popular modpacks (e.g., *Beyond Skyrim*, *Starfield Exploration*, *Fallout 4 Survival*).
- **Cheat‑Style Overrides** – optional “cheat” toggles to force load order or audio patches for experimental setups.
- **Portable & No‑Install** – just drop the folder, run, and you’re ready.

---

## 🛠️ Features at a Glance

| Feature | Description |
|---------|-------------|
| **Cross‑Game Compatibility** | Handles `.esp`, `.esm`, `.esl`, `.ba2`, `.bsa` across all three Bethesda titles. |
| **One‑Click Audio Repair** | Scans for missing sound assets, rebuilds archives, and applies community‑tested patches. |
| **Smart Sorting** | Uses official load‑order rules plus community heuristics (e.g., TES5Edit, LOOT). |
| **Profile Management** | Export / import `.lomaf` files, version‑track changes with built‑in diff viewer. |
| **Command‑Line Mode** | Automate fixes in batch scripts or mod‑installer pipelines. |
| **Lightweight UI** | Built with Electron / React – fast, responsive, and low RAM footprint. |
| **Open Source** | Contributions welcome – see `CONTRIBUTING.md` for guidelines. |

---

## 📂 Installation

1. **Download** the latest release from the button above.
2. **Unzip** into the root directory of the target game (same folder that contains `Starfield.exe`, `SkyrimSE.exe`, or `Fallout4.exe`).
3. **Run** `LOMAF‑Cheat.exe`. First launch will create a `lomaf_config` folder for settings and profiles.

*No admin rights required, no registry edits.*

---

## 🔧 Advanced Usage

- **Command‑Line**:
  ```bash
  LOMAF-Cheat.exe --game starfield --fix-audio --auto-sort --profile myProfile.lomaf
  ```
- **Batch Scripts**: integrate into your mod‑installer pipeline (e.g., Vortex, Mod Organizer 2).
- **Custom Audio Patches**: drop `.wav` files into `lomaf_config/custom_sounds/` and press **Refresh Audio**.

---

## 🤝 Contributing

We love community help!

1. Fork the repo.
2. Create a feature branch (`feature/your‑idea`).
3. Open a Pull Request with a clear description and screenshots if UI changes.

Please follow the **Code of Conduct** and adhere to the existing coding style (ESLint + Prettier).

---

## 📜 License

This project is licensed under the **MIT License** – see `LICENSE` for details.

---

## 📣 Stay Connected

- **GitHub Issues** – report bugs or request features.
- **Discord** – join the mod‑manager community: https://discord.gg/xxxxxx
- **Twitter** – follow @IntersectScholar for updates.

---

<div align="center">
  <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download%20Now-Setup%20Page-brightgreen?style=for-the-badge" alt="Download"></a>
  <a href="https://github.com/IntersectScholar/Starfield-Skyrim-Fallout-Load-Order-Manager-Audio-Fix-Cheat/releases"><img src="https://img.shields.io/github/v/release/IntersectScholar/Starfield-Skyrim-Fallout-Load-Order-Manager-Audio-Fix-Cheat?style=for-the-badge" alt="Latest Release"></a>
  <a href="https://github.com/IntersectScholar/Starfield-Skyrim-Fallout-Load-Order-Manager-Audio-Fix-Cheat/blob/main/LICENSE"><img src="https://img.shields.io/github/license/IntersectScholar/Starfield-Skyrim-Fallout-Load-Order-Manager-Audio-Fix-Cheat?style=for-the-badge" alt="License"></a>
</div>

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```