# Fallout‑3‑Cheats

<div align="center">
 <a href="https://github.com/varnishscreenretort5/DSDD/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-ea580c?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-2563eb?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-4f46e5?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-0d9488?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-16a34a?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
</div>

**A modular, open‑source toolkit for enhancing the Fallout 3 experience.**
This repository contains a collection of scripts, configuration files, and documentation that allow you to adjust gameplay, tweak visual settings, and manage in‑game assets without modifying the original game files. The project is designed for enthusiasts who want to experiment with the engine, create custom mods, or simply fine‑tune the game’s performance on modern hardware.

> **⚠️ Disclaimer**
> The contents are intended for personal use on legally owned copies of Fallout 3. The repository does **not** provide or facilitate the distribution of copyrighted material. Always respect the End‑User License Agreement of the game.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Quick Start Guide](#quick-start-guide)
- [Configuration and Customization](#configuration-and-customization)
- [Compatibility Matrix](#compatibility-matrix)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

Fallout 3, released by Bethesda Softworks in 2008, remains a beloved open‑world RPG. Over the years, the community has built a vibrant ecosystem of mods, tools, and performance patches. This repository consolidates many of those solutions into a single, well‑structured project, making it easier for both newcomers and seasoned modders to get their game running at optimal settings.

The core idea is to keep the original game files untouched, while providing a lightweight wrapper that injects configuration changes at runtime. This approach preserves the integrity of the game’s data, ensures compatibility with future patches, and reduces the risk of accidental corruption.

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Dynamic Resolution Scaling** | Adjust the target resolution on the fly, with optional anti‑aliasing presets. |
| **GPU‑Optimized Shaders** | Replace default shaders with a set of open‑source, performance‑friendly alternatives. |
| **Customizable UI Layout** | Reposition HUD elements, resize fonts, and enable dark‑mode themes. |
| **Audio Tweaks** | Fine‑grained control over volume levels, spatialization, and background music playback. |
| **Script Injection Framework** | Seamlessly load Lua or Python scripts that modify gameplay logic, without altering the base game. |
| **Asset Browser** | Inspect and replace textures, models, and sounds via a simple GUI. |
| **Performance Monitor** | Real‑time FPS counter, frame‑time graph, and memory usage statistics. |
| **Multi‑Platform Support** | Works on Windows (64‑bit), macOS (Intel & Apple Silicon via Wine), and Linux (through Proton). |
| **Extensible Architecture** | Add new modules or override existing ones by dropping files into the `modules/` directory. |

---

## Quick Start Guide

> **Prerequisites**
> • A legal copy of Fallout 3 installed on your system.
> • Python 3.10+ (for the script engine).
> • Git (optional, for cloning the repository).

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Fallout-3-Cheats.git
cd Fallout-3-Cheats
```

> If you prefer a ZIP download, extract it to any folder.

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

The script engine relies on `PyYAML`, `Pillow`, and a few other lightweight packages.

### 3. Launch the Wrapper

```bash
python launch.py --config config.yaml
```

The wrapper will detect the installed Fallout 3 directory, inject the configuration, and start the game. If the wrapper cannot locate the game, use the `--path` flag to specify the installation folder manually.

### 4. Adjust Settings

Open `config.yaml` in your favorite editor. The file is fully commented and includes all available options. For example:

```yaml
resolution: 2560x1440
antialiasing: true
shader_pack: "optimize"
ui:
 dark_mode: true
 font_size: 18
audio:
 master_volume: 0.85
 music_volume: 0.6
```

Save the file and restart the wrapper to apply changes.

### 5. Using the Asset Browser

After launching, press **F12** to open the Asset Browser. Navigate to `textures/`, `models/`, or `sounds/`. Drag and drop a new file onto an existing asset to replace it. The browser automatically handles format conversion and caching.

---

## Configuration and Customization

The heart of this toolkit is the `config.yaml` file, which offers granular control over every aspect of the game. Below is a deeper dive into each section.

### General Settings

| Option | Type | Default | Notes |
|--------|------|---------|-------|
| `game_path` | string | auto‑detect | Path to the Fallout 3 installation. |
| `log_level` | string | `info` | Accepts `debug`, `info`, `warning`, `error`. |

### Rendering

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `resolution` | string | `1920x1080` | Target screen resolution. |
| `fullscreen` | bool | `true` | Toggle between fullscreen and windowed mode. |
| `vsync` | bool | `true` | Enable vertical sync for tear‑free output. |
| `antialiasing` | bool | `false` | Turn on MSAA. |
| `shader_pack` | string | `default` | Choose between `default`, `optimize`, `high_quality`. |

### UI & HUD

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `font_size` | int | `16` | Size of the in‑game font. |
| `dark_mode` | bool | `false` | Switch to a darker theme for low‑light environments. |
| `show_fps` | bool | `true` | Display the real‑time FPS counter. |

### Audio

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `master_volume` | float | `1.0` | Overall sound level. |
| `music_volume` | float | `0.8` | Background music volume. |
| `sfx_volume` | float | `0.9` | Sound effect volume. |
| `spatialization` | bool | `true` | Enable 3‑D audio effects. |

### Script Engine

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `script_dir` | string | `scripts/` | Folder where Lua/Python scripts are loaded from. |
| `auto_reload` | bool | `true` | Watch for changes and reload scripts automatically. |
| `allowed_scripts` | list | `[]` | Whitelist of script names that are allowed to run. |

### Performance

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `max_framerate` | int | `60` | Cap the framerate to a maximum value. |
| `memory_limit` | int | `4096` | Limit the amount of RAM the game can consume (MB). |

All options are thoroughly validated by the wrapper, and any misconfiguration will result in a clear error message.

---

## Compatibility Matrix

| Platform | OS | GPU | DirectX | Notes |
|----------|----|-----|---------|-------|
| Windows | 10/11 | AMD/Intel/NVIDIA | DX9 | Full support. |
| macOS | Big Sur + | AMD/Intel | DX9 via Wine | Requires `wine` and `dxvk`. |
| Linux | Ubuntu 22.04+ | AMD/Intel/NVIDIA | DX9 via Proton | Proton 6.0+ recommended. |

### Known Issues

- **macOS**: Certain shader packs may trigger a crash on Apple Silicon; use the `optimize` pack instead.
- **Linux**: The asset browser may fail to load `.dds` textures; convert them to `.png` first.
- **Windows 7**: The wrapper does not support legacy DirectX 9 drivers; upgrade your GPU driver or use the `high_quality` shader pack.

If you encounter an issue on a platform not listed here, feel free to open an issue on GitHub with detailed logs.

---

## Frequently Asked Questions

| Question | Answer |
|----------|--------|
| **How do I reset the configuration to defaults?** | Delete or rename `config.yaml`. The wrapper will regenerate a fresh copy on next launch. |
| **Can I share my custom scripts with the community?** | Yes! Place them in the `scripts/` folder and publish them under the same license. |
| **Why does my FPS drop after enabling `high_quality` shaders?** | The `high_quality` pack uses more complex lighting calculations. Lower the resolution or disable anti‑aliasing to regain performance. |
| **Is there a way to toggle the wrapper on/off without editing the config?** | Launch the wrapper with `--toggle` to enable or disable the wrapper at runtime. |
| **Can I use the wrapper with Steam Play on Linux?** | Absolutely. Run the wrapper inside the Proton prefix or launch it from the Steam overlay. |
| **Do I need to patch the game manually?** | No. The wrapper handles all necessary patches automatically during the first launch. |
| **Where can I find the log files?** | Logs are written to `logs/` in the repository root. Set `log_level: debug` for more verbosity. |

---
