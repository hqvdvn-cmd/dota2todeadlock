**English** · [Русский](README.ru.md)

# Dota 2 → Deadlock

[GameBanana](https://gamebanana.com/mods/729017) · [GitHub release](https://github.com/hqvdvn-cmd/dota2todeadlock/releases/tag/v28)

Replaces Deadlock item and ability icons with Dota 2 icons and adds Dota 2 spell effects for several active and passive items.

Icons are picked to match what the Deadlock item does. Multi-stat items combine two or three Dota icons, with gold and red tints for higher tiers. Active-item icons on the HUD scale to fill the full circle. Item names, prices, and stats stay stock Deadlock.

Effects in this pack:

- Counterspell: Anti-Mage’s shell.
- Refresher: the green Dota spiral.
- Cold Front and Arctic Blast: blue Shiva’s Guard wave on Cold Front; red wave and Frostbite crystals on Arctic Blast.
- Barriers: cyan, gold, and red Pavise shells (also applies to shared barriers from hero abilities).
- Unstoppable, Metal Skin, and Return Fire (first pass): Black King Bar golden swirl and overhead shield, Ghost Scepter green mist and glow, and Blade Mail dark aura and spikes. These three effects aren’t final yet and will be tuned further.

No hero skins or voice lines are in this pack.

## Download

Grab **dota2-to-deadlock-v28-dmm.zip** from the [V28 release](https://github.com/hqvdvn-cmd/dota2todeadlock/releases/tag/v28). Close Deadlock, disable any older copy of this mod, import the ZIP into your mod manager, and enable all six components. One-click install buttons are also on GameBanana.

## Manual installation

1. Close Deadlock and your mod manager. Back up `game/citadel/gameinfo.gi` and any older files from this mod.
2. In Steam, open Deadlock → Properties → Installed Files → Browse, then go to `game/citadel`.
3. Copy the six VPK files into `game/citadel/addons`. In the full repo ZIP they sit in `packages/`; in the V28 release ZIP they are at the archive root. Don’t overwrite files from other mods.
4. Open `gameinfo.gi`, find `FileSystem` → `SearchPaths`, and put `Game citadel/addons` above `Game citadel`. Keep your existing game and language lines, and check that these entries exist:

```text
Game  citadel/addons
Mod   citadel
Write citadel
Mod   core
Write core
```

When updating, remove the older VPKs from this mod before copying the new ones. To uninstall, delete only these six VPKs after checking [SHA256SUMS.txt](SHA256SUMS.txt), and leave the rest of `addons` alone.

### Optional Python installer

The GitHub repo ZIP includes a script that checks your stock `scripts/abilities.vdata_c` hash before touching anything and backs up `gameinfo.gi`. Needs Python 3.10+. Swap in your own game path:

```powershell
python scripts/manage.py install --game-dir "D:/SteamLibrary/steamapps/common/Deadlock/game/citadel" --enable-addons --apply
python scripts/manage.py launch --game-dir "D:/SteamLibrary/steamapps/common/Deadlock/game/citadel" --apply
```

To uninstall, run `uninstall` instead of `install` without `--enable-addons` from the same folder. Keep `.local/backups`.

## Screenshots

Shop icons from V27 (icon artwork didn’t change in V28):

![800 souls](assets/demo/v27/items-800.png)

![1600 souls](assets/demo/v27/items-1600.png)

![3200 souls](assets/demo/v27/items-3200.png)

![6400 souls](assets/demo/v27/items-6400.png)

Full icon mapping is in [docs/ITEMS.md](docs/ITEMS.md). Older effect clips and screenshots are in [assets/demo/README.md](assets/demo/README.md) (from V19).

V28 is rebuilt for the November 27 Deadlock patch (client6882, Steam build 26986979). Future Deadlock balance patches will likely need another rebuild of `pak09_dir.vpk`. If an icon or effect breaks, include the item name and a screenshot or clip.

Original artwork and effects: Valve. [Credits and AI usage](CREDITS.md).
