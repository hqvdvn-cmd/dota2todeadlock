[English](README.md) · **Русский**

# Dota 2 → Deadlock

[GameBanana](https://gamebanana.com/mods/729017) · [GitHub release](https://github.com/hqvdvn-cmd/dota2todeadlock/releases/tag/v28)

Заменяет иконки предметов и способностей в Deadlock на иконки из Dota 2 по смыслу эффекта и добавляет эффекты заклинаний Dota 2 для части предметов.

Если у предмета несколько бонусов, на иконке совмещены две или три картинки; старшие ступени выделены золотым или красным. Иконки активных предметов в HUD заполняют круглый слот целиком. Названия, цены и характеристики предметов остаются обычными.

Эффекты в паке:

- **Counterspell** — оболочка Антимага.
- **Refresher** — зелёная спираль из Dota 2.
- **Cold Front / Arctic Blast** — волна Shiva’s Guard (синяя / красная) и кристаллы Frostbite.
- **Барьеры** — голубые, золотые и красные оболочки Pavise (для предметов и способностей героев).
- **Unstoppable / Metal Skin / Return Fire (WIP)** — первая версия эффектов Black King Bar, Ghost Scepter и Blade Mail, ещё будут дорабатываться.

## Установка

Через **1-Click Install** на [GameBanana](https://gamebanana.com/mods/729017), либо импортируй **dota2-to-deadlock-v28-dmm.zip** из [релиза V28](https://github.com/hqvdvn-cmd/dota2todeadlock/releases/tag/v28) в менеджер модов и включи все 6 компонентов. При обновлении с V27 сначала отключи или удали старую версию.

## Установка вручную

1. Скопируй все 6 VPK в `game/citadel/addons` (в ZIP репозитория они в `packages/`, в архиве релиза V28 — сразу в корне).
2. В `game/citadel/gameinfo.gi` → `FileSystem` → `SearchPaths` поставь `Game citadel/addons` выше `Game citadel` и сохрани строки `Mod`/`Write` для `citadel` и `core`:

```text
Game  citadel/addons
Mod   citadel
Write citadel
Mod   core
Write core
```

Для удаления убери только эти 6 VPK, сверив их по [SHA256SUMS.txt](SHA256SUMS.txt).

### Необязательный Python-установщик

Проверяет хэш родного `scripts/abilities.vdata_c` перед установкой и делает бэкап `gameinfo.gi` (нужен Python 3.10+):

```powershell
python scripts/manage.py install --game-dir "D:/SteamLibrary/steamapps/common/Deadlock/game/citadel" --enable-addons --apply
python scripts/manage.py launch --game-dir "D:/SteamLibrary/steamapps/common/Deadlock/game/citadel" --apply
```

Для удаления замени `install` на `uninstall` и убери `--enable-addons`.

## Скриншоты

Иконки магазина (без изменений с V27):

![800 souls](assets/demo/v27/items-800.png)

![1600 souls](assets/demo/v27/items-1600.png)

![3200 souls](assets/demo/v27/items-3200.png)

![6400 souls](assets/demo/v27/items-6400.png)

[Таблица предметов](docs/ITEMS.md) · [Старое видео с эффектами (V19)](assets/demo/README.md)

Обновлено под патч Deadlock от 27 ноября (client6882, build 26986979). После следующих балансных патчей `pak09_dir.vpk` нужно будет пересобрать.

Оригинальные ассеты и эффекты — Valve. [Авторы и использование ИИ](CREDITS.md).
