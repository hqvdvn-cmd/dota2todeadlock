Patched for the November 27 Deadlock update (client6882, Steam build 26986979), with an active-slot HUD icon fix and a first pass of Black King Bar, Ghost Scepter, and Blade Mail effects.

- Rebuilt `pak09_dir.vpk` (`scripts/abilities.vdata_c`) on top of client6882 so the mod stops rolling back recent balance changes (such as Holliday's clip size staying at 10 instead of 8). Only the seven Shiva and Pavise particle bindings differ from stock.
- Added `pak11_dir.vpk` (6th component) with Dota 2 effects for Unstoppable (Black King Bar), Metal Skin (Ghost Scepter), and Return Fire (Blade Mail). These three are a first pass and will be tuned further later.
- Added `panorama/layout/hud_ability_icon_active.vxml_c` to `pak06_dir.vpk` (`stretch-to-cover-preserve-aspect`) so active-item icons fill the circular HUD slot. All 228 icon textures match V27.
- `pak07_dir.vpk` (Counterspell), `pak08_dir.vpk` (Refresher), and `pak10_dir.vpk` (Pavise barriers) are unchanged from V27.
- Updated `scripts/manage.py` for six packages (`pak06`–`pak11`) and the client6882 stock ability hash.

Close Deadlock and your mod manager, disable the old version, install **dota2-to-deadlock-v28-dmm.zip**, and enable all six components. Manual install steps are in `README.md` and `README.ru.md`.
