> [!WARNING]
> **Kora Framework is in alpha and actively being developed.**
>
> This resource is a work in progress. Features may be incomplete or unstable,
> and APIs, configuration, and behavior may change. It is not ready for production use.
>
> **Help shape Kora:** try it out, share feedback, report bugs through this
> repository’s Issues, and contribute improvements through pull requests.

# kora_utils

A bundle of small always-on world and player tweaks for the Kora framework, built on kora_lib and sharing one tick coordinator: idle-camera kill, weapon-wheel removal, wanted-level suppression, zeroed health regen, crouch, seatbelt/harness, world depop, and weapon/vehicle blacklists.

Documentation lives in [`.workspace/docs/`](.workspace/docs/index.md) (start with `index.md`; features in `features.md`).

## Requirements

`kora_lib`, `kora_core`, `kora_inventory`.

## Installation

The normal install path is the [Kora installer](https://github.com/KoraFiveM/kora-installer) or the [txAdmin recipe](https://github.com/KoraFiveM/txAdminRecipe). Manually, ensure the dependencies above first, then `ensure kora_utils`.

## Configuration

Settings live in `config.lua` (`Config.idleCamera`, `Config.weaponWheel`, `Config.wantedLevel`, `Config.healthRegen`, `Config.crouch`, `Config.blacklist`, `Config.worldDepop`, `Config.seatbelt`, ...). Debug output is off by default.

## Licence

GPL-3.0, see [LICENSE](LICENSE).
