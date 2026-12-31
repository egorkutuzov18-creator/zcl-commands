# ZCL-команды и привязка к движку (1.2.2 full controller)

Источник: `autonomous_office_coordinator` (worktree `codex/heating-fast-122-stage1`),
база `4f5d859` (1.2.2-latest-state). Профиль HA, unicast 16-bit, coordinator
endpoint `HEATING_THERMOSTAT_ENDPOINT` (9), если не указано иное.

## Лампы TS0502B (Light1 / Light2 / Track), endpoint 1

| Действие | Cluster | Команда | Payload |
|---|---|---|---|
| Включить | `0x0006` On/Off | `0x01` | — |
| Выключить | `0x0006` On/Off | `0x00` | — |
| Яркость + ON | `0x0008` Level | MoveToLevelWithOnOff | level `0..254`, transition `0` |
| Яркость без ON | `0x0008` Level | MoveToLevel | level `0..254`, transition `1` |
| Цветовая температура | `0x0300` Color | MoveToColorTemperature | mireds `153..500`, transition |

## PDLC film TS0001, endpoint 1

| Действие | Cluster | Команда | Payload |
|---|---|---|---|
| Прозрачная | `0x0006` On/Off | `0x01` | — |
| Матовая | `0x0006` On/Off | `0x00` | — |

## Fixed switch relay TS0001, endpoint 1 (вход)

| Событие | Cluster | Атрибут | Направление |
|---|---|---|---|
| Положение переключателя | `0x0006` On/Off | `0x0000` | report/read |

Движок: `handleFixedSwitchRelayReport()` + резервный read раз в 500 мс.
При изменении отправляется film On/Off.

## Signal button relay TS0001, endpoint 1 (вход)

| Событие | Cluster | Атрибут | Направление |
|---|---|---|---|
| Нажатие/отпускание | `0x0006` On/Off | `0x0000` | report |

Движок: press/release → short/double/long.

## Aqara Z1 Pro, endpoint 1–4

| Событие | Cluster | Атрибут | Значение |
|---|---|---|---|
| Кнопки 1–4 | `0x0012` Multistate Input | `0x0055` | `1` single, `2` double, `0` hold |
| Ползунок | `0xFCC0` | `0x028C` | action `1/4/5` |
| Длина/скорость/смещение | `0xFCC0` | `0x0231/0x0232/0x0233` | slider metrics |
| Реле Aqara 1–3 | `0x0006` On/Off | — | Off на ep 1–3 |
| Decouple | `0xFCC0` | `0x0200` | `0` decoupled, `1` relay |
| Click mode multi | `0xFCC0` | `0x0125` | multi-click |

Движок: `handleAqaraInput()`, `enqueueToggleOptimistically()`,
`officeCommandTask()`; latest-state generation/stale-drop.

## Curtain TS0601 (Tuya EF00), endpoint 1

| Действие | Cluster | DP | Значение |
|---|---|---|---|
| OPEN | `0xEF00` | DP1 | `0` |
| STOP | `0xEF00` | DP1 | `1` |
| CLOSE | `0xEF00` | DP1 | `2` |

## Input dimmer TS110E, endpoint 1

| Событие | Cluster | Атрибут |
|---|---|---|
| On/Off | `0x0006` | `0x0000` |
| CurrentLevel | `0x0008` | `0x0000` |

Пока только логирование (`handleInputDimmerReport`), действие не назначено.

## Логика движка

| Вход | Выход |
|---|---|
| Aqara button 1 | Light1 toggle, desired + generation |
| Aqara button 2 | Light2 toggle, desired + generation |
| Aqara button 3 | Track toggle, desired + generation |
| Aqara button 4 | все ON на 100% / все OFF, абсолютно |
| Aqara slider | последняя яркость после остановки |
| Aqara slider click | CT warm/cold, generation/stale-drop |
| Signal short | Track ON |
| Signal double | Light2 ON |
| Signal long | Light1 ON |
| Fixed switch | film On/Off |
| Dimmer | log only |

## Группы

- `0x1001` — все три лампы (all-lights).
- `0x1002` Light1, `0x1003` Light2, `0x1004` Track (one-member, fallback).
- Groupcast идёт по network key, без APS link key.

## Сборка

- `release` — полный контроллер, физические выходы включены.
- app-only: `0x10000`; NVS/zb_storage/zb_fct не стираются.
