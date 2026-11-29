Updated for the Nov 27 Deadlock patch (client6882, build 26986979).

- Rebuilt `pak09_dir.vpk` (`scripts/abilities.vdata_c`) on stock client6882 data so recent balance changes stay intact (e.g. Holliday's clip size stays 8 instead of reverting to 10). Only the 7 Shiva and Pavise particle bindings differ from stock.
- Added `pak11_dir.vpk` (6th component) with a first pass of Black King Bar (Unstoppable), Ghost Scepter (Metal Skin), and Blade Mail (Return Fire). These are WIP and will be tuned later.
- Added `panorama/layout/hud_ability_icon_active.vxml_c` to `pak06_dir.vpk` so active-item HUD icons fill the circular slot. All 228 icon textures and `pak07`/`pak08`/`pak10` match V27.
- Updated `scripts/manage.py` for 6 packages (`pak06`–`pak11`) and the client6882 ability checksum.

Install via 1-Click on [GameBanana](https://gamebanana.com/mods/729017) or import **dota2-to-deadlock-v28-dmm.zip** into your mod manager (if updating from V27, remove the old version first).
