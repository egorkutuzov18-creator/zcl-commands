# Логика прошивок: что под капотом

Источник: git-диффы `autonomous_office_coordinator/src/main.cpp` между коммитами
(125a3ac → b142629). Оценки — субъективные, из `firmware_ratings.json`.

## Таблица

| Версия | Оценка | Семейство | Логика нажатия | Состояние | Отправка | Ключевое отличие |
|---|---:|---|---|---|---|---|
| 1.1.1-fast-aqara | 3 | A. Legacy unicast | report → action queue (settle 30 мс) → optimistic toggle → command queue → ZCL | `powerOn` инвертируется; яркость сохраняется, иначе 70% | acked unicast MoveToLevelWithOnOff | базовый путь; задержка settle |
| 1.1.2-aqara-groupcast | 3 | A. Groupcast | то же → `AqaraLevel` → one-member groupcast | то же | groupcast 0x1002–0x1004, два раза; fallback acked unicast | обход unicast retry; отключена decouple-конфигурация |
| 1.1.3-quiet-reports | 4 | A. Groupcast | **идентично 1.1.2** | то же | то же | только подавление логов; управления не меняет |
| 1.1.4-pc-command-path | 3.5 | B. PC path | report → action queue (settle 10 мс) → command queue → acked `Level` | optimistic toggle; всегда 100% | acked unicast | убран groupcast; 100% вместо сохранённой яркости |
| 1.2.0-pc-zcl | 3.5 | B. PC ZCL | то же → `AqaraLevel` → acked unicast | optimistic toggle; 100% | acked unicast | не переписывает группы/репорты при старте; unacked helper добавлен, но не используется |
| 1.2.1-pc-direct | 5 | C. Direct enqueue | report → сразу enqueue (без action queue и settle) → FIFO → acked `Level` | optimistic toggle; 100% | acked unicast | убран промежуточный action queue |
| 1.2.2-latest-state | 6 | C. Latest-state | report → enqueue с generation → FIFO → устаревшие generation пропускаются → acked `AqaraLevel` | optimistic toggle + generation на лампу; побеждает последнее нажатие | acked unicast | latest-state wins; лучший баланс |
| 1.2.3-callback-send | 5.5 | D. Direct send | report → flip desired → `sendAqaraLevelNow` сразу из callback | optimistic toggle; без generation | acked unicast из callback; одна попытка | убран queue handoff; TX внутри callback |
| 1.2.5-startup-sync | 3 | D. Direct send + sync | то же + мгновенный retry, затем queue fallback; чтение OnOff при старте | optimistic toggle + начальное чтение состояния | acked unicast | startup probe через 2 с, до 3 попыток |
| 1.2.6-one-inflight | 4 | D. One in-flight | report → flip + pending; отправка только если нет in-flight; tx_status снимает флаг; timeout 800 мс | optimistic toggle + in-flight TSN | acked unicast, одна команда на лампу | сериализация команд; счётчик врёт на быстрых нажатиях |
| 1.3.0-pc-bridge | — | E. PC bridge | report → только телеметрия на ПК; команды шлёт PC | состояние на ПК | команды PC через USB CLI | не самостоятельная; пропущена |
| 1.4.0-esp-scheduler | 3 | F. Scheduler | report → flip + pending; automation task отправляет одну acked-команду | optimistic toggle + in-flight; **ошибка индексов** | acked unicast; retry каждые 300 мс | планировщик разгружает callback, но индексы 0..2 vs DeviceId 1..3 |
| 1.4.1-scheduler-index-fix | 3 | F. Scheduler | то же, индексация по DeviceId | optimistic toggle + in-flight | acked unicast; retry | только исправление индексов |

## Пары, которые действительно почти одинаковы

- **1.1.2 / 1.1.3** — управление идентично; 1.1.3 убирает только логи.
- **1.1.4 / 1.2.0** — оба acked unicast через action queue с settle 10 мс; 1.2.0 меняет kind и стартовую настройку.
- **1.2.1 / 1.2.2** — обе direct enqueue; 1.2.2 добавляет latest-state/generation.
- **1.2.3 / 1.2.5** — обе direct send из callback; 1.2.5 добавляет retry и startup probe.
- **1.2.5 / 1.2.6** — 1.2.6 добавляет one-in-flight.
- **1.4.0 / 1.4.1** — одна и та же логика; 1.4.1 исправляет только индексы.

Итого не 8 независимых логик, а **6 семейств**:
A (1.1.1–1.1.3), B (1.1.4–1.2.0), C (1.2.1–1.2.2),
D (1.2.3–1.2.6), E (1.3.0), F (1.4.0–1.4.1).

## Какая логика выигрывает

Победитель — **1.2.2-latest-state** (6/10). Его комбинация:

1. Нет action queue и settle-задержки: нажатие сразу превращается в команду.
2. Latest-state wins: на каждую лампу есть generation; если пришло новое нажатие,
   старая команда из очереди пропускается. Быстрая серия не выполняет весь
   устаревший ряд команд, а сходится к последнему желаемому состоянию.
3. Acked unicast ZCL, без groupcast и без дублей.
4. Простой optimistic-счётчик без startup probe и без in-flight-сериализации.

Почему не 1.2.3/1.2.5/1.2.6/1.4.x:
- 1.2.3 отправляет прямо из callback — меньше handoff, но TX конкурирует с
  обработкой входящего отчёта; нет latest-state.
- 1.2.5 добавляет startup probe/retry — появляется двойной клик после прошивки.
- 1.2.6 сериализует команды и держит pending — на быстрых нажатиях счётчик
  расходится с реальностью.
- 1.4.x разгружает callback через планировщик, но сохраняет one-in-flight;
  1.4.0 к тому же индексирует массивы не по DeviceId.

## Почему сбоит именно первый прожектор

Во всех версиях состояние лампы хранится как optimistic-счётчик `powerOn`,
который инвертируется по нажатию. Если команда потерялась, пришла с задержкой
или лампа не приняла ZCL, счётчик уходит вперёд реального состояния. Первый
прожектор — вероятно, самый слабый/дальний маршрут, поэтому потеря происходит
чаще. Версии 1.2.5 (startup read) и 1.2.6 (in-flight) пытаются это лечить, но
добавляют свои edge cases. Latest-state (1.2.2) уменьшает окно рассинхрона, но
не читает фактическое состояние лампы.

## Практический вывод

- Для скорости и предсказуемости оставить **1.2.2**.
- Если нужна устойчивость первого прожектора — добавить в 1.2.2 чтение OnOff
  после серии нажатий или периодическую сверку состояния, не заменяя
  latest-state на in-flight.
