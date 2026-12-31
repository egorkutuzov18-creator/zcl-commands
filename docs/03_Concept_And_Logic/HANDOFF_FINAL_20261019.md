# HANDOFF FINAL — 2026-10-19

## Что это за проект

Финальный автономный контроллер на ESP32-C6: полный контроллер отопления
(8 зон, thermostat endpoint 9) + световая логика 1.2.2-latest-state.
Одна сборка `release`, без `safe/live`.

## Где код

Worktree Codex:
`C:\Users\X\.codex\worktrees\final-controller-fast-path\Zigbee panel and cardinator`
- branch: `codex/heating-fast-122-stage1`
- HEAD: `4f5d859` (1.2.2-latest-state)
- изменения не закоммичены; working tree содержит все правки.
- короткий путь для сборки: `W:` (subst на worktree).

Основной repo:
`C:\Users\X\Documents\ChatGPT\Zigbee panel and cardinator`
- branch `feature/esp-sdk-scheduler`, 1.5.0 — экспериментальная ветка,
  не является финалом.

## Оборудование

- COM4 — оригинальный ESP32-C6 QFN40, 16 MB,
  MAC `AC:EB:E6:FF:FE:DA:A5:78`.
- COM13 — Nano ESP32-C6FH8, 8 MB, MAC `...:2C:11:88`;
  использовался как клон, сейчас не координатор.
- CC2652P dongle — эксперимент брошен, не использовать.
- Прошито на COM4: `release`, `1.2.2-latest-state`,
  `physical_outputs=true`, `joined=true`, PAN `25007`, channel `26`.

## Сборка/прошивка

```powershell
pio run -d W:\autonomous_office_coordinator -e release
```

- app-only: `0x10000`;
- NVS, `zb_storage`, `zb_fct` не стираются;
- `platformio.ini` содержит только `[env:release]`;
- CMake всегда определяет `HEATING_ENABLE_PHYSICAL_RELAYS=1`;
- `light_lab_only` удалён из status/hello.

## Что реализовано в 1.2.2

- Aqara 1–3: desired state + generation + stale-drop, без settle;
- debounce 300 мс для duplicate single-отчётов кнопок 1–3;
- button 4: мгновенно all-ON на 100% / all-OFF;
- slider: последняя яркость после остановки;
- slider click: CT через generation/stale-drop;
- signal: short → Track ON, double → Light2 ON, long → Light1 ON;
- fixed switch: reporting + резервный read раз в 500 мс → film On/Off;
- dimmer TS110E: только лог;
- `findByNwk` не требует `available`;
- leave не затирает последний NWK;
- signal NWK восстановлен как `0x727D`;
- ЗCL-таблица: `docs\ZCL_COMMANDS_RU.md`.

## Фактическое состояние сети/устройств

- Light1: unicast работает, `tx_status=0`.
- Light2: unicast `tx_status=-1`; address map даёт NWK `10128`, старый
  сохранённый `0x551D`; link keys потеряны.
- Track: unicast `tx_status=-1`; address map `10800`, старый `0xC2FB`;
  link keys потеряны.
- Groupcast `grp on` (0x1001) отправлялся; физический результат
  пользователем не подтверждён.
- Film `0x9627`: доступен, команда `film off` подтверждена `tx_status=0`.
- Fixed switch `0x11B2`: reads приходят (`on_off=false`), но bind status 133;
  если физическое положение не меняет OnOff, координатор его не видит.
- Aqara: `nwk=0xFFFF` до первого отчёта; путь 1.2.2 не менялся.
- Signal relay: `0x727D`, `available=yes` после восстановления NWK.
- Aqara/InputDimmer: `nwk=0xFFFF`.

## Бэкапы

- `C:\Users\X\zigbee_pc\backups\com4_full_20261019.bin` — полный flash
  оригинала до вмешательства (16 MB).
- `com4_nvs_20261019.bin`, `com4_zb_storage_20261019.bin`,
  `com4_zb_fct_20261019.bin`.
- `nano_zb_storage_20261019.bin` — рабочие ключи Nano (C3EB...).
- `backups\office_coordinator_release_20261019` — release app.
- Много промежуточных точек в `backups\office_coordinator_*`.

## Что осталось

1. Light2/Track: нужна перепара только этих двух ламп, либо рабочий
   groupcast-обход. Кодом потерянные link keys не восстановить.
2. Film/fixed switch: если fixed switch не меняет OnOff при физическом
   переключении, координатор не может это увидеть. Нужен лог одного
   переключения или управление с DWIN/другой DP.
3. Ручное управление реле отопления включено в `release`
   (`physical_outputs=true`), физическая проверка не выполнена.
4. Код не закоммичен; при продолжении сначала проверить diff и сделать
   точку отката.

## Ограничения

- Не писать полный flash/zb_storage без явной команды.
- Не открывать join/перепару без разрешения.
- Не объявлять успех без физического подтверждения.
