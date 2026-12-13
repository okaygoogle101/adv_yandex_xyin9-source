## kazual-1.0.0 — 13.12.2026

Исходники облегчённой версии карты: `yandex_xyin9_v-kazual`, плагин **3.46.3**. Дерево `source/` обновлено; исходники v1.0.1 остаются доступными в теге v1.0.1.

### Что в архиве

- `source/yx_k_xyin9.sma`, `source/adventure/`, `source/gallery/` — исходники плагина 3.46.3.
- `source/maps/yandex_xyin9_v-kazual.map` — исходник карты (Valve 220).
- `source/maps/yx_k_xyin9.wad` — WAD с перекрашенной `NV_C02`.

### Сборка

```text
amxxpc.exe source/yx_k_xyin9.sma -i<include_AMXX> -isource -oyx_k_xyin9.amxx -d2
```

Карта: J.A.C.K. + ZHLT/VHLT, `hlcsg -wadautodetect` → `hlbsp` → `hlvis -full` → `hlrad -extra`. Подробности — в [README.md](README.md) и [BUILD_RU.md](BUILD_RU.md).

### Важно

В этом WAD палитра текстуры лежит по схеме «счётчик uint16 = 256, затем 768 байт». Перекрашивать только 768 байт по адресу `pal+2`, не трогая счётчик, иначе RAD падает.

Готовая карта: https://github.com/okaygoogle101/adv_yandex_xyin9/releases/tag/kazual-1.0.0

Автор: okay_google. Соавторы: Codex, Claude.
