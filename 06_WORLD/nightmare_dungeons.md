# Кошмары и Разломы: Динамические Подземелья / Nightmares & Rifts: Dynamic Dungeons

## Русский

### Философия: Тактика вместо Затыкивания
Кошмары (Разломы) — это не просто «ещё одно подземелье». Это живые, динамические зоны, где мобы используют ману, элитники рождаются из смерти игрока, а сложность адаптируется под контекст. Данж рассчитан на группу, но аккуратное соло возможно для опытных игроков.

### 1. Структура Разлома
Разломы — это итерации снов Спящего Бога. Они появляются в случайных местах, но не блокируют основное повествование. Некоторые разломы — сюжетные (фиксированные), остальные — динамические.

**NPC вокруг разлома:**
1.  **Близко к городу:** Вокруг разлома быстро образуются зеваки, торговцы и стража. Торговцы продают расходники, стража помогает зачищать мобов.
2.  **Далеко от города:** Никаких NPC. Разлом максимально сложен, игрок предоставлен сам себе.
3.  **Эффект стражи:** Если стража успела убить часть мобов до прихода игрока, сложность снижается. Это создаёт социальную динамику: игроки могут координироваться через стражу или идти в одиночку на полную сложность.

### 2. Механика Мобов (х3 и Мана)
Мобы в разломе — это усиленные версии обычных существ региона.
*   **Множитель:** Все мобы получают **х3 к HP и MP** от базовых значений в этой зоне.
    *   *Пример:* Если ящеролюд 10-го уровня имеет 30 HP, то в разломе у него 90 HP.
*   **Мана у мобов:** Мобы имеют пул маны, что предотвращает бесконечный спам кастов. Игрок может кайтить моба, заставляя его тратить ману, а затем добивать, когда он беззащитен. Это привносит тактику и глубину в бой.
*   **Фиксированный состав:** Количество мобов строго нормировано. Нет «золотых ящерок» или «лягушек-несунов» — все мобы фиксированные, дроп рассчитан на N мобов. Это исключает абуз ресурсов.

### 3. Механика Смерти и Возмездия (Death and Retribution)
Смерть в игре — это не конец и не повод для токсичности, а начало мини-квеста по возвращению долга.
*   **Безопасная экипировка:** При смерти выпадают *только* предметы из инвентаря. Надетые на персонажа вещи (броня, оружие, книги) остаются при нем и **не дропаются**.
*   **Личный труп (Soulbound Corpse):** Поднять вещи с трупа может *только сам владелец*. Другие игроки не могут взаимодействовать с вашим трупом, что полностью исключает кемпинг и гриферство.
*   **Эволюция Убийцы:** Моб, который нанес последний (смертельный) удар, мгновенно мутирует в **Элитную версию** себя, **только если у погибшего был непустой инвентарь** и **не более 1 раза на спавн**. После смерти на персонажа накладывается 15-минутный дебафф «Пережитый ужас», блокирующий повторную мутацию моба-убийцы (anti-farm: нельзя намеренно умирать, чтобы плодить Элиты на одном спавне).
*   **Награда за риск:** Когда вы возвращаетесь за своими пожитками, вас ждут не просто те же мобы, а усиленная группа с Элитным убийцей во главе. Это превращает раздражение от смерти в азарт: «Этот гоблин меня убил? Отлично, теперь он Элитный, с него упадет больше опыта и крутой лут, пока я забираю свое».

### 3.1. Исключение «Форма Демона» (ссылка из reputation_system.md)
Персонаж на репутации **−20** превращается в Демона под прямым управлением игрока (урон `Базовый_урон × 2`, броня 0, карта/миникарта выключены, все — красные цели, таймер 10 минут до самоуничтожения). При смерти Демона выпадает 100% надетого оружия (броня сохраняется), репутация возвращается на −19, но метка **«Искупление»** навсегда закрывает стандартную отмывку кармы — в Разломах это исключение применяется так же: убийство мобов в Разломе не отмывает репутацию персонажу с меткой «Искупление», остаётся только тяжёлое искупление.

### 4. Босс Разлома: Осколок Восприятия
Ключ к закрытию разлома — всегда босс, воплощающий «Осколок Восприятия» Спящего Бога.
*   **Дроп:** С босса есть шанс получить **книгу навыков**, всегда рандомную под уровень игрока. Это основной источник редких книг. Книги до 30-го уровня легальны и продаются в профильных гильдиях города; книги 30+ являются запрещёнными (их сбыт идёт только через странствующих торговцев в PvP-зоне — см. `06_WORLD/lore_and_factions.md`).
*   **Механика:** Босс имеет уникальные способности, связанные с темой разлома (например, босс «Щелкунчик» использует механики кукол и игрушек).

### 5. Динамическая Сложность и Переиспользование Паттернов
Разломы используют одни и те же паттерны (например, «Щелкунчик»), но в разных локациях с разной сложностью.
*   **Пример:** Новичок проходит разлом «Щелкунчик» в стартовой локации (уровень 1-10). Он изучает механики: куда бежать, что жать, как кайтить.
*   **Эндгейм:** Тот же «Щелкунчик» появляется в локации 49+, но мобы имеют х3 HP/MP от уровня 49+ базы. Игрок уже знает паттерн, но должен применить его на новом уровне сложности.
*   **Эффект:** Это создает чувство прогресса и мастерства. Игрок не учит новые механики с нуля, а применяет старые знания в новых условиях.

---

## English

### Philosophy: Tactics Over Zerging
Nightmares (Rifts) are not just "another dungeon". They are living, dynamic zones where mobs use mana, elites are born from player death, and difficulty adapts to context. The dungeon is designed for a group, but careful soloing is possible for experienced players.

### 1. Rift Structure
Rifts are iterations of the Sleeping God's dreams. They appear in random locations but do not block the main narrative. Some rifts are story-driven (fixed), others are dynamic.

**NPCs Around the Rift:**
1.  **Near a City:** Zealots, traders, and guards quickly gather around the rift. Traders sell consumables, guards help clear mobs.
2.  **Far from a City:** No NPCs. The rift is at maximum difficulty, the player is on their own.
3.  **Guard Effect:** If the guard manages to kill some mobs before the player arrives, difficulty decreases. This creates social dynamics: players can coordinate through the guard or go solo for full difficulty.

### 2. Mob Mechanics (x3 and Mana)
Mobs in the rift are enhanced versions of normal creatures in the region.
*   **Multiplier:** All mobs receive **x3 HP and MP** from base values in that zone.
    *   *Example:* If a level 10 lizardman has 30 HP, in the rift he has 90 HP.
*   **Mob Mana:** Mobs have a mana pool, preventing infinite spell spam. The player can kite the mob, forcing it to waste mana, then finish it off when it's defenseless. This adds tactics and depth to combat.
*   **Fixed Composition:** Mob count is strictly normalized. No "golden lizards" or "loot-carrying frogs" — all mobs are fixed, drop is calculated for N mobs. This prevents resource abuse.

### 3. Death and Retribution Mechanics
Death in the game is not an end or a reason for toxicity, but the start of a mini-quest to reclaim what is yours.
*   **Safe Equipment:** Upon death, *only* inventory items drop. Equipped items (armor, weapons, books) stay on the character and **do not drop**.
*   **Soulbound Corpse:** Only the owner can loot their own corpse. Other players cannot interact with your corpse, completely eliminating corpse camping and griefing.
*   **Evolution of the Killer:** The mob that landed the final (killing) blow instantly mutates into an **Elite version** of itself, **only if the slain player had a non-empty inventory (non-zero loot)** and **no more than once per mob spawn**. After death the character receives a 15-minute **"Lingering Dread"** debuff that blocks the killer mob from mutating again (anti-farm: you cannot deliberately die to farm Elites on the same spawn).
*   **Reward for Risk:** When you return for your belongings, you face not just the same mobs, but an enhanced group led by the Elite killer. This turns the frustration of death into excitement: "This goblin killed me? Great, now he's an Elite, he'll drop more XP and better loot while I get my stuff back."

### 4. Rift Boss: Shard of Perception
The key to closing a rift is always a boss embodying a "Shard of Perception" of the Sleeping God.
*   **Drop:** The boss has a chance to drop a **skill book**, always randomized to the player's level. This is the main source of rare books. Books up to level 30 are legal and sold in the city's specialized guilds; 30+ books are forbidden (their sales go only through wandering traders in the PvP zone — see `06_WORLD/lore_and_factions.md`).
*   **Mechanic:** The boss has unique abilities related to the rift's theme (e.g., the "Nutcracker" boss uses puppet and toy mechanics).

### 5. Dynamic Difficulty & Pattern Reuse
Rifts use the same patterns (e.g., "Nutcracker") but in different locations with different difficulty.
*   **Example:** A newbie clears the "Nutcracker" rift in the starting area (level 1-10). They learn the mechanics: where to run, what to press, how to kite.
*   **Endgame:** The same "Nutcracker" appears in a level 49+ location, but mobs have x3 HP/MP from the level 49+ base. The player already knows the pattern but must apply it at a new difficulty level.
*   **Effect:** This creates a sense of progression and mastery. The player doesn't learn new mechanics from scratch but applies old knowledge in new conditions.