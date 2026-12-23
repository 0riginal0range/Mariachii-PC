<div align="center">

# Mariachii PC

![Platform](https://img.shields.io/badge/Platform-Linux-blue)
![Graphics](https://img.shields.io/badge/Graphics-Vulkan%201.3-red)
![Emulation](https://img.shields.io/badge/Emulation-HLE-purple)
![License](https://img.shields.io/badge/License-GPL--3.0-green)

**Switch 2 (NX2) emulation for PC**

[Compatibility](#compatibility) · [Getting started](#getting-started) · [Building](#building-from-source) · [Contributing](#contributing) · [License](#license)

</div>

---

## ⚠️ Mariachii PC is not a piracy project

- **Piracy is not condoned.** Only run software you are legally authorised to use.
- **Unencrypted software only**, such as `.nro` homebrew and unencrypted `.nup` packages.
- **Nothing proprietary is included.** No games, firmware, BIOS or keys.
- **No decryption.** The project does not decrypt games or bypass copy protection.
- **Do not share or request** games, firmware, keys or circumvention guides here.

---
## Known bugs

[Fixed] Art does not work and auto updates does not work

## About

Mariachii PC is an experimental NX2 emulator for desktop computers, related to [PS5_Mariachii](https://github.com/mihawk-99/PS5_Mariachii) by mihawk-99. It is not a fork of Lichii or any Yuzu-derived project. See `NOTICE.md` for third-party components and credits.

## Architecture

| Component | Role |
|---|---|
| Loader | Reads and starts the software |
| CPU | Translates guest ARM64 code to x86-64 |
| Kernel (HLE) | Provides the system services software calls |
| Memory | Manages guest memory |
| GPU / Shader | Translates graphics commands and shaders to Vulkan |
| Audio / Input | Handles sound and controllers |

## Compatibility

**Mariachii PC is experimental.** Expect graphical errors, crashes, freezes and software that does not start. Performance varies by title and hardware.

## Getting started

### Requirements

- 64-bit Linux
- x86-64 CPU with AVX2
- GPU and driver with Vulkan 1.3 support
- 8 GB RAM minimum (16 GB recommended)
- Windows coming soon

### Installation

1. Download the latest build from the [Releases](../../releases) page.
2. Extract it to a folder of your choice.
3. Put your authorised, unencrypted software in the `roms/` folder.
4. Start Mariachii PC and choose **Refresh library**.

Back up your `save/` folder before testing a new build.

## License

Mariachii PC is free software under the [GNU General Public License v3.0](LICENSE), provided without warranty. Third-party components keep their own licences.

All trademarks belong to their respective owners. Mariachii PC is not affiliated with, sponsored by or endorsed by Nintendo or Sony.
