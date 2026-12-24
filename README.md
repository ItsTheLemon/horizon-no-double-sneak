# No Double Sneak for Horizon

Fixes the sneak animation playing twice on laggy servers (MC-159163).

This is an unofficial port of the Fabric mod **[No Double Sneak](https://modrinth.com/mod/no-double-sneak)** by **Blackilykat** to [Horizon](https://playhorizon.dev), the Rust rewrite of Minecraft: Java Edition. The idea, the design and the original code are theirs. They don't make, endorse or support this port, so please report problems with it [here](https://github.com/ItsTheLemon/horizon-no-double-sneak/issues) and not to them.

| The original mod | |
| --- | --- |
| Download (Fabric) | <https://modrinth.com/mod/no-double-sneak> |
| Source code | <https://github.com/Blackilykat/no_double_sneak> |

![Sneaking in third person](screenshots/sneak.jpg)

## What it does

- **One sneak, one animation.** With lag, the game shows your player going down, up and down again. This fixes it.
- **Nothing to set up.**

## How to use it

Put it in and play. You see the difference in third person.

## Screenshots

All taken in game with this port.

| ![And standing up again](screenshots/up.jpg) |
| --- |
| And standing up again |

## Install

You need **Horizon Nightly 2026-12-24 (`ee172b7`) for Minecraft 26.4.1**. The mod hooks into the game's own code, so each release works on the exact Horizon build it names.

1. Download `no_double_sneak-1.1.0.hmod` from the [latest release](https://github.com/ItsTheLemon/horizon-no-double-sneak/releases/latest).
2. Put it in the `horizon-native-mods` folder of your instance and turn it on in the Horizon launcher.
3. Start the game. The launcher builds the mod and asks you to allow native code. Native mods run with your user rights, so only allow ones you trust. All the source is here to read.

To build it from this folder: `horizon-launcher native-build path/to/horizon-no-double-sneak`

## Credits and licence

- **No Double Sneak** by Blackilykat, MIT. 
- Horizon port by [ItsTheLemon](https://github.com/ItsTheLemon), written with the help of AI (Claude).

This port is released under **MIT**, the original's licence: [LICENSE](LICENSE). The icon is cut from a screenshot of this port and isn't the original's logo.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
