# EVE Combat AI — Starfield Mod

**The first Starfield mod that uses a real AI language model to coordinate enemy tactics in real-time.**

A small LLM (Qwen3) runs 100% locally on your GPU and makes tactical decisions for enemy squads every 10 seconds during combat. Vanilla Starfield enemies fight like individuals — with EVE, they fight as a team.

## Download

**[Download from Releases](https://github.com/dysmorphis-hub/EveCombat/releases)**

Pick your model:
- **1.7B (Recommended)** — 1.7 GB download, needs RTX 2060+ / RX 5700+ (6+ GB VRAM)
- **0.6B (Light)** — 872 MB download, needs GTX 1060+ / RX 5500+ (4+ GB VRAM)

## Features

- 100% local — the LLM runs on your GPU, no cloud, no data leaves your PC
- Real-time tactical decisions — not scripted, not random, actually reasoned
- Four combat strategies: Suppress, Cover, Flank, Regroup
- Supports NVIDIA (CUDA) and AMD (Vulkan) GPUs
- Works with any enemy encounter

## Requirements

- Starfield (Steam, version 1.16.242)
- [Starfield Script Extender (SFSE) v0.2.20+](https://www.nexusmods.com/starfield/mods/106)
- [Cassiopeia Papyrus Extender v8.0+](https://www.nexusmods.com/starfield/mods/10896)
- [Address Library for SFSE Plugins](https://www.nexusmods.com/starfield/mods/3256)
- NVIDIA GPU (GTX 1060+) or AMD GPU (RX 5000+)
- Windows 10 or 11

## Installation

1. Download the 7z for your GPU from [Releases](https://github.com/dysmorphis-hub/EveCombat/releases)
2. Extract the archive
3. Run `install.bat`
4. Follow the prompts (Starfield path auto-detected)
5. Double-click **EVE Combat AI** on your desktop to launch

## How to Play

1. Start EVE via the desktop shortcut (select NVIDIA or AMD on first launch)
2. Launch Starfield via `sfse_loader.exe`
3. EVE is ON by default — enter combat and watch the AI coordinate

## Nexus Mods Page

[https://www.nexusmods.com/starfield/mods/17237](https://www.nexusmods.com/starfield/mods/17237)

Comments, bug reports, and feature requests welcome on the Nexus page.

## License

EVE Combat AI is proprietary software. All rights reserved.
See [LICENSES.txt](LICENSES.txt) for third-party component licenses.

The [sfse_http SFSE plugin](https://github.com/dysmorphis-hub/sfse_http) is open source (GPL-3.0).
