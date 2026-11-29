**English** · [Русский](README.ru.md)

# Dota 2 → Deadlock

[GameBanana](https://gamebanana.com/mods/729017) · [GitHub release](https://github.com/hqvdvn-cmd/dota2todeadlock/releases/tag/v28)

Replaces Deadlock item and ability icons with Dota 2 icons based on what each item does, and adds Dota 2 spell effects for several items.

Multi-stat items combine two or three icons, with gold and red tints for higher tiers. Active-item icons on the HUD scale to fill the whole circle. Stats, names, and prices stay stock Deadlock.

Effects included:

- **Counterspell** — Anti-Mage’s shell.
- **Refresher** — green Dota spiral.
- **Cold Front / Arctic Blast** — Shiva’s Guard wave (blue / red) and Frostbite crystals.
- **Barriers** — cyan, gold, and red Pavise shells (item and hero barriers).
- **Unstoppable / Metal Skin / Return Fire (WIP)** — first pass of Black King Bar, Ghost Scepter, and Blade Mail, still being tuned.

## Install

Use **1-Click Install** on [GameBanana](https://gamebanana.com/mods/729017), or grab **dota2-to-deadlock-v28-dmm.zip** from the [V28 release](https://github.com/hqvdvn-cmd/dota2todeadlock/releases/tag/v28), import it into your mod manager, and enable all 6 components. If updating from V27, disable or remove the old version first.

## Manual installation

1. Copy all 6 VPK files into `game/citadel/addons` (they’re in `packages/` in the repo ZIP, or at the root of the V28 release ZIP).
2. In `game/citadel/gameinfo.gi` → `FileSystem` → `SearchPaths`, put `Game citadel/addons` above `Game citadel` and keep the `Mod`/`Write` entries for `citadel` and `core`:

```text
Game  citadel/addons
Mod   citadel
Write citadel
Mod   core
Write core
```

To uninstall, remove only this pack’s 6 VPKs (check [SHA256SUMS.txt](SHA256SUMS.txt)).

### Optional Python installer

Checks your stock `scripts/abilities.vdata_c` hash before installing and backs up `gameinfo.gi` (Python 3.10+):

```powershell
python scripts/manage.py install --game-dir "D:/SteamLibrary/steamapps/common/Deadlock/game/citadel" --enable-addons --apply
python scripts/manage.py launch --game-dir "D:/SteamLibrary/steamapps/common/Deadlock/game/citadel" --apply
```

To uninstall, replace `install` with `uninstall` and omit `--enable-addons`.

## Screenshots

Shop icons (unchanged from V27):

![800 souls](assets/demo/v27/items-800.png)

![1600 souls](assets/demo/v27/items-1600.png)

![3200 souls](assets/demo/v27/items-3200.png)

![6400 souls](assets/demo/v27/items-6400.png)

[Full item table](docs/ITEMS.md) · [Older effect showcase (V19)](assets/demo/README.md)

Updated for the Nov 27 Deadlock patch (client6882, build 26986979). Future balance patches will likely need a rebuild of `pak09_dir.vpk`.

Original art and effects: Valve. [Credits and AI usage](CREDITS.md).
