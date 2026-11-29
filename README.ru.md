[English](README.md) · **Русский**

# Dota 2 → Deadlock

[GameBanana](https://gamebanana.com/mods/729017) · [GitHub release](https://github.com/hqvdvn-cmd/dota2todeadlock/releases/tag/v28)

Заменяет иконки предметов и способностей в Deadlock на иконки из Dota 2 и добавляет эффекты заклинаний Dota 2 для части активных и пассивных предметов.

Иконки подобраны по действию предмета. Если у предмета несколько бонусов, на иконке совмещены две или три картинки; старшие ступени выделены золотым или красным. Иконки активных предметов в HUD растягиваются на весь круглый слот без пустых краёв. Названия, цены и характеристики предметов остаются обычными.

Эффекты в паке:

- Counterspell — оболочка Антимага.
- Refresher — зелёная спираль из Dota 2.
- Cold Front и Arctic Blast — синяя волна Shiva’s Guard на Cold Front; красная волна и кристаллы Frostbite на Arctic Blast.
- Барьеры — голубые, золотые и красные оболочки Pavise (работает и на общих барьерах от способностей героев).
- Unstoppable, Metal Skin и Return Fire (первая версия) — золотой вихрь и щит Black King Bar над головой, зелёная дымка и свечение Ghost Scepter, тёмная аура и шипы Blade Mail. Эти три эффекта ещё будут дорабатываться.

Скины героев и озвучка сюда не входят.

## Скачать

Скачай **dota2-to-deadlock-v28-dmm.zip** из [релиза V28](https://github.com/hqvdvn-cmd/dota2todeadlock/releases/tag/v28). Закрой Deadlock, отключи старую версию мода, импортируй ZIP в менеджер модов и включи все шесть компонентов. На GameBanana также есть кнопки установки в один клик.

## Установка вручную

1. Закрой Deadlock и менеджер модов. Сохрани копию `game/citadel/gameinfo.gi` и старых файлов мода.
2. В Steam открой Deadlock → Свойства → Установленные файлы → Обзор, затем перейди в `game/citadel`.
3. Скопируй шесть VPK в `game/citadel/addons`. В ZIP репозитория они лежат в `packages/`, в архиве релиза V28 — сразу в корне. Чужие моды не перезаписывай.
4. В `gameinfo.gi` найди `FileSystem` → `SearchPaths` и поставь `Game citadel/addons` выше `Game citadel`. Оставь родные игровые и языковые пути и проверь, что есть строки:

```text
Game  citadel/addons
Mod   citadel
Write citadel
Mod   core
Write core
```

Перед обновлением удали файлы прошлой версии этого пака. Чтобы удалить мод полностью, сверь шесть его VPK по [SHA256SUMS.txt](SHA256SUMS.txt) и убери только их, оставив остальные файлы в `addons`.

### Необязательный Python-установщик

В ZIP репозитория лежит скрипт, который проверяет хэш родного `scripts/abilities.vdata_c` и делает бэкап `gameinfo.gi` перед правкой. Нужен Python 3.10+. Подставь свой путь к игре:

```powershell
python scripts/manage.py install --game-dir "D:/SteamLibrary/steamapps/common/Deadlock/game/citadel" --enable-addons --apply
python scripts/manage.py launch --game-dir "D:/SteamLibrary/steamapps/common/Deadlock/game/citadel" --apply
```

Для удаления замени `install` на `uninstall` и убери `--enable-addons` из той же папки. Папку `.local/backups` не удаляй.

## Скриншоты

Иконки магазина из V27 (сами картинки в V28 не менялись):

![800 souls](assets/demo/v27/items-800.png)

![1600 souls](assets/demo/v27/items-1600.png)

![3200 souls](assets/demo/v27/items-3200.png)

![6400 souls](assets/demo/v27/items-6400.png)

Полный список замен — в [docs/ITEMS.md](docs/ITEMS.md). Старые скриншоты эффектов и видео (V19) — в [assets/demo/README.md](assets/demo/README.md).

V28 пересобран под патч Deadlock от 27 ноября (client6882, Steam build 26986979). После следующих балансных патчей `pak09_dir.vpk`, скорее всего, снова нужно будет пересобрать. Если что-то сломалось, напиши название предмета и приложи скриншот или клип.

Оригинальные изображения и эффекты — Valve. [Авторы и использование ИИ](CREDITS.md).
