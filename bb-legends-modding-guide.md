# Руководство по разработке субмодов для Battle Brothers: Legends (2026)

**Версия:** 2.1 · **Дата обновления:** 2026-03-01

**Для кого:** Claude Code и любой моддер, создающий субмоды поверх **Legends supermod**.

> **Важно:** Legends 2026 полностью переписан на Modern Hooks + MSU.
> Прямое перезаписывание файлов vanilla/Legends **запрещено** — конфликт при любом обновлении.

---

## Оглавление

1. [Философия и принципы](#1-философия)
2. [Подготовка окружения](#2-подготовка)
3. [Инструменты](#3-инструменты)
4. [Squirrel — ключевые моменты](#4-squirrel)
5. [Система загрузки и MSU Queue Buckets](#5-queue)
6. [MSU — обязательный фундамент](#6-msu)
7. [Modern Hooks — основной инструмент](#7-modern-hooks)
8. [Структура кода Legends (ключевые файлы 2026)](#8-структура)
9. [Best Practices](#9-best-practices)
10. [Типичные ошибки](#10-ошибки)
11. [Рабочие паттерны и примеры](#11-паттерны)
12. [Сериализация и совместимость сохранений](#12-serialization)
13. [Тестирование и релиз](#13-тестирование)
14. [Ресурсы и сообщество](#14-ресурсы)

---

## 1. Философия

Legends — это **платформа** (~80-90% vanilla-кода затронуто).

> **Главный принцип:** «Никогда не копируй и не перезаписывай файлы Legends/vanilla. Только хуки и MSU-стандарты.»

Каждый субмод обязан:
- Зависеть от `mod_msu` и `mod_modern_hooks`
- Регистрироваться через `::MSU.registerMod` (или `::mods_registerMod`)
- Использовать правильные **Queue Buckets**
- Следовать CLA при внесении изменений в core Legends

---

## 2. Подготовка окружения

### Шаг 1. Папка моддинга
Создай `C:\BB-Modding\` с подпапками:
```
C:\BB-Modding\
├── reference\vanilla\   ← распакованные nut-файлы игры
├── reference\legends\   ← распакованные nut-файлы Legends
├── reference\stronghold\ ← распакованные nut-файлы Stronghold
└── mods\                ← твои субмоды
```

### Шаг 2. Декомпиляция vanilla + Legends
```bash
# 1. Скопируй data_001.dat → переименуй в data_001.zip → распакуй
# 2. Скачай Adam Milazzo's Mod Kit (2019, всё ещё актуален)
# 3. Распакованный data_001 → в bin/ кита → запусти massdecompile.bat
# 4. Повтори для mod_legends-*.zip из папки игры
```

### Шаг 3. Клонировать репозитории
```bash
git clone https://github.com/Battle-Brothers-Legends/Legends-public -b development
git clone https://github.com/MSUTeam/MSU
```

### Шаг 4. Тестовая копия игры
Отдельная папка Steam-игры **только** с: `Legends + MSU + Modern Hooks + Stronghold + твой мод`.

---

## 3. Инструменты

| Инструмент | Назначение |
|---|---|
| VS Code + Squirrel extension | основной редактор |
| Adam Milazzo Mod Kit | декомпиляция/компиляция `.nut` |
| `build_legends_mod.py` из Legends-public | сборка мода |
| `bbrusher.exe` | спрайты |
| `data/logs/` + `::logInfo` | дебаг |
| Git | обязательно |
| BB Launcher | менеджер модов |
| Discord Legends (#modding) | быстрый саппорт |

---

## 4. Squirrel — ключевые моменты

```squirrel
// <- для новых полей в существующем объекте
o.m.MyNewField <- false;

// this. — контекст текущего объекта
this.m.Value = 100;

// :: — глобальная таблица
::logInfo("MyMod: hello");

// Сохранение super перед переопределением (ОБЯЗАТЕЛЬНО)
local superCreate = o.create;
o.create = function()
{
    superCreate();
    // твой код
}

// Новый класс через MSU
::MSU.new("scripts/skills/perks/perk_my_new_perk");
```

**Важно:** избегай рекурсии в хуках — всегда сохраняй `local superFunc = ...` перед переопределением.

---

## 5. Система загрузки и MSU Queue Buckets

Моды грузятся **по алфавиту** имени `.zip`.

### Queue Buckets (порядок загрузки)

| Bucket | Когда использовать |
|---|---|
| `VeryEarly` | патчи самого MSU/Modern Hooks |
| `Early` | базовые хуки конфигов |
| `Normal` | большинство контента |
| `Late` | хуки, зависящие от других модов |
| `VeryLate` | post-Legends хуки, MSU финальная инициализация |

```squirrel
// Стандартная регистрация мода
::mods_registerMod("mod_dominion", "1.0.0", "Dominion");

// Без bucket-аргумента — defaults to Normal (самый безопасный вариант для preload-файла)
::mods_queue("mod_dominion", "mod_msu, mod_stronghold", function()
{
    // Весь код здесь — выполняется ПОСЛЕ MSU и Stronghold
    ::logInfo("[Dominion] initialized");
});
```

> **Синтаксис зависимостей в `mods_queue` (подтверждено на движке BB):**
> - `"mod_a"` — hard dep: ждать mod_a
> - `"mod_a, mod_b"` — hard deps: ждать оба (разделитель — запятая + пробел)
> - `"mod_a, mod_b, mod_c"` — три и более: запятые
>
> ⚠️ **ВАЖНО: `|mod_a` не работает.** Синтаксис с `|` как префиксом для опциональных зависимостей движком **не поддерживается** — вызывает `"Queue information wasn't formatted correctly"` и полностью прерывает выполнение preload-файла.
>
> ⚠️ **ВАЖНО: `::MSU.QueueBucket.*` недоступен в preload-файлах.** Preload-файлы грузятся в алфавитном порядке. Если имя мода начинается на `mod_d*` — он загружается до `msu.nut` (`m > d`), и `::MSU.QueueBucket` ещё не определён. Передача bucket-аргумента вызовет ошибку. Решение: не указывать bucket (Normal по умолчанию) — хуки применяются Modern Hooks в Last-бакете в любом случае.

---

## 6. MSU — обязательный фундамент

### Что даёт MSU
- Стандартизированные хуки и события
- `::MSU.System.ModSettings` — система настроек
- Сериализация с версионированием (flag-based)
- `WeightedContainer`, `OrderedMap`, `SemVer`
- Tooltip-система, Keybinds, Persistent Data
- Vanilla bug fixes

### Регистрация через MSU (современный стиль)

```squirrel
::Dominion <- {
    ID = "mod_dominion",
    Name = "Dominion",
    Version = "1.0.0"
};

::mods_registerMod(::Dominion.ID, ::Dominion.Version, ::Dominion.Name);

// Без bucket-аргумента — ::MSU.QueueBucket недоступен в preload!
// Зависимости через запятую, без | префикса.
::mods_queue(::Dominion.ID, "mod_msu, mod_stronghold", function()
{
    ::Dominion.Mod <- ::MSU.Class.Mod(::Dominion.ID, ::Dominion.Version, ::Dominion.Name);
    // Вся инициализация
});
```

**Документация:** https://github.com/MSUTeam/MSU/wiki

---

## 7. Modern Hooks — основной инструмент

### Основные функции

```squirrel
// Хук конкретного класса (наиболее точный — для settlement, tactical_state и т.п.)
::mods_hookExactClass("states/tactical_state", function(o)
{
    local superOnBattleEnded = o.onBattleEnded;
    o.onBattleEnded = function()
    {
        superOnBattleEnded();
        // твой код после оригинала
    }
});

// Хук всех новых объектов класса (для добавления поведения всем экземплярам)
::mods_hookNewObject("ui/screens/world/world_town_screen", function(o)
{
    local superShow = o.show;
    o.show = function( _settlement )
    {
        superShow(_settlement);
        // добавить кнопку Lay Siege
    }
});

// Хук дочерних классов (если нужно затронуть все наследники)
::mods_hookChildren("entity/world/settlement", function(o)
{
    // затронет village, city, fort и т.д.
});

// Новый стиль через MSU.MH (для Legends 2026)
::MSU.MH.hook("scripts/states/world_state", function(q)
{
    q.myNewMethod <- function()
    {
        // новый метод
    }

    q.existingMethod = @(__original) function( _arg )
    {
        __original(_arg);
        // твой код
    }
});
```

**Документация:** https://bbmodding.enduriel.com/docs/modern-hooks/

---

## 8. Структура кода Legends (ключевые файлы 2026)

```
scripts/
├── states/
│   ├── world_state.nut          ← world map: combat dialog, input, serialization
│   └── tactical_state.nut       ← battle: onBattleEnded, CombatResult
├── entity/world/
│   ├── settlement.nut           ← settlement base class: addBuilding(), m.Factions[]
│   ├── combat_manager.nut       ← startCombat(p1, p2)
│   └── settlements/
│       ├── stronghold_player_base.nut   ← (Stronghold) player base entity
│       └── buildings/
│           └── stronghold_management_building.nut
├── factions/
│   ├── faction.nut              ← base: m.Settlements[], addSettlement()
│   ├── noble_faction.nut        ← noble house faction
│   └── stronghold_player_faction.nut   ← (Stronghold) player faction
├── ui/screens/world/
│   ├── world_town_screen.nut    ← town dialog screen
│   └── world_campfire_screen.nut
├── mod_legends/const/
│   └── stronghold_various.nut  ← ::Stronghold.getPlayerFaction(), getPlayerBase()
└── config/
    └── legends_*.nut            ← perks, origins, items config
```

### Ключевые факты из кода

- `settlement.m.Factions[0]` — ID главной фракции поселения
- `settlement.getFlags()` — флаги settlement'а (сохраняются в сейв)
- `settlement.addBuilding(building, slot)` — добавить здание в слот (слот 6 = management в Stronghold)
- `tactical_state.m.StrategicProperties.IsAttackingLocation` — был ли бой против location
- `tactical_state.m.StrategicProperties.LocationTemplate.OwnedByFaction` — faction ID атакованного location
- `::World.Statistics.getFlags()` — глобальные runtime-флаги (не в сейве по умолчанию)
- `::Stronghold.getPlayerFaction()` — возвращает `Const.FactionType.Player` faction или null
- `::Stronghold.getPlayerBase()` — возвращает settlement с `IsPlayerBase == true` или false

---

## 9. Best Practices (2026)

1. **Всегда** `local superFunc = o.methodName` перед переопределением.
2. Пиши код **только на английском** + подробные комментарии.
3. Тестируй с минимальным набором (Legends + MSU + Modern Hooks + Stronghold + твой мод).
4. **Никогда** не меняй ID существующих предметов/скиллов/поселений.
5. Используй `settlement.getFlags()` для хранения данных — они сериализуются.
6. Логируй всё через `::logInfo("[ModName] ...")`, `::logWarning`, `::logError`.
7. Следуй CLA при любом PR в Legends-public.
8. Добавляй мод в [Submod Compatibility Spreadsheet](https://discord.gg/yEQEUqsbVX).
9. Указывай перед каждым хуком: bucket, зависимости, как тестировать.
10. Для временных данных (не нужны после боя) используй `::World.Statistics.getFlags()`.

---

## 10. Типичные ошибки

| Ошибка | Последствия | Решение |
|---|---|---|
| Перезапись целого файла | Конфликт при обновлении Legends | Только `::mods_hookExactClass` |
| Неправильный Queue Bucket | Хук срабатывает до зависимости | Явно указывай deps; omit bucket в preload |
| Рекурсия в хуке | Stack overflow | Сохраняй `local super = o.method` |
| Игнор null-проверок | Краш в бою | `if (target == null) return;` |
| Hardcode путей к файлам | Не работает после обновления | `::mods_getRegisteredMod("id")` |
| Изменение сохранений без versioning | Сломанные сейвы | `settlement.getFlags()` + миграции |
| Длинные циклы в `onUpdate` | Просадка FPS | MSU таймеры |
| `startCombat()` на location | Crash (location не `isAttackable()`) | `showCombatDialog()` с properties |
| Прямое изменение `m.Factions[]` без уведомления faction | Утечки памяти, orphan settlement | Всегда через `faction.addSettlement()` |
| `\|mod_a` в строке deps `mods_queue` | `"Queue information wasn't formatted correctly"` — preload-файл прерывается | Только `"mod_a, mod_b"` через запятую |
| `::MSU.QueueBucket.*` в preload-файле | Undefined var crash если мод грузится до MSU | Не передавай bucket в `mods_queue` из preload; Normal по умолчанию |
| Мод не виден в BB Launcher | Лаунчер не находит мод | Добавить `modinfo.json` в корень zip: `{id, version, name, description}` |

---

## 11. Рабочие паттерны и примеры

### Пример 1: Регистрация мода (рабочий шаблон mod_dominion)

```squirrel
// scripts/!mods_preload/mod_dominion.nut
// Bucket: Normal (no arg) — ::MSU.QueueBucket недоступен в preload-файле
// Deps: запятая как разделитель, без | префикса

::Dominion <- {
    ID      = "mod_dominion",
    Name    = "Dominion",
    Version = "1.0.0"
};

::mods_registerMod(::Dominion.ID, ::Dominion.Version, ::Dominion.Name);

::mods_queue(::Dominion.ID, "mod_msu, mod_stronghold", function()
{
    ::Dominion.Mod <- ::MSU.Class.Mod(::Dominion.ID, ::Dominion.Version, ::Dominion.Name);
    this.include(::Dominion.ID + "/load.nut");
});

// load.nut выполняет include подфайлов и пишет logInfo об инициализации
```

> **Почему `this.include` а не `::include`?** Внутри `mods_queue` callback `this` — контекст движка с доступом к `include`. Оба варианта работают, `this.include` — более явный.

### Пример 2: Добавление кнопки в town dialog (Phase 1)

```squirrel
// mod_dominion/hooks/world_town_screen.nut

::mods_hookNewObject("ui/screens/world/world_town_screen", function(o)
{
    // Паттерн: добавляем новый метод-обработчик кнопки
    o.dominion_onLaySiegeClicked <- function()
    {
        local settlement = this.m.Town; // текущее поселение
        if (settlement == null || settlement.getFlags().get("IsPlayerBase") == true)
        {
            return; // уже наша — не осаждаем
        }
        // Сохраняем ID для post-battle hook
        ::World.Statistics.getFlags().set("Dominion_ConquestSettlementID", settlement.getID());
        // Закрываем town screen и запускаем осаду
        ::World.State.getMenuStack().popAll(true);
        ::Dominion.startSiege(settlement);
    }
});
```

### Пример 3: Перехват результата боя (Phase 2)

```squirrel
// mod_dominion/hooks/tactical_state.nut

::mods_hookExactClass("states/tactical_state", function(o)
{
    local superOnBattleEnded = o.onBattleEnded;
    o.onBattleEnded = function()
    {
        // Сначала оригинальная логика
        superOnBattleEnded();

        // Проверяем — это был Dominion conquest?
        local settlementID = ::World.Statistics.getFlags().get("Dominion_ConquestSettlementID");
        if (settlementID == null || settlementID == -1)
        {
            return; // обычный бой — не наш
        }

        local isVictory = this.Tactical.Entities.getCombatResult() == this.Const.Tactical.CombatResult.EnemyDestroyed
            || this.Tactical.Entities.getCombatResult() == this.Const.Tactical.CombatResult.EnemyRetreated;

        if (isVictory)
        {
            local settlement = ::Dominion.findSettlementByID(settlementID);
            if (settlement != null)
            {
                ::Dominion.convertSettlement(settlement);
            }
        }

        // Сбрасываем флаг в любом случае
        ::World.Statistics.getFlags().set("Dominion_ConquestSettlementID", -1);
    }
});
```

### Пример 4: Конвертация поселения (Phase 2 core)

```squirrel
// mod_dominion/dominion_core.nut

::Dominion.convertSettlement <- function(_settlement)
{
    ::logInfo("[Dominion] Converting settlement: " + _settlement.getName());

    // 1. Запомнить позицию и имя
    local tile   = _settlement.getTile();
    local name   = _settlement.getName();

    // 2. Получить или создать Stronghold player faction
    local playerFaction = ::Stronghold.getPlayerFaction();
    if (playerFaction == null)
    {
        ::logError("[Dominion] Stronghold player faction not found! Is Stronghold installed?");
        return;
    }

    // 3. Деактивировать и убрать оригинальное поселение
    _settlement.setActive(false);
    _settlement.fadeOutAndDie();

    // 4. Заспавнить Stronghold player base на том же тайле
    local newBase = ::World.spawnLocation(
        "scripts/entity/world/settlements/stronghold_player_base",
        tile.Coords
    );

    if (newBase == null)
    {
        ::logError("[Dominion] Failed to spawn player base at " + tile.Coords);
        return;
    }

    // 5. Настроить новую базу
    newBase.m.Name = name;
    newBase.getFlags().set("IsPlayerBase", true);
    newBase.getFlags().set("IsMainBase", true);

    // 6. Зарегистрировать в player faction
    playerFaction.addSettlement(newBase);
    newBase.startUpgrading();
    newBase.onBuild();

    ::logInfo("[Dominion] Settlement '" + name + "' converted to player base!");
}

::Dominion.findSettlementByID <- function(_id)
{
    foreach (settlement in ::World.EntityManager.getSettlements())
    {
        if (settlement.getID() == _id)
        {
            return settlement;
        }
    }
    ::logWarning("[Dominion] Settlement with ID " + _id + " not found");
    return null;
}
```

---

## 12. Сериализация и совместимость сохранений

Используй **flag-based сериализацию** — позволяет добавлять/удалять моды без потери сейвов.

```squirrel
// Флаги settlement сохраняются автоматически (встроено в vanilla)
settlement.getFlags().set("IsPlayerBase", true);    // bool
settlement.getFlags().set("DominionTier", 1);       // int
settlement.getFlags().set("DominionName", "Keep");  // string

// Чтение с дефолтом
local tier = settlement.getFlags().get("DominionTier") || 0;
local isOwned = settlement.getFlags().get("IsPlayerBase") == true;
```

> **Почему `settlement.getFlags()` а не MSU Serialization?**
> `getFlags()` на settlement встроен в vanilla и сохраняется из коробки.
> MSU Serialization нужен для данных на уровне мода/кампании (не привязанных к entity).

---

## 13. Тестирование и релиз

**Тестовый стенд:** чистая игра + `Legends + MSU + Modern Hooks + Stronghold + твой мод`.

**Порядок тестирования:**
1. Запустить игру → проверить логи `data/logs/` на ошибки при загрузке.
2. Новая кампания → проверить TDD чек-лист фазы.
3. Сохранить → перезагрузить → проверить сохранность данных.
4. Добавить другой популярный субмод → проверить совместимость.

**Релиз:**
- `.zip` с `modinfo.json`, описание на Nexus + GitHub
- Добавить в [Legends Compatibility Spreadsheet](https://discord.gg/yEQEUqsbVX)
- Тег версии в git

---

## 14. Ресурсы и сообщество

- [Legends GitHub](https://github.com/Battle-Brothers-Legends/Legends-public) — source + docs
- [MSU Wiki](https://github.com/MSUTeam/MSU/wiki) — полная документация MSU
- [Modern Hooks Docs](https://bbmodding.enduriel.com/docs/modern-hooks/) — хуки
- [Legendmod Fandom](https://legendmod.fandom.com/wiki/Modding) — туториалы
- [Discord Legends](https://discord.gg/yEQEUqsbVX) — канал #modding
- [Lord Midas YouTube](https://youtube.com) — туториалы 2021-2025

---

*Этот документ — живая база. Обновляй по мере работы над модом.*
