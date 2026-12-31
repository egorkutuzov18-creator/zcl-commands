# ZCL-команды Zigbee-устройств (рабочие заметки)

Таблица ZCL-команд и привязки к движку автономного координатора
(проект Zigbee Climate Control / офисный координатор, прошивка 1.2.2).

## Состав

| Файл | Что внутри |
|---|---|
| `docs/03_Concept_And_Logic/ZCL_COMMANDS_RU.md` | ZCL-команды: лампы TS0502B, PDLC-плёнка, fixed switch relay, signal button relay, Aqara Z1 Pro, штора TS0601 (EF00), диммер TS110E; группы; логика движка |
| `docs/03_Concept_And_Logic/AQARA_Z1_PRO_RU.md` | разбор Aqara Z1 Pro (кластеры, атрибуты, кнопки, ползунок) |
| `docs/03_Concept_And_Logic/firmware_logic.md` | логика прошивки: очереди, желаемое/фактическое состояние, версии |
| `docs/03_Concept_And_Logic/firmware_ratings.json` | оценки версий прошивки |
| `docs/03_Concept_And_Logic/HANDOFF_FINAL_20261019.md` | итоговая передача по проекту |
| `docs/03_Concept_And_Logic/LOGIC_BEFORE_AND_TARGET_RU.md` | логика «было / стало» |
| `docs/ARCHIVE_README_RU.md` | описание исходного архива прошивок (без самих секретов) |

## Что исключено

Из исходного архива прошивок **не включён раздел с ключами Zigbee**
(`05_Keys_And_Bindings`: сетевые ключи, link keys, сырые `zb_storage` / `zb_fct` /
NVS). Документ `ZCL_COMMANDS_RU.md` содержит только кластеры, команды и
payload'ы — без ключей и адресов конкретной сети.

## Коротко по командам

- **Лампы TS0502B (ep 1):** `0x0006` On/Off (`0x01`/`0x00`), `0x0008` Level
  (`MoveToLevelWithOnOff` / `MoveToLevel`, level 0..254), `0x0300`
  `MoveToColorTemperature` (mireds 153..500).
- **PDLC-плёнка TS0001:** `0x0006` On/Off (`0x01` прозрачная / `0x00` матовая).
- **Fixed switch relay TS0001:** `0x0006`, атрибут `0x0000` — report/read.
- **Signal button relay TS0001:** `0x0006`, атрибут `0x0000` — report (короткое /
  двойное / длинное нажатие).
- **Aqara Z1 Pro (ep 1–4):** `0x0012` Multistate Input, атрибут `0x0055`
  (1 — single, 2 — double, 0 — hold), `0xFCC0`/`0x028C` (ползунок),
  `0x0231`–`0x0233` (метрики ползунка), реле `0x0006` ep 1–3,
  decouple `0xFCC0`/`0x0200`, click mode `0xFCC0`/`0x0125`.
- **Штора TS0601 (Tuya EF00, ep 1):** `0xEF00`, DP1: `0` OPEN, `1` STOP, `2` CLOSE.
- **Диммер TS110E:** `0x0006` / `0x0008` — только логирование.
- **Группы:** `0x1001` — все три лампы, `0x1002`/`0x1003`/`0x1004` — по одной.

Проект: Zigbee Climate Control (координатор ESP32-C6 + панель DWIN + Windows-пульт).
