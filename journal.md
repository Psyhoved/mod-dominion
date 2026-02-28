# Журнал разработки мода «Dominion»

---

## Phase 0: Research & Documentation — 2026-02-28

### Статус: ✅ Завершено

### Что изучено

**Установленные версии (D:\SteamLibrary\steamapps\common\Battle Brothers\data\):**
- Legends: `19.1.47`
- MSU: `1.7.2`
- Stronghold: `2.17.0`
- Modern Hooks: установлен

**Ключевые findings из кода:**

1. **Проблема "Ctrl+Click" из PRD была некорректной.** Settlements — это locations, а не attackable parties. Прямой `startCombat()` не работает (`isAttackable() == false`). Решение: добавить кнопку «Lay Siege» в `world_town_screen` и использовать `showCombatDialog()` с ручными `CombatProperties`.

2. **Post-battle hook.** Точка входа — `tactical_state.onBattleEnded()`. Проверять `isVictory` и custom флаг `Dominion_ConquestSettlementID` в `::World.Statistics.getFlags()`. Флаг устанавливается до входа в бой, сбрасывается после.

3. **Конвертация поселения (Phase 2).** Нельзя "дооснастить" vanilla settlement Stronghold-механиками напрямую: у него нет `m.Stash`, `m.OverflowStash`. Решение: деактивировать оригинальное поселение, заспавнить `stronghold_player_base` на том же тайле, перенести имя. API: `::World.spawnLocation(script, tile.Coords)`.

4. **Stronghold player faction.** Уже существует в Stronghold: `::Stronghold.getPlayerFaction()` возвращает `Const.FactionType.Player` faction. Используем его для регистрации захваченной базы. `playerFaction.addSettlement(base)`.

5. **settlement.getFlags() — встроенная сериализация.** Флаги settlement сохраняются в сейв из коробки. Используем для `IsPlayerBase`, `IsMainBase` и прочих меток Dominion.

**Файлы для хуков (Phase 1 + 2):**
- `states/tactical_state` — `onBattleEnded`
- `ui/screens/world/world_town_screen` — кнопка Lay Siege
- `entity/world/settlement` — при необходимости расширения

### Изменения в документации

- `mod-Dominion_PRD_and_Dev_Plan.md` — полностью переработан:
  - Добавлен раздел 2 «Техническая карта реализации» с реальными API
  - Исправлена архитектура Phase 1 (Ctrl+Click → кнопка в town dialog)
  - Исправлена архитектура Phase 2 (retrofit → replace + spawn)
  - Stronghold обозначен как **жёсткая** зависимость
  - Out of Scope очищен (без Phase 3)
- `bb-legends-modding-guide.md` — полностью переработан:
  - Удалён дублированный plain-text контент
  - Добавлены реальные примеры кода для всех фаз Dominion
  - Добавлена таблица ключевых файлов Legends 2026
  - Добавлены паттерны из кода Stronghold и Legends

### Следующий шаг

Phase 0 (Research) завершён. Переходим к Phase 0 (Setup) — создание файловой структуры мода.

---

## Phase 0: Setup — 2026-02-28

### Статус: ✅ Завершено

### Что создано

**Файловая структура:**
```
scripts/!mods_preload/mod_dominion.nut   ← preload + registration
mod_dominion/load.nut                    ← main loader
mod_dominion/const/dominion_various.nut  ← flags + helpers
mod_dominion.zip                         → deployed to game data/
```

### Ошибки и исправления

**Баг: `mods_queue` с `|mod_stronghold` падал с ошибкой.**
- Симптом: `Queue information |mod_stronghold wasn't formatted correctly`
- Причина: Синтаксис `|` для опциональных зависимостей не поддерживается движком
- Исправление: Убрали `|` — обе зависимости hard required: `"mod_msu, mod_stronghold"`

**Баг: `::MSU.QueueBucket.VeryLate` недоступен в preload.**
- Причина: `mod_dominion.nut` загружается алфавитно ДО `msu.nut` (mod_d < ms)
- Исправление: Убрали 4-й аргумент bucket — defaults to Normal, как у Stronghold

### TDD checklist — ✅ Все чеки пройдены

- ✅ `Modern Hooks registered Dominion(mod_dominion) version 1.0.0`
- ✅ `Executing queued function1 [After: mod_msu, mod_stronghold] for Dominion`
- ✅ `MSU registered Dominion, version:1.0.0`
- ✅ `[Dominion] constants loaded`
- ✅ `[Dominion] initialized v1.0.0`
- ✅ Нет ошибок Dominion при старте

### Следующий шаг

**Phase 1 (Siege Trigger):** хук `world_town_screen`, кнопка «Lay Siege», запуск боя через `showCombatDialog`.

---
