# yandex_xyin9_v-kazual — исходники
**Автор: okay_google. Соавторы: Codex (ИИ-помощник OpenAI), Claude.**

Версия комплекта: **kazual-1.0.0**. Внутренняя версия плагина: **3.46.3**. Карта: `yandex_xyin9_v-kazual`.

Предыдущая версия исходников — [v1.0.1](https://github.com/okaygoogle101/adv_yandex_xyin9-source/releases/tag/v1.0.1) (`adv_yandex_xyin9`, плагин 3.45.2); она остаётся доступной в своём теге и не изменялась.

## Состав

```
source/
  yx_k_xyin9.sma                   главный исходник плагина
  adventure/                       подключаемые части
  gallery/                         шрифт галереи
  maps/yandex_xyin9_v-kazual.map   исходник карты (Valve 220)
  maps/yx_k_xyin9.wad              WAD с перекрашенной NV_C02
```

## Отличия от v1.0.1

- `settings.inc`: `LASER_DAMAGE` 100 → 35.
- `room3/games/spinner.inc`: максимальная скорость 216 → 144 °/с.
- `room3/games/islands.inc`: допуск приземления 16 → 8 юнитов.
- `room3/games/safe_color.inc`: экран затемнён до освещённости пола (`COLOR_SCREEN_TINT`).
- `room3/controller.inc`: запрет спрея на `boss_entry_gate` через `client_cmdStart`; лог «15 percent».
- `room10/golf.inc`: `R10_SAND_RESET_SECONDS = 1.0` (было 3.0).
- `maps/yandex_xyin9_v-kazual.map`: три блока 3-го этапа гольфа укорочены на 15 и раздвинуты на 15; ключ `wad` указывает на `yx_k_xyin9.wad`.
- WAD: палитра `NV_C02` перекрашена в бургунди #800020.
- Плагин использует модуль `engine` (запрет спрея).

## Сборка

Плагин — AMX Mod X 1.9, зависимости `amxmodx`, `engine`, `fakemeta`, `hamsandwich`. Каталог `source` должен оставаться рядом с `.sma`.

```text
amxxpc.exe source/yx_k_xyin9.sma -i<путь_к_include_AMXX> -isource -oyx_k_xyin9.amxx -d2
```

Собранный плагин кладётся в `cstrike/addons/amxmodx/plugins/yx_k_xyin9.amxx`.
Строка в `plugins.ini`: `yx_k_xyin9.amxx` — одна, вместо `yx_xyin9.amxx`.

Карта: J.A.C.K. + ZHLT/VHLT, `hlcsg -wadautodetect` → `hlbsp` → `hlvis -full` → `hlrad -extra`. Подробности — в [BUILD_RU.md](BUILD_RU.md).

Проверено: код и данные плагина совпадают с релизной сборкой (те же Code/Data/Stack). Байтовый размер может отличаться на единицы байт из-за путей в отладочной информации `-d2`.

## Важно про палитру WAD

В текстурах этого WAD палитра хранится так:

```text
[заголовок miptex 40][mip-данные][uint16 счётчик = 256][палитра 768][padding 0–2]
```

Палитра начинается на **+2 байта** от конца mip-данных. RAD (ZHLT и VHLT) проверяет счётчик и падает с `palette size is not 256` или `no enough data`, если записать палитру не по тому смещению. При перекраске менять только 768 байт по адресу `pal+2`, счётчик не трогать.

## Ссылки

- Готовая карта: [kazual-1.0.0](https://github.com/okaygoogle101/adv_yandex_xyin9/releases/tag/kazual-1.0.0).
- [Разбор кода плагина](PLUGIN_CODE_RU.md) · [Сборка](BUILD_RU.md) · [История](CHANGELOG.md) · [Выпуск версий через PR](RELEASING.md).

Модели, спрайты, звуки, небо и отдельные фотографии в исходники не входят. Ресурсы для запуска и просмотра карты берите из готового комплекта этой версии. WAD оставлен для редактирования и компиляции MAP.
