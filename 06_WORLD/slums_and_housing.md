# Трущобы, Жилье и Клановая Система / Slums, Housing & Clan System

## Русский

### Философия: Из грязи в князи и Цена Кровати
Мир жесток, и система не прощает слабости. Путь героя начинается не с триумфа, а с предательства системы. Жилье и кланы — это не просто косметика, это главный «золотой сток» (Gold Sink) и мотивация для объединения.

### 1. Нарративный старт: Единый старт «Странник» (не Трущобы)
Новичок **не стартует** в Трущобах. Все начинают одинаково — крестьянами-рекрутами в базовой одежде по регламенту, поэтому одетый рекрут свободно проходит мимо городской стражи (см. единую последовательность проверки ниже).

Нативный туториал с Варгусом (построение, шаг `W` по нику, перекаты, спарринги на деревянных мечах до 30% HP в «Классике», поединок с инструктором, 3–5 уровней и SP), привал и вылазка за Сферой Забвения, гибель Варгуса — описан в `06_WORLD/tutorial_narrative.md`.

**Трущобы как закрытая долговая зона (правило «Детского дома»):** Трущобы срабатывают как наказание, а не как стартовая точка. Если игрок арендовал комнату в городе, ушёл в офлайн/реал и не продлил аренду (таймер идёт в реальном времени), он просыпается на улице в рванье и вынужден набить 3 золота на крысах, чтобы купить одежду и вернуться в город.

### 2. Единая проверка стражи на входе («встречают по одёжке»)
1.  **Режим Трущоб:** Пока персонаж в рваных тряпьях из Трущоб и без денег, стража в радиусе входа разворачивает его обратно в закрытую зону Трущоб, пока он не заработает на нормальную одежду (цикл Варгуса за 3 золота).
2.  **Внешний мир:** Как только персонаж одет и вышел в основной мир, на городских воротах работает **проверка репутации** (Изгоев −1..−19 стража не пускает в столицы).

### 3. Механика Жилья и Аренды (The Rent Gold Sink)
В игре нет бесплатного отдыха. Сон восстанавливает HP/MP и снимает дебаффы усталости, но за это нужно платить.
*   **Ночлежка в Трущобах:** Дешево, но дает шанс проснуться с дебаффом «Обворован» или «Болезнь».
*   **Аренда комнаты в городе:** Стоит 1000g в неделю. Дает бафф «Отдохнувший» (+5% к регенерации выносливости).
*   **Правило «Детского дома» (The Orphanage Effect):** Если игрок не оплачивает аренду вовремя (таймер идёт в реальном времени), его точка возрождения принудительно переносится в Трущобы. Он просыпается с дебаффом «Истощение» и должен пробиваться обратно в город.
*   **Покупка жилья:** На высоких уровнях игрок может выкупить комнату навсегда, избавившись от еженедельной платы.

### 3.1. Множественная Аренда и Физическое Присутствие (Multiple Properties & Physical Presence)
В мире Project Nightmares нет магических порталов в «личный инстанс-домик». Жилье — это физические комнаты в реальных городах мира.

*   **Свобода выбора:** Игрок может арендовать помещения сразу в нескольких локациях. Например, комфортную комнату в Столице (с баффами и безопасностью) и дешевую «койку за шапку сухарей» в приграничной деревне рядом с точкой фарма.
*   **Экономический смысл (Gold Sink):** Поддержание нескольких точек требует регулярной оплаты аренды. Это создает мощный, постоянный отток золота из экономики, контролируя инфляцию.
*   **Логистика:** Чтобы воспользоваться вещами из сундука в дальней квартире, игрок должен физически туда добраться. Это создает органичные маршруты перемещения по миру и не дает игроку «запереться» в одной безопасной локации навсегда. Мы не гладим игрока по головке: комфорт стоит денег, а суровый выживальщик всегда выберет риск и дешевизну.

### 4. Клановая Система: От Койки до Родового Гнезда
Вступление в клан муссируется не абстрактными бонусами, а **конкретными бытовыми и экономическими преимуществами**. Создание клана стоит **5 000 золотых**.

*   **Уровень 1: Взвод (5 000g).** Казарма на 15 человек. КЛ получает отдельную койку, остальные спят на шумных двухъярусных кроватях. Просыпаешься с 95% HP, без баффов. Есть общий клановый сундук.
*   **Уровень 2: Рота (20 000g).** Расширение до 50 человек. У каждого бойца появляется **личное спальное место** и **личный сундук** (аналог платной комнаты в таверне, но бесплатно и без еженедельной аренды).
    *   *Содержание вместо бесплатной койки:* спальное место на 2-м уровне **не бесплатное** — за каждого жильца из **казны клана** ежедневно списывается содержание (фиксированная ставка за голову). Клан с пустым складом не может держать «мёртвые души»: неоплаченное содержание за N дней лишает бойца личного места (он снова спит на двухъярусной койке 1-го уровня) до пополнения казны.
*   **Уровень 3: Оружейная (50 000g).** Вместимость 50 человек. Появляется клановый кузнец (дешевый ремонт) и склад расходников. Лидер крафтит и выкладывает расходку по честной цене (-50% от рынка или х2 выход материала). КЛ и 5 Офицеров получают отдельные палатки.
*   **Уровень 4: Полевой Лагерь (100 000g).** Переносится за город (удобно для фарма). Вместимость 65 бойцов, 8 Офицеров. У всех бойцов личные палатки. Появляется бафф **«Боевое братство»**: +5% к HP, +5% к Урону, -10% ко времени перевязки ран.
    *   *PvP-зоны:* боевые баффы клана (+5%..+10% HP/урона на уровнях 4–5) **отключаются в PvP-зонах** (открытый мир между городами, зоны караванов, арены, осады). Это защищает боевое плато 55–64 ур.: клановый буст не превращает дуэль в избиение. В PvE (данжи, боссы, фарм) баффы работают в полную силу.
*   **Уровень 5: Знатный Род (Поселение).** Клан превращается в родовое гнездо. Строится в строго определенных точках карты. **Каждый 5-й клан обязан отвоевать место** под поселение (PvP/PvE). Бафф **«Узы крови»**: +7.5% к HP, +10% к длительности бафов, +10% к урону в группе с соклановцами. В поселении работают Кузнец, Зачарователь, Магазин. Лидер формирует локальную медиану цен на скупку ресурсов.
    *   *PvP-зоны:* «Узы крови» (и любые другие боевые баффы клана) **не действуют в PvP-зонах** — только в PvE. Вне PvP-зон бонус урона в группе с соклановцами не применяется.

### 4.1. Источники пополнения казны клана (Treasury Faucets)
Финансовый цикл второго контура замыкается следующими источниками (вывод золота из казны на руки игроку или альту невозможен — казна только тратит на содержание Родового гнезда и оптовые закупки):
- **Прямые добровольные взносы** золота от участников клана в казну (односторонний канал: внести золото в казну можно, вывести из казны на руки игроку или альту — нельзя).
- **Автоматический клановый налог** (настраиваемый лидером 0–15%) с золота, добытого соклановцами за выполнение контрактов Гильдии приключенцев и убийство мировых/инстансовых боссов.
- **Прибыль от продажи** скрафченных в мастерских Родового гнезда расходников, стрел и экипировки на аукционе или через торговые караваны — выручка с таких лотов поступает напрямую на счёт казны клана.

---

## English

### Philosophy: Rags to Riches and The Price of a Bed
The world is harsh, and the system shows no mercy. The hero's journey begins not with triumph, but with betrayal by the system. Housing and clans are not just cosmetics; they are the primary "Gold Sink" and motivation for uniting.

### 1. Narrative Start: Unified "Wanderer" Start (Not the Slums)
A newcomer **does not start** in the Slums. Everyone begins the same way — as peasant recruits in baseline clothing per the roster, so a dressed recruit walks freely past the city guards (see the unified check sequence below).

The native tutorial with Vargus (formation, `W` step on name, dodge rolls, wooden-sword sparring to 30% HP in "Classic", the duel with the instructor, 3–5 levels and SP), the campfire and the Sphere of Forgetting run, and Vargus's death are described in `06_WORLD/tutorial_narrative.md`.

**The Slums as a closed debt zone (the "Orphanage" rule):** The Slums trigger as a punishment, not a starting point. If a player rented a city room, went offline/real-life and failed to renew the rent (the timer runs in real time), they wake up in the street in rags and must earn 3 gold on rats to buy clothes and return to the city.

### 2. Unified Guard Check at the Entrance ("Clothes Before Reputation")
1.  **Slums Mode:** While the character wears the Slums' rags and has no money, the guards within the entrance radius turn them back into the closed Slums zone, until they earn enough for proper clothing (the Vargus cycle for 3 gold).
2.  **Outer World:** Once the character is dressed and has entered the main world, the **reputation check** works at the city gates (Outcasts −1..−19 are not let into the capitals).

### 3. Housing & Rent Mechanics (The Rent Gold Sink)
There is no free rest in the game. Sleeping restores HP/MP and removes fatigue debuffs, but it comes at a cost.
*   **Slum Shelter:** Cheap, but carries a chance to wake up with "Robbed" or "Sickness" debuffs.
*   **City Room Rental:** Costs 1000g per week. Grants the "Well-Rested" buff (+5% stamina regeneration).
*   **The "Orphanage" Rule:** If a player fails to pay rent on time (the timer runs in real time), their respawn point is forcibly moved to the Slums. They wake up with an "Exhaustion" debuff and must fight their way back to the city.
*   **Home Ownership:** At high levels, players can buy a room permanently, eliminating the weekly fee.

### 3.1. Multiple Properties & Physical Presence
In the world of Project Nightmares, there are no magic portals to a "personal instanced house". Housing consists of physical rooms in real cities across the world.

*   **Player Agency:** A player can rent spaces in multiple locations simultaneously. For example, a comfortable room in the Capital (with buffs and safety) and a cheap "cot for a cap of dry bread" in a border village near a farming spot.
*   **Economic Purpose (Gold Sink):** Maintaining multiple properties requires regular rent payments. This creates a powerful, continuous gold outflow from the economy, helping to control inflation.
*   **Logistics:** To access items in a chest in a distant apartment, the player must physically travel there. This creates organic travel routes across the world and prevents players from "locking themselves" in one safe location forever. We don't pat the player on the head: comfort costs money, and a true survivor will always choose risk and frugality.

### 4. Clan System: From a Cot to a Noble House
Joining a player clan is promoted through **concrete, practical benefits**. Creating a clan costs **5,000 gold**.

*   **Level 1: Squad (5,000g).** Barracks for 15 people. The Clan Leader (CL) gets a separate cot, others sleep on noisy bunk beds. Wake up with 95% HP, no buffs. Shared clan vault available.
*   **Level 2: Company (20,000g).** Expands to 50 people. Each fighter gets a **personal bed** and a **personal chest** (equivalent to a paid tavern room, but free and without weekly rent).
    *   *Upkeep instead of a free cot:* the Level 2 bed is **not free** — a daily upkeep per resident is deducted from the **clan treasury** (a fixed headcount rate). A clan with an empty treasury cannot keep "dead souls": unpaid upkeep for N days strips the fighter of their personal bed (back to the Level 1 bunk bed) until the treasury is refilled.
*   **Level 3: Armory (50,000g).** Capacity 50 people. A clan blacksmith appears (cheap repairs) and a consumable warehouse. The leader crafts and stocks consumables at a fair price (-50% market rate or x2 material yield). CL and 5 Officers get separate tents.
*   **Level 4: Field Camp (100,000g).** Relocates outside the city (convenient for farming). Capacity 65 fighters, 8 Officers. All fighters get personal tents. Grants the **"Brotherhood in Arms"** buff: +5% HP, +5% Damage, -10% bandaging time.
    *   *PvP zones:* clan combat buffs (+5%..+10% HP/damage at levels 4–5) are **disabled in PvP zones** (open world between cities, caravan zones, arenas, sieges). This protects the 55–64 combat plateau: a clan boost must not turn a duel into a stomp. In PvE (dungeons, bosses, farming) the buffs work at full strength.
*   **Level 5: Noble House (Settlement).** The clan becomes a noble lineage. Built in strictly defined map locations. **Every 5th clan must conquer a spot** for their settlement (PvP/PvE). Buff: **"Blood Ties"**: +7.5% HP, +10% buff duration, +10% damage in a group with clanmates. The settlement features a Blacksmith, Enchanter, and Shop. The Leader sets local median prices for resource purchasing.
    *   *PvP zones:* "Blood Ties" (and any other clan combat buffs) **do not apply in PvP zones** — only in PvE. Outside PvP zones the clan-group damage bonus is not applied.

### 4.1. Clan Treasury Faucets
The financial cycle of the second contour is closed by the following sources (gold cannot be withdrawn from the treasury to a player or an alt — the treasury only spends on Noble House upkeep and wholesale purchases):
- **Direct voluntary donations** of gold from clan members into the treasury (a one-way channel: gold can be contributed to the treasury, but cannot be withdrawn from the treasury to a player or an alt).
- **Automatic clan tax** (configurable by the leader, 0–15%) on gold earned by clanmates for completing Adventurers' Guild contracts and killing world/instance bosses.
- **Profit from sales** of consumables, arrows, and gear crafted in the Noble House workshops, sold on the auction house or via trade caravans — the proceeds from such listings go directly to the clan treasury account.
