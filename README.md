# AML for Linux

A rebuild of the **Alternative Mod Launcher (AML)** for **XCOM 2: War of the Chosen**, aimed at running natively on Linux.

AML is a replacement for the default XCOM 2 game launcher. It handles mod management, Steam Workshop integration, profiles, configuration editing and compatibility checks. The original AML is a Windows-only .NET Framework application. This project brings the same functionality to Linux.

> **Status:** early development. Nothing is usable yet.

## Origin and credits

This project is based on the original Alternative Mod Launcher by the X2CommunityCore team:

- Upstream repository: <https://github.com/X2CommunityCore/xcom2-launcher>
- Upstream wiki: <https://github.com/X2CommunityCore/xcom2-launcher/wiki>

All credit for the original design, features and code goes to the AML authors and contributors. This rebuild is not affiliated with or endorsed by the upstream project, Firaxis Games or 2K.

XCOM, XCOM 2 and War of the Chosen are trademarks of Take-Two Interactive Software, Inc. The XCOM 2 and War of the Chosen logos and icons are property of Firaxis Games and are not included in this repository.

## Goals

- Feature parity with the upstream AML for XCOM 2: War of the Chosen
  - Mod discovery from local and Steam Workshop folders
  - Mod categories and profiles
  - Per-mod configuration editing
  - Basic compatibility checks (duplicate IDs, class and screen listener conflicts)
  - Writing the active mod list (`XComModOptions.ini`) and cleaning up `XComEngine.ini`
  - Launching the game with the selected mods and arguments
- Native Linux support, including Steam (native and Flatpak) with the game running under Proton
- Compatibility with existing AML settings where practical

## Requirements

- Linux (x86_64)
- Steam with XCOM 2 and the War of the Chosen expansion installed

Build requirements will be documented once the tech stack is settled.

## Building

_To be documented._

## Contributing

Issues and pull requests are welcome. Because this is a derivative work of a GPLv3 project, all contributions are accepted under the GPLv3 (see [License](#license)).

## License

This project is licensed under the **GNU General Public License v3.0**, the same license as the upstream Alternative Mod Launcher. See [LICENSE](LICENSE) for the full text.

Code derived from the upstream project remains copyright of its original authors. Modified files carry a notice of the changes, as required by section 5 of the GPLv3.
