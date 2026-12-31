# Aqara Z1 Pro (ZNQBKG45LM) — Windows-драйвер

## Fingerprint

| Поле | Значение |
|---|---|
| Model identifier | `lumi.switch.acn059` |
| Manufacturer code | `0x115F` |
| Известные endpoints | `1, 2, 3, 4, 21` |
| Известные clusters | `0x0006`, `0x0012`, `0x000C`, `0x0702`, `0x0B04`, `0xFCC0` |

Драйвер активируется только при совпадении model identifier и manufacturer code. Имя производителя не используется как обязательный признак: разные версии устройства могут сообщать его по-разному. До получения `0x115F` Windows показывает профиль каталога, но не разрешает manufacturer-specific записи.

## Capability mapping

| Capability | Endpoint / cluster / attribute | Направление | Состояние поддержки |
|---|---|---|---|
| `relay.1..3` | EP1..3 / `0x0006` / `0x0000` | read, write, report | ON/OFF/TOGGLE; после команды обязателен readback/report |
| `button.1..4` | EP1..4 / `0x0012` / `0x0055` | event | reference mapping: 1 single, 2 double, 0 hold; требуется HIL-проверка всех жестов |
| `operation_mode.1..3` | EP1..3 / `0xFCC0` / `0x0200`, mfg `0x115F` | read, write | `1=control_relay`, `0=decoupled` |
| `relay_lock.1..3` | EP1..3 / `0xFCC0` / `0x0285`, mfg `0x115F` | read, write | boolean |
| `slider.action` | EP1 / `0xFCC0` / `0x028B` | event | reference mapping сохранён отдельно от raw; требуется HIL |
| `slider.duration/speed/displacement/time_delta` | EP1 / `0xFCC0` / `0x0231/0232/0233/0301` | read/report | числовые значения; единицы некоторых полей требуют HIL |
| `power_on_behavior` | EP1 / `0xFCC0` / `0x0517` | read/report | отображается RAW; значения enum не считаются подтверждёнными |
| `voltage/current/power` | `0x0B04` / `0x0505/0508/050B` | read/report | применяется соответствующая пара multiplier/divisor `0x0600..0x0605` |
| `energy` | `0x0702` / `0x0000` | read/report | поддерживается 48-bit unsigned; применяется `0x0301/0x0302` |
| `device_temperature` | `0xFCC0` / `0x00F7`, TLV tag 3 | report | температура самого устройства, не комнаты |

## Runtime и подтверждение команд

UI не меняет confirmed state по нажатию кнопки. Он показывает requested/pending, получает `ACK accepted`, отправляет readback и только затем принимает `ATTRIBUTE_READ_RESPONSE` либо `ATTRIBUTE_REPORT` как подтверждение. Ошибка команды снимает pending и остаётся видимой пользователю.

Runtime-значения, NWK, RSSI/LQI, lastSeen и pending state не сохраняются в `.zccproject`. В проект попадают fingerprint, выбранное имя/помещение и определения capabilities.

## FCC0 и TLV

Все входящие `0xFCC0` кадры остаются в Zigbee Console независимо от результата декодирования. TLV-декодер проверяет границы каждого элемента, поддерживает фиксированные ZCL integer/float типы и безопасно прекращает разбор при неизвестном или обрезанном типе. Неизвестный attribute или tag не является ошибкой устройства и не получает предполагаемую семантику.

Подтверждённые достоверным upstream mapping атрибуты: `0x0200` (`uint8`: control relay / decoupled), `0x0285` (boolean relay lock) и packed heartbeat `0x00F7`, где TLV tag 3 содержит device temperature. Slider mapping из таблицы выше реализован как reference mapping и остаётся помеченным для HIL. Для `0x0517` сохраняется только raw numeric value: соответствие `off/on/previous` для этого firmware не закреплено.

## Firmware differences и неизвестные поля

- manufacturerName может отличаться или отсутствовать, поэтому write-драйвер требует immutable manufacturer code `0x115F`;
- поведение `operation_mode` на EP2/EP3 может различаться между версиями, поэтому любой write всегда проверяется readback;
- единицы `slide_time`, `slide_speed`, `relative_displacement` и `slide_time_delta` до HIL не объявляются физическими единицами;
- значение Metering считается общим итогом устройства, пока реальные кадры не докажут поканальную модель;
- неизвестные FCC0 attributes/TLV tags сохраняются в raw console и не создают capability автоматически.

## Проверка

Автоматические reference-тесты покрывают fingerprint, relay report и подавление дубля, команды с readback, decoupled, relay lock, button/slider reference events, неизвестный FCC0/datatype, Electrical Measurement scaling, 48-bit Metering и повреждённый TLV. Файлы в `tests/data/aqara_z1_pro` являются синтетическими/reference traces и не обозначаются как захват с реального устройства.

Аппаратная проверка обязательна перед признанием полной совместимости: pairing/rejoin, все клавиши и slider-жесты, три реле под нагрузкой, decoupled/lock, единицы измерений, power-on behavior и сохранение настроек после отключения питания.

**HIL status: NOT RUN** — в текущем цикле доступный COM-порт с координатором и Aqara Z1 Pro не подтверждён. Автоматические тесты являются driver/reference tests, не аппаратным PASS.
