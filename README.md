<p align="center">
  <img src="assets/logo.png" alt="Xenoblade Chronicles Recompiled" width="720">
</p>

<p align="center">
  A native PC recompilation project for the Xenoblade Chronicles series, targeting Windows and Linux.
</p>

<p align="center">
  <img alt="Status: in development" src="https://img.shields.io/badge/status-in%20development-orange?style=flat-square">
  <img alt="First public release targets: Windows and Linux x86-64" src="https://img.shields.io/badge/release%20targets-Windows%20%2B%20Linux%20x86--64-0078d4?style=flat-square">
  <img alt="Release: none yet" src="https://img.shields.io/badge/release-none%20yet-lightgrey?style=flat-square">
  <img alt="License: GPL-3.0-or-later" src="https://img.shields.io/badge/license-GPL--3.0--or--later-blue?style=flat-square">
  <a href="https://discord.gg/kSXPe7VFhF"><img alt="Discord" src="https://img.shields.io/badge/Discord-join-5865f2?style=flat-square&logo=discord&logoColor=white"></a>
</p>

<p align="center">
  <a href="#project-status">Status</a> ·
  <a href="#what-native-means-for-this-project">Native PC goals</a> ·
  <a href="#development-progress">Progress</a> ·
  <a href="#development-screenshots--comparisons">Screenshots</a> ·
  <a href="#development-roadmap">Roadmap</a> ·
  <a href="#community--contributing">Contribute</a> ·
  <a href="#support-me">Support</a>
</p>

## Project Status

**Active development · Windows alpha planned · First public release targets Windows and Linux x86-64**

Development begins with the original Nintendo Switch version of **Xenoblade Chronicles: Definitive Edition**. The project uses static ARM64 recompilation, a native runtime, and Vulkan rendering to bring the game to PC without requiring an emulator during gameplay once the port is complete.

Windows is the primary development platform, and native Linux x86-64 support is in development. Linux ARM64 and Android are planned for later.

**Nintendo Switch 2 Editions (NX2) are on the roadmap.** We plan to support the original Switch releases and every official Switch 2 Edition for the Xenoblade games we target. We also want to support as many game update versions as practical, with tested versions listed as they’re verified.

There is no public build, installer, or announced release date.

## What “native” means for this project

Recompiling the game's ARM64 code is only one part of a native PC port. The game also depends on Switch services for graphics, audio, input, files, threading, and other system functions. This project is replacing those dependencies with native PC implementations. Some transitional components are still used during development. The goal for the finished port is to run without an emulator or high-level emulation (HLE) of Switch services during gameplay.

The goal is a game that feels like it was built for PC from the start. That includes higher rendering resolutions and frame rates, optional upscaling, and PC controls in the game's own settings menu. We're working to separate game logic and timing from rendering and display so players can choose their resolution and run at higher frame rates without changing how the game plays. Those are development goals, not features available today.

## Development Progress

<!-- progress:start -->
<p align="center"><img src="assets/progress/overall.svg?v=c67048d6" alt="Overall progress estimate" width="180"></p>

<p align="center"><img src="assets/progress/bars.svg?v=c67048d6" alt="Progress by area" width="620"></p>


<p align="center"><img src="assets/progress/wheel-testing.svg?v=c67048d6" alt="Testing" width="150"> <img src="assets/progress/bars-testing.svg?v=c67048d6" alt="Testing by area" width="520"></p>
<p align="center"><img src="assets/progress/wheel-tooling.svg?v=c67048d6" alt="Developer tools" width="150"> <img src="assets/progress/bars-tooling.svg?v=c67048d6" alt="Developer tools by area" width="520"></p>
<p align="center"><img src="assets/progress/wheel-product.svg?v=c67048d6" alt="Launcher and installer" width="150"> <img src="assets/progress/bars-product.svg?v=c67048d6" alt="Launcher and installer by area" width="520"></p>
<p align="center"><img src="assets/progress/wheel-extras.svg?v=c67048d6" alt="Optional extras" width="150"> <img src="assets/progress/bars-extras.svg?v=c67048d6" alt="Optional extras by area" width="520"></p>
<p align="center"><img src="assets/progress/wheel-platforms.svg?v=c67048d6" alt="Other versions and platforms" width="150"> <img src="assets/progress/bars-platforms.svg?v=c67048d6" alt="Other versions and platforms by area" width="520"></p>

<sub>Estimates by area, last updated 2026-12-30. Hand-reviewed estimates per part of the project.</sub>
<!-- progress:end -->

The overall estimate tracks the first game, not the whole series or a release date. Estimates can change as testing uncovers more work.

Xenoblade Chronicles: Definitive Edition has reached the following milestones.

### What's Been Accomplished

- **Static ARM64 recompilation:** A pipeline that converts the game's ARM64 executable modules into native code.
- **Native Windows runtime:** A dedicated runtime that handles the game's execution, memory management and system services.
- **Vulkan graphics:** A native graphics implementation that processes the game's graphics commands, shaders and textures.
- **Native system integration:** Replacements for game SDK hooks and system services, steadily reducing reliance on the transitional Suyu runtime.
- **Title screen:** The native build renders the title screen.
- **Menu navigation:** Scripted controller input navigates the menus.
- **Save loading:** The game detects and loads an existing save.
- **In-game rendering:** The native build reaches Colony 9 and renders the scene, including terrain, character models and HUD.
- **Faster runtime:** Guest threads now run in parallel, the graphics command-recording path is roughly twice as fast, and an opt-in asynchronous submit path overlaps game code with graphics recording. In an earlier stationary Colony 9 test, the native build ran at roughly 20–25 FPS, up from under 10 in earlier development. This is a historical comparison, not a performance target or benchmark for the whole game.
- **GPU stream-out:** Transform feedback (the GPU stage that generates data such as foliage instances) now runs by default, which fixed the wrong world colours seen without it.

- **In-game settings:** The Windows development build includes an F1 settings menu for display options, an FPS overlay, and input bindings.
- **Cutscene playback:** Internal Windows builds can play cutscene video through the native runtime. This does not imply full movie or audio compatibility.
- **Local installation:** The Windows launcher backend has prepared, verified, and launched an internal installation from user-provided game files, with saves kept separate from managed game files.

### Current Development Focus

- Finish the native Vulkan renderer and improve shader compatibility and visual accuracy.
- Improve frame pacing toward a stable 30 FPS across gameplay and cutscenes.
- Continue replacing transitional runtime components with native implementations.
- Validate controls, audio, saves, and progression across more areas.
- Bring native Linux runtime and launcher support up to release readiness alongside Windows.

## Development Screenshots & Comparisons

> Historical development captures showing earlier rendering milestones. They do not represent final visuals or performance.

These screenshots are real output from internal development builds: side-by-side comparisons of the native renderer against Suyu, and title-screen rendering progress.

### Native Gameplay Progress

The native build loaded an existing save and reached Colony 9. These comparisons show the Suyu reference and the native Vulkan renderer side by side, before and after the character-model fix.

![Earlier Colony 9 comparison showing missing character models](https://dl.glitxh.tech/r/kMVmhvOb.png)

![Later Colony 9 comparison with character models restored](https://dl.glitxh.tech/r/vDWcojnf.png)

**Update:** The issue that kept character models from appearing in the native renderer is fixed. Graphics work now focuses on overall visual accuracy.

### Title Screen Rendering Progress

Three iterations of the title screen, including fixes for visual artifacts and a temporary color-grading regression.

<table>
  <tr>
    <td align="center" width="33%"><img src="https://dl.glitxh.tech/r/9dJXobVa.png" alt="Title screen rendering iteration" width="260"></td>
    <td align="center" width="33%"><img src="https://dl.glitxh.tech/r/TfBZYg0s.png" alt="Title screen rendering iteration with the Monado" width="260"></td>
    <td align="center" width="33%"><img src="https://dl.glitxh.tech/r/38r7rV18.png" alt="Title screen with Xenoblade Chronicles Definitive Edition logo" width="260"></td>
  </tr>
</table>

## Development Roadmap

These phases overlap. They describe what needs to be ready, not a release calendar.

### Phase 1: Native runtime and renderer

**In development.** Complete the core runtime and native Vulkan renderer for the original Nintendo Switch version of **Xenoblade Chronicles: Definitive Edition**. Improve graphics accuracy, shader compatibility, audio, input, and system services.

### Phase 2: Gameplay and platform readiness

**In development.** Improve performance and frame pacing, test more areas and gameplay scenarios, and validate saves and progression. Windows is the primary development platform. Native Linux x86-64 support is being developed in parallel for the first public release.

### Phase 3: Launcher and installation

**In development.** The launcher is designed to prepare, recompile, and install the game locally using files you provide. Validate installation, updates, and launching on Windows and Linux before public release. No game files are bundled.

### Phase 4: Testing and first public release

**Planned.** The first limited alpha is planned for Windows once the native renderer is ready for broader testing. The first general public release of **Xenoblade Chronicles: Definitive Edition** is planned for **Windows and native Linux x86-64**. The project’s source code will remain private throughout both alpha and beta. No testing or release dates have been announced.

### Phase 5: Additional games and editions

**Planned.** After the initial Definitive Edition port, the project plans to support **Xenoblade Chronicles 2**, **Xenoblade Chronicles 3**, and **Xenoblade Chronicles X: Definitive Edition**. The standalone release of **Xenoblade Chronicles 2: Torna ~ The Golden Country** remains under consideration.

**Nintendo Switch 2 Edition (NX2) support is planned for every Xenoblade game the project targets that has an official Nintendo Switch 2 Edition.** This includes Definitive Edition, 2, 3, and X: Definitive Edition.

For each game, the original Nintendo Switch edition (NX1) leads. Once its native runtime and renderer are ready, NX2 development can continue in parallel with NX1 testing and improvements. Both editions share that foundation, with additional renderer work where NX2 needs it.

For **Xenoblade Chronicles: Definitive Edition**, NX2 work is on hold while we close the remaining gaps in the NX1 renderer. Once that foundation is ready, NX2 work can resume alongside ongoing NX1 development. NX2 isn’t supported yet, and the two editions do not have to release together.

### Future platforms: Linux ARM64 and Android

**Planned for later.** Native Linux ARM64 (AArch64) and Android are separate targets from the first desktop release. Neither is part of the initial release plan, and there is no announced release date for either target.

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

**To get involved, join the Discord server and message me directly ([@Glitxhhh](https://github.com/Glitxhhh)).** We can talk about your experience and the areas you would like to work on, and I can invite suitable contributors to the **private source repository**, where active development takes place. The project is private for now, but it does not have to stay a one-person effort.

## What to Expect

This repository tracks development updates and will link to testing instructions and installation documentation when available. Source code will not be published during alpha or beta. Source publication is planned for a later stage; timing and scope will be announced separately.

The launcher will create a local installation using game files you supply. The project does not distribute game files, firmware, or encryption keys.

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

## How This Project Is Developed

In the interest of transparency, large language models (LLM coding assistants), including **Claude and Codex**, are involved in this project's development.

These tools assist with code generation, analysis, debugging, research, and implementation of technical components.

I am the project's lead developer and a working programmer. I establish the project's goals, architecture, and technical direction, direct and review the assistants' work, test the results, and make the final decisions regarding implementation.

**AI assistants are development tools used under my direction, not substitutes for developer oversight or engineering decisions.**

<p align="center">
  <img src="assets/icon.png" alt="Xenoblade Chronicles Recompiled icon" width="112">
</p>

## License

The original source code of Xenoblade Chronicles Recompiled is licensed under the **GNU General Public License, version 3 or any later version (GPL-3.0-or-later)**.

See [LICENSE](LICENSE) for the full license text.

The license covers only this project's original source code. It does not cover:

- Original game code or copyrighted assets.
- Game dumps, updates, or downloadable content.
- User-provided firmware, encryption keys, or save files.
- Files generated from copyrighted game content.
- Third-party components governed by their own licenses.

For additional information, see [LICENSE-SCOPE.md](LICENSE-SCOPE.md).

---

*Xenoblade Chronicles Recompiled is an independent project developed by Glitxh.*
