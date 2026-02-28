# PRD и План разработки мода «Dominion»

**Цель:** дать Claude Code полное понимание продукта и чёткий roadmap для реализации MVP мода Dominion — захвата и базового управления существующими поселениями в Battle Brothers: Legends.

---

## 1. PRD — Product Requirements Document

### 1.1. Видение и цели мода

**Core Fantasy:**
Игрок перестаёт быть обычным наёмником и становится главой **дворянского дома**. Он захватывает существующие поселения (деревни, города, крепости), превращает их в свои владения и управляет ими в экономическом и политическом плане.
Это не просто «ещё одна база», как в Stronghold, а **интеграция в мир Legends** с захватом реальных поселений карты.

**Главные цели MVP:**
1. Добавить **захват существующих поселений** (не строительство с нуля как в моде Stronghold).
2. Переиспользовать **систему управления из Stronghold** (здания, хранение, торговля) после захвата.
3. Сохранить 100 % совместимость с Legends + MSU + Modern Hooks + Stronghold.
4. Создать базу для будущих фич (политика, династия, война домов) — вне MVP.

**Целевая аудитория:**
Ветераны Legends, которые прошли игру 5+ раз и хотят глубокой late-game экономики.

---

### 1.2. Ожидаемая функциональность (MVP)

**Фаза 1 — Захват поселения**
- Игрок входит в **любое нейтральное/вражеское поселение** и видит новую кнопку «Lay Siege» в диалоге города.
- Перед боем — предупреждение: штраф к репутации, ухудшение отношений с фракцией-хозяином.
- Силы защитников: для MVP — фиксированный слабый гарнизон (5 militia). Позже — скейл по богатству/размеру.
- После победы поселение переходит под контроль игрока.

**Фаза 2 — Управление поселением (через Stronghold)**
- После захвата поселение заменяется на `stronghold_player_base` в той же локации.
  - Строительство/улучшение зданий (Stronghold)
  - Хранение предметов и братьев (Stronghold retrieval system)
  - Улучшенная торговля
  - Гарнизон и оборона (Stronghold mechanics)
- Поселение помечается флагами `IsPlayerBase = true`, `IsMainBase = true`.
- Работает с Stronghold player faction (`Const.FactionType.Player`).

**Out of Scope для MVP:**
- Роль дворянского дома (классы, цепочки квестов, политические отношения)
- Полноценная политическая система (войны, браки, интриги)
- Династия и наследование
- Origin/background «Noble House Lord»
- Квесты: сбор налогов, защита владений, дипломатия
- Еженедельный доход от поселений
- UI для управления несколькими поселениями

---

### 1.3. Технические требования и зависимости

| Зависимость | Версия | Обязательна |
|---|---|---|
| Legends | 19.1.47+ | Да |
| MSU | 1.7.2+ (≥2.0) | Да |
| Modern Hooks | latest (≥1.5) | Да |
| Stronghold | 2.17.0+ | **Да — жёсткая зависимость** |

- Все изменения — **только через хуки** (никакого перезаписывания файлов)
- Совместимость сохранений через MSU Serialization (flag-based)
- Менеджер модов: BB Launcher (`C:\Users\Aleksander\Downloads\BBLoncher.exe`) + in-game MSU Settings
- Видимость в BB Launcher: через `modinfo.json` в корне zip
- Queue Bucket в preload: **без аргумента** (Normal по умолчанию) — `::MSU.QueueBucket` недоступен до загрузки MSU
- Queue Bucket для хуков: регистрировать хуки можно в Normal-callback — Modern Hooks применяет их в Last-бакете автоматически
- Синтаксис deps в `mods_queue`: `"mod_msu, mod_stronghold"` — только запятая, **без `|` префикса**

---

## 2. Техническая карта реализации (Phase 0 Research Results)

> **Важно:** этот раздел заполнен по результатам изучения реального кода игры.
> Версии: Legends 19.1.47 · MSU 1.7.2 · Stronghold 2.17.0.
> Все пути — относительно `scripts/`.

### 2.1. Ключевые файлы (хуки которых нам нужны)

| Файл | Для чего нужен |
|---|---|
| `states/tactical_state` | `onBattleEnded()` — результат боя, здесь ловим победу над поселением |
| `states/world_state` | `showCombatDialog()` — запуск боя; input handling |
| `entity/world/settlement` | settlement entity; `addBuilding()`, `m.Factions[]`, `m.Buildings[]` |
| `entity/world/combat_manager` | `startCombat(_p1, _p2)` — прямой запуск боя между двумя parties |
| `ui/screens/world/world_town_screen` | town dialog — сюда добавляем кнопку «Lay Siege» |
| `entity/world/settlements/stronghold_player_base` | (Stronghold) шаблон player base, копируем create() |
| `factions/stronghold_player_faction` | (Stronghold) player faction, `addSettlement()` |
| `mod_stronghold/const/stronghold_various` | (Stronghold) `::Stronghold.getPlayerFaction()`, `::Stronghold.getPlayerBase()` |

### 2.2. Ключевые API вызовы

```squirrel
// Получить или убедиться что player faction существует
::Stronghold.getPlayerFaction()

// Добавить поселение в player faction
playerFaction.addSettlement(settlement)

// Пометить захваченное поселение как player base
settlement.getFlags().set("IsPlayerBase", true)
settlement.getFlags().set("IsMainBase", true)

// Добавить Stronghold management building в захваченное поселение
settlement.addBuilding(::new("scripts/entity/world/settlements/buildings/stronghold_management_building"), 6)

// Заспавнить новый player_base на месте захваченного поселения
::World.spawnLocation("scripts/entity/world/settlements/stronghold_player_base", tile.Coords)

// Проверить результат боя в tactical_state.onBattleEnded
local isVictory = this.Tactical.Entities.getCombatResult() == this.Const.Tactical.CombatResult.EnemyDestroyed
    || this.Tactical.Entities.getCombatResult() == this.Const.Tactical.CombatResult.EnemyRetreated

// Проверить что бой был против поселения
this.m.StrategicProperties.IsAttackingLocation  // true если атаковали location
this.m.StrategicProperties.LocationTemplate.OwnedByFaction  // faction ID поселения

// Сохранить ID атакуемого поселения до боя (temp flag)
::World.Statistics.getFlags().set("Dominion_ConquestSettlementID", settlement.getID())

// Запустить бой вручную (требует оба party isAttackable == true)
::World.Combat.startCombat(party1, party2)

// Запустить combat dialog с готовыми properties (не требует isAttackable)
::World.State.showCombatDialog(true, true, true, combatProperties, pos)
```

### 2.3. Архитектурное решение для Phase 1 (Siege triggering)

**Проблема:** Vanilla settlements НЕ являются `isAttackable()` — они не партии-враги на карте, а локации. Прямой `startCombat()` не работает.

**Решение (MVP):**
Использовать `showCombatDialog()` + ручная сборка `CombatProperties`:
1. Хук `world_town_screen` — добавить кнопку «Lay Siege» в главный диалог города.
2. При нажатии: закрыть town screen, заспавнить временную `garrison_party` рядом с поселением (5 militia).
3. Сохранить ID поселения: `::World.Statistics.getFlags().set("Dominion_ConquestSettlementID", settlement.getID())`.
4. Вызвать `::World.State.showCombatDialog(true, true, true)` — игра сама подберёт врагов рядом.

**Альтернатива (надёжнее):** Напрямую вызвать `showCombatDialog` с заранее собранными `CombatProperties`, где в `Parties` будет наша временная garrison party. Так делает Legends в `drive_away_bandits_contract.nut`.

### 2.4. Архитектурное решение для Phase 2 (Post-conquest)

**Хук:** `mods_hookExactClass("states/tactical_state", ...)`

**Логика в `onBattleEnded`:**
```squirrel
// 1. Проверяем победу + что это Dominion conquest
if (isVictory)
{
    local settlementID = ::World.Statistics.getFlags().get("Dominion_ConquestSettlementID")
    if (settlementID != null && settlementID != -1)
    {
        // 2. Находим захваченное поселение по ID
        local settlement = /* findSettlementByID(settlementID) */
        if (settlement != null)
        {
            ::Dominion.convertSettlement(settlement)
        }
        ::World.Statistics.getFlags().set("Dominion_ConquestSettlementID", -1)
    }
}
```

**`::Dominion.convertSettlement(settlement)`:**
```squirrel
// 1. Запомнить тайл и название
// 2. Деактивировать оригинальное поселение (settlement.setActive(false) + fadeOutAndDie)
// 3. Создать Stronghold player faction если не существует
// 4. Заспавнить stronghold_player_base на том же тайле
// 5. Передать имя оригинального поселения новой базе
// 6. addSettlement в player faction
```

> **Почему replace, а не retrofit?** Vanilla settlement не имеет `m.Stash`, `m.OverflowStash` и других полей, которые Stronghold UI ожидает в `stronghold_player_base`. Безопаснее заспавнить новый объект.

---

## 3. План разработки

**Общий подход:**
- TDD: сначала чек-лист, потом код, потом проверка.
- Каждая фаза — отдельный деплой + тест в чистой игре.
- Хуки регистрировать в `load.nut` (внутри mods_queue callback) — Modern Hooks применяет в Last-бакете.
- Все `mods_hookExactClass` / `mods_hookNewObject` вызовы — в отдельных файлах `hooks/`.
- Деплой: `Compress-Archive -Path scripts,mod_dominion,modinfo.json → mod_dominion.zip → data/`

### Phase 0: Setup ✅ ЗАВЕРШЕНО (2026-02-28 → 2026-03-01)

**Задачи:**
1. ✅ Изучить код Legends + Stronghold (research done)
2. ✅ Создать файловую структуру мода: `scripts/!mods_preload/`, `mod_dominion/`, `mod_dominion/const/`
3. ✅ Написать `modinfo.json` (для BB Launcher)
4. ✅ Написать `scripts/!mods_preload/mod_dominion.nut` — регистрация + очередь
5. ✅ Написать `mod_dominion/load.nut` + `mod_dominion/const/dominion_various.nut`
6. ✅ Задеплоить `mod_dominion.zip` в `data/`

**TDD чек-лист:**
- ✅ `Modern Hooks registered Dominion(mod_dominion) version 1.0.0`
- ✅ `Executing queued function [After: mod_msu, mod_stronghold] for Dominion`
- ✅ `MSU registered Dominion, version:1.0.0`
- ✅ `[Dominion] constants loaded`
- ✅ `[Dominion] initialized v1.0.0`
- ✅ Нет ошибок Dominion при старте
- ✅ `modinfo.json` добавлен в zip (BB Launcher)

**Найденные и исправленные баги:**
- `|mod_stronghold` — невалидный синтаксис (движок выбрасывает "wasn't formatted correctly")
- `::MSU.QueueBucket.VeryLate` в preload — undefined (mod_d* грузится до msu*)
- Решения задокументированы в `bb-legends-modding-guide.md` раздел 10

---

### Phase 1: Siege Trigger (кнопка «Lay Siege»)

**Задачи:**
1. Хук `ui/screens/world/world_town_screen` — добавить кнопку в главный диалог.
   - Показывать только если поселение НЕ player-owned (`!settlement.getFlags().get("IsPlayerBase")`).
2. При нажатии: предупреждение через event screen (штраф репутации, урон отношениям с фракцией).
3. Заспавнить `garrison_party` рядом с поселением (5 militia units).
4. Сохранить ID поселения в `World.Statistics.getFlags()`.
5. Закрыть town screen и вызвать `showCombatDialog`.

**TDD чек-лист:**
- [ ] Кнопка «Lay Siege» видна при входе в нейтральное поселение
- [ ] Кнопка НЕ видна в player-owned поселении
- [ ] Предупреждение показывается перед боем
- [ ] Бой запускается без краша
- [ ] В логах: `[Dominion] Siege started on <town_name>`
- [ ] После поражения ничего не меняется, флаг сброшен

**Контроль:** логи + скриншоты + отзыв пользователя.

---

### Phase 2: Conquest Logic (конвертация поселения)

**Задачи:**
1. Хук `states/tactical_state.onBattleEnded` — проверить победу + Dominion флаг.
2. Реализовать `::Dominion.convertSettlement(settlement)`:
   - Создать/получить Stronghold player faction.
   - Запомнить тайл и имя поселения.
   - Деактивировать оригинальное поселение.
   - Заспавнить `stronghold_player_base` на том же тайле.
   - Перенести имя.
   - `playerFaction.addSettlement(newBase)`.
3. Добавить сериализацию через флаги settlement'а (`getFlags()`).

**TDD чек-лист:**
- [ ] После победы — поселение меняет внешний вид (stronghold visuals)
- [ ] Stronghold management screen открывается через иконку базы
- [ ] Stash и Roster модули работают
- [ ] Сохранение + загрузка: база остаётся player-owned
- [ ] Повторный вход в базу — кнопка «Lay Siege» не показывается
- [ ] В логах: `[Dominion] Settlement <name> converted to player base`

**Контроль:** тест-сейв до/после захвата. Перезапуск игры, проверка что база не исчезла.

---

## 4. Отчётность

**Как Claude Code отчитывается:**
- После каждой фазы — полный отчёт + код + тесты + запись в `journal.md`.
- Перед началом следующей фазы — ждать подтверждения пользователя.
- Все изменения в структуру/API документировать в этом файле (раздел 2).
