<p align="center">
  <img src="assets/logo.png" alt="Xenoblade Chronicles Recompiled" width="720">
</p>

<p align="center">
  A native PC recompilation project for the Xenoblade Chronicles series, targeting Windows and Linux.
</p>

<p align="center">
  <img alt="Status: 0.1.0 alpha" src="https://img.shields.io/badge/status-0.1.0%20alpha-orange?style=flat-square">
  <img alt="Release targets: Windows and Linux x86-64" src="https://img.shields.io/badge/release%20targets-Windows%20%2B%20Linux%20x86--64-0078d4?style=flat-square">
  <a href="../../releases/latest"><img alt="Download the 0.1.0 alpha" src="https://img.shields.io/badge/download-0.1.0%20alpha-2ea44f?style=flat-square"></a>
  <a href="https://discord.gg/kSXPe7VFhF"><img alt="Discord" src="https://img.shields.io/badge/Discord-join-5865f2?style=flat-square&logo=discord&logoColor=white"></a>
</p>

<p align="center">
  <a href="#project-status">Status</a> ·
  <a href="#the-public-alpha">Alpha</a> ·
  <a href="#development-progress">Progress</a> ·
  <a href="#development-roadmap">Roadmap</a> ·
  <a href="#community--contributing">Contribute</a> ·
  <a href="#support-me">Support</a>
</p>

## Project Status

**0.1.0 public alpha · Windows first · Linux to follow**

Xenoblade Chronicles Recompiled is my native PC port project, starting with **Xenoblade Chronicles: Definitive Edition**. I am developing a PC runtime and Vulkan renderer from the original version, with the aim of making the game feel like it was built for PC.

Version 0.1.0 is an early alpha for Windows. **[Download it from Releases](../../releases/latest).** The download is the launcher Setup (launcher 1.0.0), which builds game version 0.1.0 Alpha. I will keep releasing fixes on top of it, and the launcher offers them as updates.

| Area | Current status |
| --- | --- |
| Windows | Early alpha. Parts of the game have been played; not a complete playthrough. |
| Native Linux x86-64 | In development; it cannot be installed yet. |
| Source code | Private. |

## The Public Alpha

An alpha is an early test build, not a finished port. Expect bugs, crashes, performance differences and unfinished parts. Keep your own backup of anything you care about.

### Requirements

- 64-bit Windows (I test on Windows 11).
- A processor with AVX2. Intel processors are entirely untested, as I do not have one, so reports from them are especially useful.
- A graphics card and driver with Vulkan 1.3. I have tested NVIDIA; AMD and Intel are largely untested, so reports from them are especially useful.
- Your own lawfully obtained game files, the **2.0.0 update** and keys. Other game versions are not supported yet. I do not provide game files, firmware, keys or saves, and I will not help anyone obtain them.

### What to expect

- Setup is not code-signed, so Windows SmartScreen may warn that it does not recognise it.
- The launcher builds the game from your own files on your PC. The first install takes a long time and needs plenty of free space; the launcher checks before it starts.
- The game can run at 60 or 30 FPS (F1 menu). 60 is not held in heavy scenes, and game speed at 60 has only been checked in places. Choose 30 if motion looks wrong.
- Higher resolutions, an F1 settings menu and controller support are in. I recommend playing with a controller: keyboard and mouse work but are awkward in this version. Widescreen, upscalers and mod support are goals for later.
- Textures and models sometimes pop. The game's own anti-aliasing, blur and sharpening are on, as on the console; F1 > Graphics turns each off for a sharper image.
- During install, Xbox and PS5 DualSense button prompts by CompC are downloaded from GameBanana to your PC ([Xbox](https://gamebanana.com/mods/694794), [DualSense](https://gamebanana.com/mods/541180)). The prompts follow the controller you press. There are no keyboard prompts yet.

### Reporting during alpha testing

Reporting is off unless you turn it on. The launcher asks once, and you can change your answer in Settings. If you turn it on, it sends your graphics card and driver, new graphics pipeline records and shader data types (no game files), a short summary after each play session (how long it lasted, frame rate and stutters, drawing problems and error lines), and, after a crash, the error and the end of the game log. If you take a glitch snapshot (F9), it also sends that picture of the game and how it was drawn. Bug reports and Discord linking are separate and always your choice. Turning reporting on is a big help during the alpha. The [privacy page](https://xc.glitxh.tech/privacy) has the details.

Report problems through the launcher or on [Discord](https://discord.gg/kSXPe7VFhF). Say what you were doing, what happened and whether it happens again, with your hardware. Never include game files, saves, keys, personal paths or full private logs.

## What "native" means for this project

Recompilation is only one part of a native PC port. I am replacing the original platform-facing services for graphics, audio, input, files and threading with PC-facing equivalents.

This is a recompilation, not an emulator: the game's own code is translated to PC code before you play, and no CPU emulator or just-in-time translator runs. No Switch system service is emulated. I am not claiming that every original platform dependency is gone, so here is what still stands in for the console, which emulators call high-level emulation:

- The system kernel: threads, locks, events and memory calls, replaced with my own code.
- Parts of Nintendo's SDK: files and saves, audio, video playback, time, settings, account, add-on content, controllers and rumble, replaced with my own code.
- Graphics: the game's NVN calls are redrawn with Vulkan, and its shaders are translated for your GPU.
- Fixed answers where a PC has no equivalent: docked mode, always in focus, no system messages, one local user and one player. Nintendo's play reports are discarded, not sent.

Nintendo's SDK library from your own copy of the game is still translated and used; I plan to remove the need for it.

My goal is a game that feels like it was built for PC from the start. Higher-resolution options have been demonstrated in development; higher frame rates, widescreen, optional upscaling and more PC settings remain goals. I am working toward separating game timing and rendering without changing gameplay behavior.

## Development Progress

<!-- progress:start -->
<p align="center"><img src="assets/progress/overall.svg?v=146947e6" alt="Overall progress estimate" width="180"></p>

<p align="center"><img src="assets/progress/bars.svg?v=146947e6" alt="Progress by area" width="620"></p>


<p align="center"><img src="assets/progress/wheel-testing.svg?v=146947e6" alt="Testing" width="150"> <img src="assets/progress/bars-testing.svg?v=146947e6" alt="Testing by area" width="520"></p>
<p align="center"><img src="assets/progress/wheel-tooling.svg?v=146947e6" alt="Developer tools" width="150"> <img src="assets/progress/bars-tooling.svg?v=146947e6" alt="Developer tools by area" width="520"></p>
<p align="center"><img src="assets/progress/wheel-product.svg?v=146947e6" alt="Launcher and installer" width="150"> <img src="assets/progress/bars-product.svg?v=146947e6" alt="Launcher and installer by area" width="520"></p>
<p align="center"><img src="assets/progress/wheel-extras.svg?v=146947e6" alt="Optional extras" width="150"> <img src="assets/progress/bars-extras.svg?v=146947e6" alt="Optional extras by area" width="520"></p>
<p align="center"><img src="assets/progress/wheel-platforms.svg?v=146947e6" alt="Other versions and platforms" width="150"> <img src="assets/progress/bars-platforms.svg?v=146947e6" alt="Other versions and platforms by area" width="520"></p>

<sub>Estimates by area, last updated 2026-12-31. Hand-reviewed estimates per part of the project.</sub>
<!-- progress:end -->

The overall estimate tracks the first game, not the whole series or a release date. It measures what has been built. How much has been tested is shown separately, and estimates can change as testing uncovers more work.

### What I am working on

- Crashes and graphical faults reported by testers.
- Graphics accuracy, the rest of the native renderer, stutters and long-session stability.
- Testing more of the game on AMD, Intel and NVIDIA.
- Native Linux installation and launcher parity.

## Development Roadmap

These stages overlap. They describe what needs to be ready, not a release calendar.

### 1. Native runtime and renderer

**In development.** The game plays on the native runtime. Renderer, performance and stability work continues.

### 2. Public alpha

**Out now for Windows** (0.1.0). Native Linux x86-64 follows once its installation and launcher are ready and tested.

### 3. Beta and first full release

**Planned.** The first full release of **Xenoblade Chronicles: Definitive Edition** is planned for **Windows and native Linux x86-64**. The source code stays private throughout alpha and beta.

### 4. Additional games and editions

**Planned.** After the Definitive Edition port, I plan to support **Xenoblade Chronicles 2**, **Xenoblade Chronicles 3** and **Xenoblade Chronicles X: Definitive Edition**. The standalone release of **Xenoblade Chronicles 2: Torna ~ The Golden Country** remains under consideration.

**I plan to support the Nintendo Switch 2 Edition of every Xenoblade game the project targets that has one.** For each game, the original Switch edition leads, and Switch 2 work builds on the same foundation. For Definitive Edition, Switch 2 work is on hold while I close the remaining gaps in the original version's renderer. It is not supported yet, and the two editions do not have to release together.

I also want to support more game update versions over time. The initial compatibility target is version 2.0.0; final requirements will be documented with the approved candidate.

### Later: Linux ARM64 and Android

**Planned for later.** These are separate targets from the first desktop release, with no announced date.

## More Xeno Projects

Xenoblade Chronicles: Definitive Edition is the current focus. Two separate native PC port projects are planned for later:

- [Xenogears Recompiled](https://github.com/Glitxhhh/XenogearsRecompiled): A planned native PC port of Xenogears.
- [Xenosaga Recompiled](https://github.com/Glitxhhh/XenosagaRecompiled): Planned native PC ports of the Xenosaga trilogy.

Follow those repositories for updates. Neither project has a public build or release date.

## Community & Contributing

Join the **Xenoblade Chronicles Recompiled Discord server** to follow progress, discuss the project and meet others interested in native recompilation and reverse engineering.

**[Join the Official Discord Server](https://discord.gg/kSXPe7VFhF)**

### Interested in Helping With Development?

**I am currently the sole developer on this project**, and a project of this size involves a great deal of reverse engineering, programming, debugging and testing. If you are an experienced developer and want to help, I would be glad to hear from you.

Help would be especially valuable in these areas:

- **C/C++:** native runtime, systems programming and performance work.
- **Reverse engineering:** ARM64 analysis, executable formats, game internals and Nintendo Switch system interfaces.
- **Graphics:** Vulkan, shader translation and rendering compatibility.
- **Recompilation and tooling:** static recompilation, binary analysis, build systems and development utilities.
- **Testing and debugging:** finding runtime issues, investigating crashes and improving compatibility.

**To get involved, join the Discord server and message me directly ([@Glitxhhh](https://github.com/Glitxhhh)).** I can discuss your experience and the areas you would like to work on, and invite suitable contributors to the **private source repository**, where active development takes place. The project is private for now, but it does not have to stay a one-person effort.

## Support Me

I develop this project myself, in my free time alongside my other responsibilities. If you enjoy following my work and want to support me as an individual developer, you can send a voluntary personal donation. Every contribution is appreciated, whatever its size.

### Donation Methods

[![Ko-fi](https://img.shields.io/badge/Ko--fi-donate-ff5e5b.svg?logo=ko-fi&style=for-the-badge)](https://ko-fi.com/glitxh)
[![Patreon](https://img.shields.io/badge/Patreon-donate-f96854.svg?logo=patreon&style=for-the-badge)](https://patreon.glitxh.tech/)
[![BTC](https://img.shields.io/badge/BTC-donate-f7931a.svg?logo=bitcoin&style=for-the-badge)](https://www.blockchain.com/explorer/addresses/btc/bc1qnwtms7pp8hdfqnuunvs3juwskgu7tartd532pz)
[![ETH](https://img.shields.io/badge/ETH-donate-3c3c3d.svg?logo=ethereum&style=for-the-badge)](https://etherscan.io/address/0x48240481C69904C35EC41B4f4eBE41Af05D81975)
[![SOL](https://img.shields.io/badge/SOL-donate-9945ff.svg?logo=solana&style=for-the-badge)](https://explorer.solana.com/address/8gLiGa61utSAyqRGy4QtoVzP6BNkL3GjQZZBpuRtY8hK)
[![USDT TRC20](https://img.shields.io/badge/USDT--TRC20-donate-26a17b.svg?logo=tether&style=for-the-badge)](https://tronscan.org/#/address/TDgQTrr4i3ivJQtQpYB5M3nEw92VkAmC6D)

<details>
<summary>Cryptocurrency addresses (click to expand)</summary>

| Network | Address |
| --- | --- |
| Bitcoin (BTC) | `bc1qnwtms7pp8hdfqnuunvs3juwskgu7tartd532pz` |
| Ethereum (ETH) | `0x48240481C69904C35EC41B4f4eBE41Af05D81975` |
| Solana (SOL) | `8gLiGa61utSAyqRGy4QtoVzP6BNkL3GjQZZBpuRtY8hK` |
| Tron (TRX / USDT-TRC20) | `TDgQTrr4i3ivJQtQpYB5M3nEw92VkAmC6D` |

The Ethereum address is also used on compatible networks including Base, Linea, BNB Chain, Polygon, Optimism, Arbitrum, and Arc. Verify that your wallet is using the correct network before making a transfer.

</details>

Donations are voluntary personal gifts to me as an individual developer. They are not payment for the project, a product or a service, and they are not a purchase of, or investment in, the project or any software. They do not give any right to early access, specific features, support, or a release date, and they do not make the project a commercial offering.

<p align="center">
  <img src="assets/icon.png" alt="Xenoblade Chronicles Recompiled icon" width="112">
</p>

## Licence and legal

This repository is the public page and download location; it does not publish the implementation source, which stays private during alpha and beta, and no licence to it is granted here. Third-party components in the download keep their own licences, listed with it.

I do not provide game files, game assets, firmware, keys or saves. Files produced from your own game are for your own lawful use, and I do not grant rights to redistribute third-party material. The project logo and icon are not free to reuse.

Xenoblade, Nintendo, Monolith Soft and related names belong to their owners. This project is unofficial and is not affiliated with or endorsed by them.

---

*Xenoblade Chronicles Recompiled is an independent project developed by Glitxh.*
