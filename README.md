# Mod Manager (MM)

**Mod Manager (MM)** is a mod manager and launcher for **XCOM 2: War of the Chosen** on Linux.

MM replaces the game's default launcher. With it you put together a modded setup, check that every mod's dependencies are met and that mods don't conflict, and then launch the game. It builds on the ideas of the **Alternative Mod Launcher (AML)**, a Windows-only .NET Framework application. MM is a separate rebuild in Rust, for Linux only.

> **Status:** early development. Nothing is usable yet.

## Origin and credits

This project is based on the original Alternative Mod Launcher by the X2CommunityCore team:

- Upstream repository: <https://github.com/X2CommunityCore/xcom2-launcher>
- Upstream wiki: <https://github.com/X2CommunityCore/xcom2-launcher/wiki>

All credit for the original design, features and code goes to the AML authors and contributors. MM is not affiliated with or endorsed by the upstream project, Firaxis Games or 2K.

XCOM, XCOM 2 and War of the Chosen are trademarks of Take-Two Interactive Software, Inc. The XCOM 2 and War of the Chosen logos and icons are property of Firaxis Games and are not included in this repository.

## Goals

- Security first: mods containing programs, scripts or links outside their folder are blocked, and every update is checked
- Campaigns tied to their saves, and frozen so Workshop updates can't break them
- A working setup: dependencies resolved through the whole chain, conflicts detected, and a check before launch
- Themed mod lists that players can subscribe to (UI, quality of life, …)
- Clear credit to mod authors, and easy ways to give them feedback
- Profiles, mod settings editing, and launching through Steam, including on the Steam Deck
- Importing settings from AML

The full user requirements are in [docs/requirements.md](docs/requirements.md).

## Requirements

- Linux (x86_64), including the Steam Deck
- Steam with XCOM 2 and the War of the Chosen expansion installed
- To build: a stable [Rust](https://www.rust-lang.org/) toolchain

## Building

_To be documented._

## Contributing

Issues and pull requests are welcome. Because this is a derivative work of a GPLv3 project, all contributions are accepted under the GPLv3 (see [License](#license)).

## License

This project is licensed under the **GNU General Public License v3.0**, the same license as the upstream Alternative Mod Launcher. See [LICENSE](LICENSE) for the full text.

Code derived from the upstream project remains copyright of its original authors. Modified files carry a notice of the changes, as required by section 5 of the GPLv3.
