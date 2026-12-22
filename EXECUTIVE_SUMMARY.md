# Project Nightmares: Executive Summary (Системная выжимка)

Этот документ — концентрированная выжимка ключевых решений GDD для лидов, продюсеров и технических дизайнеров. Показывает, как экономика, боевая математика, прогрессия и социальные механики связаны в единую саморегулирующуюся систему без искусственных запретов.

## Русский

### 1. Сводная кривая прогрессии (1–65 уровни, пул 76 SP)

Прогрессия построена вокруг экономического выбора пути на старте, жёсткого кризиса ресурсов на 30-м уровне и боевого плато на 55–64 уровнях (чтобы разница в 1–2 уровня не превращала эндгейм-PvP в избиение).

- **Уровни 1–19 (Деревенская песочница):** единый старт «Странником» без выбора класса в меню. После туториала герой получает ржавый некомплектный нагрудник деда (−20% физ. урона, −10% скорости) и сам определяет свой путь: продаёт его в деревенском сельпо за стартовый капитал на вступление в Гильдию Магов (5000g) или разбирает на чертёж и перековывает в сталь. На 20-м уровне срабатывает мягкий потолок наград.
- **Уровень 20 (Путёвка в Город):** квест от Старосты с фиксированной наградой и рекомендацией в городское отделение Гильдии приключенцев.
- **Уровни 20–29 (Рутина наёмника):** типовые контракты Гильдии, знакомство с городской арендой жилья и базовыми книгами навыков.
- **Уровень 30 (Первое восхождение и «кризис четырёх расходов»):** испытание Гильдии открывает +2 слота книг (Живот и Ноги; всего 5 слотов) и запускает одновременный дефицит золота и SP на 4 статьи:
  1. Дорогие запрещённые книги 30+ уровня (покупаются только у странствующих торговцев в открытой PvP-зоне).
  2. Еженедельная аренда жилья (1000g/нед; просрочка в реальном времени выселяет в закрытые Трущобы).
  3. Перековка ржавого железа в качественную сталь.
  4. Боевые расходники и алхимия.
- **Уровень 55 (Выход на боевое плато):** открывается 6-й финальный слот книги (Голова). С 55 по 64 уровень базовый потенциал персонажей выровнен — исход боя решают билд, руки и тактика.
- **Уровень 60 (Второе восхождение):** в UI открывается 7-й универсальный слот «Реликвия» («морковка» для эндгейма).
- **Уровень 65 (Кап и Реликвии):** возможность экипировать добытую Реликвию (меняющую механики класса) и доступ к пресетам билдов. Удаление любой книги из слота безвозвратно уничтожает саму книгу, но сохраняет SP в свободном пуле.

#### Таблица вех прогрессии

| Уровень | Этап | Слоты книг | Ключевая механика |
| :--- | :--- | :--- | :--- |
| 1–19 | Деревенская песочница | 3 (Левая рука, Правая рука, Грудь) | Единый старт «Странник», дедовский нагрудник, мягкий потолок наград на 20 |
| 20 | Путёвка от Старосты | 3 | Квест с фиксированной наградой, рекомендация в Город |
| 20–29 | Рутина наёмника в Городе | 3 | Контракты Гильдии, аренда жилья, базовые книги |
| 30 | Первое восхождение | 5 (+Живот, +Ноги) | Кризис четырёх расходов (книги 30+, аренда 1000g/нед, перековка, расходники) |
| 55 | Боевое плато | 6 (+Голова) | Финальная книга для доводки билда; плато силы 55–64 |
| 60 | Второе восхождение | 7 (слот «Реликвия») | Слот открывается в UI как цель («морковка») |
| 65 | Кап и Реликвии | 7 (экипировка Реликвии) | Пресеты билдов, предмет-реликвия в слот |

### 2. Экономика и защита от RMT

- **Узы (Bonds):** лимит передачи золота и ценностей между игроками привязан к таймеру совместной игры в группе, делая продажу валюты «с нуля» экономически невозможной.
- **Правило 24 часов и Ваучеры:** выбитая целая экипировка свободна для P2P-трейда и аукциона первые 24 часа. После этого она получает частичную привязку (жёлтый замок) и выставляется на 7-дневный аукцион только при наличии Ваучера продажи (выдаётся высокоуровневому игроку за помощь в убийстве босса новичку не более чем на 5 уровней ниже босса). После P2P-передачи вещь намертво привязывается к аккаунту (Account Bound).
- **Анти-буст на боссах:** вход в инстанс босса персонажем более чем на 5 уровней ниже босса запускает превентивный ваншот в кат-сцене без возможности воскрешения.
- **Устаревающие расходники:** формулы зелий (например, `(30 − Уровень) / 2.5`) делают дешёвые банки неэффективными к мид-гейму, создавая постоянный Gold Sink. Глубина пояса ограничена 2 зельями каждого типа.

### 3. Боевая математика и физическая логика

#### Матрица «Оружие vs Броня»

| Тип оружия | Ткань / Роба | Кожа / Средняя | Латы (срез `B`) |
| :--- | :--- | :--- | :--- |
| **Рубящее** | 75% (Крит — 150%/+50%) | 90% | `B × 1.15` (20%→23%, 50%→57.5%) |
| **Колющее** | 100% (штраф к точности) | 85% (диапазон 80–90%) | `B × 1.20` (20%→24%, 50%→60%) |
| **Дробящее** | 115% (+15%), +12.5% к шансу попадания | 70% | `B × 1.075` (20%→21.5%, 50%→53.75%) |

- **Тактические статусы:** Дробящее накапливает Кинетический перегруз (порог = `Сумма_защиты × 10`), на 100% снимающий 80% стамины и сбивающий с ног. Кровотечение останавливается перевязкой на 15 сек, но срывается при кувырке. Яд на оружии тратит заряды только при реальном пробитии плоти в HP (удар в глухие латы не тратит заряд). Некромантия наносит физический урон костей и черепов.
- **Боссы («Классика» vs «Аркада»):** группа голосует перед пулом — «Классика» (фазы, синематики, процентный урон 10–20% макс. HP, повышенный дроп) или «Аркада» (чистый DPS/Defense-чек без фаз).

### 4. Логистика и социальный контроль

- **Честное перемещение:** внутри городов полёты запрещены; между вокзалами ходят повозки. Планерные вышки стоят в дикой природе и высаживают в фарм-зоны со случайным разбросом (латникам вышки недоступны). Перевозка склада между городами требует аренды вьючной лошади и охраны.
- **Репутация и самооборона:** агрессор всегда получает флаг первым, а убийство нападавшего в самообороне даёт +1 к репутации. Серийные убийцы за 3 непровоцированных убийства за 5 минут падают до −20 (Искажённый) с потерей экипировки при смерти.

## English

### 1. Progression Curve (Levels 1–65, 76 SP Pool)

Progression is anchored by an economic class choice at the start, a four-way resource bottleneck at level 30, and a flat combat plateau across levels 55–64 so a 1–2 level gap never turns endgame PvP into a one-sided stomp.

- **Levels 1–19 (Village Sandbox):** Everyone starts identically as a Wanderer with no menu class selection. After the tutorial, the hero receives a rusty, incomplete grandfather's chestplate (−20% physical damage taken, −10% speed) and chooses their path: sell it at the village general store for Mage Guild entry capital (5000g) or dismantle it into a blueprint and reforge it into steel. A soft reward ceiling triggers at level 20.
- **Level 20 (City Recommendation):** A fixed-reward quest from the Village Elder sends the player to the City's Adventurers' Guild branch.
- **Levels 20–29 (Mercenary Routine):** Standard Guild contracts, city rent management, and baseline skill books.
- **Level 30 (First Ascension & Four-Expense Crisis):** The Guild trial unlocks +2 book slots (Stomach and Legs; 5 total) and triggers simultaneous gold and SP pressure across four sinks:
  1. Expensive forbidden 30+ skill books (sold only by wandering traders in open PvP zones).
  2. Weekly housing rent (1000g/week; real-time default evicts the player into the closed Slums).
  3. Reforging rusted iron armor into quality steel.
  4. Combat consumables and alchemy.
- **Level 55 (Combat Plateau):** The 6th and final body book slot (Head) unlocks. From level 55 to 64, baseline character power stays flat — fights are decided by build synergy, execution, and positioning.
- **Level 60 (Second Ascension):** The 7th universal "Relic" slot unlocks in the UI as a visible endgame goal.
- **Level 65 (Level Cap & Relics):** Players can socket an earned Relic (altering core class mechanics) and unlock build presets. Removing any book from a slot permanently destroys the book while keeping allocated SP in the free pool.

#### Progression Milestones Table

| Level | Milestone | Book Slots | Key Mechanic |
| :--- | :--- | :--- | :--- |
| 1–19 | Village Sandbox | 3 (Left Hand, Right Hand, Chest) | Unified "Wanderer" start, grandfather's chestplate, soft reward ceiling at 20 |
| 20 | Elder's Recommendation | 3 | Fixed-reward quest, City referral |
| 20–29 | Mercenary Routine in the City | 3 | Guild contracts, housing rent, baseline books |
| 30 | First Ascension | 5 (+Stomach, +Legs) | Four-expense crisis (30+ books, 1000g/week rent, reforging, consumables) |
| 55 | Combat Plateau | 6 (+Head) | Final book for build tuning; power plateau 55–64 |
| 60 | Second Ascension | 7 ("Relic" slot) | Slot unlocks in UI as a goal ("carrot") |
| 65 | Level Cap & Relics | 7 (equip Relic) | Build presets, Relic item in slot |

### 2. Economy & Anti-RMT Design

- **Bonds:** Gold and item transfer caps scale with shared party playtime, making fresh-account currency selling economically unviable.
- **24-Hour Rule & Vouchers:** Dropped intact gear is freely tradable via P2P or auction for 24 hours. Afterward, it becomes partially bound (yellow lock) and can only be listed on the 7-day auction with a Sale Voucher (awarded to a high-level player who helps a newcomer within 5 levels of a boss defeat it). Any P2P trade immediately binds the item to the recipient's account permanently.
- **Boss Anti-Boost:** Entering a boss instance more than 5 levels below the boss triggers a preemptive cutscene one-shot with no resurrection.
- **Obsolete Consumables:** Scaling potion formulas (e.g., `(30 − Level) / 2.5`) naturally phase out cheap potions by mid-game, creating a steady gold sink. Belt depth is capped at 2 potions per type.

### 3. Combat Math & Physical Logic

#### Weapon vs. Armor Matrix

| Weapon Type | Cloth / Robe | Leather / Medium | Plate (cut `B`) |
| :--- | :--- | :--- | :--- |
| **Slashing** | 75% (Crit — 150%/+50%) | 90% | `B × 1.15` (20%→23%, 50%→57.5%) |
| **Piercing** | 100% (accuracy penalty) | 85% (range 80–90%) | `B × 1.20` (20%→24%, 50%→60%) |
| **Blunt** | 115% (+15%), +12.5% hit chance | 70% | `B × 1.075` (20%→21.5%, 50%→53.75%) |

- **Tactical Statuses:** Blunt hits build Kinetic Overload (Threshold = `Total_Armor × 10`), draining 80% stamina and knocking the target down at 100%. Bleeding stops for 15 seconds via bandaging, but dodge-rolling rips the bandage off. Weapon poisons consume charges only when penetrating into HP (bouncing off solid plate wastes zero charges). Necromancy deals physical bone and skull damage.
- **Boss Modes ("Classic" vs. "Arcade"):** Parties vote before pulling — "Classic" (phases, cinematics, 10–20% max HP percentage damage, higher drops) or "Arcade" (pure DPS/Defense check without phases).

### 4. Traversal & Social Self-Regulation

- **Grounded Transit:** Flying inside cities is banned; wagons connect city stations. Glider towers sit in the wilderness and drop players into farming zones with random scatter (blocked for plate wearers). Moving storage between cities requires renting a pack horse and hiring escorts.
- **Reputation & Self-Defense:** Aggressors always flag first, while killing an attacker in self-defense grants +1 reputation. Three unprovoked kills within 5 minutes drop reputation to −20 (Distorted), causing full gear loss on death.