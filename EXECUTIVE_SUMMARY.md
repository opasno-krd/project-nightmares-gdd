# Project Nightmares: Executive Summary (Системная выжимка)

## Паспорт проекта / Project Scope

**Жанр и референсы / Genre & References:** Hardcore Isometric MMORPG / Tactical Action-RPG (*Albion Online × No Rest for the Wicked × Lineage 2*).

**Масштаб и сетевая модель / Scale & Network Model:** единый шард открытого мира, городов и экономики (целевой CCU: 2 000–3 000 игроков) + выделенные инстанс-серверы с повышенным тикрейтом (30–60 Гц) для боссов и Разломов кошмаров — гарантия точных таймингов кувырков, i-frames и локализации ударов.

**Платформа и стек / Platform & Stack:** PC (Windows), клиент на Unreal Engine 5 + гибридный бэкенд (C++/Go под мир и экономику + UE5 Dedicated Instances).

**Питч (High Concept) / Pitch:** мрачная изометрическая MMORPG с элементами психологического хоррора, где выбор класса определяется экономикой, боевая математика строится на физике брони и таймингах без «пианино» скиллов, а защита от RMT вшита в саму архитектуру торговли.

---

Этот документ — концентрированная выжимка ключевых решений GDD для лидов, продюсеров и технических дизайнеров. Показывает, как экономика, боевая математика, прогрессия и социальные механики связаны в единую саморегулирующуюся систему без искусственных запретов.

## Русский

### 1. Сводная кривая прогрессии (1–65 уровни, пул 76 SP)

Прогрессия построена вокруг экономического выбора пути на старте, жёсткого кризиса ресурсов на 30-м уровне и боевого плато на 55–64 уровнях (чтобы разница в 1–2 уровня не превращала эндгейм-PvP в избиение). Формула пула: `7 + 64 + 2 + 3 = 76 SP` (7 на старте + 64 за уровни 2–65 + 2 за 1-е восхождение на 30 ур. + 3 за 2-е восхождение на 60 ур.).

- **Уровни 1–19 (Деревенская песочница):** единый старт «Странником» без выбора класса в меню. После туториала (3–5 ур., награда за учебку) герой получает в родной деревне ржавый некомплектный нагрудник деда (−20% физ. урона, −10% скорости) и сам определяет свой путь: уже в деревне он может продать его в сельпо за 5000g и оплатить базовое обучение магии/книги в деревенской Гильдии Магов, либо разобрать на чертёж и перековать в сталь. На 20-м уровне при выходе в большой город открывается доступ к высшим кругам Гильдии Магов; срабатывает мягкий потолок наград.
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

- **Схема потоков золота (Faucets → Sinks):**

  ```
  [ИСТОЧНИКИ (Faucets)]
    Контракты Гильдии приключенцев ──┐
    Сбыт скрапа и трофеев вендорам ──┤
    Награды боссов (дроп + золото) ──┤
    Стартовая продажа дедовского нагрудника в сельпо (одноразовый капитал: нагрудник получен на 3–5 ур. в деревне, продаётся там же в сельпо за 5000g на базовое обучение магии/книги; на 20-м ур. в городе открывает высшие круги Гильдии Магов) ─┘
                │
                ▼
        [ОБОРОТ ЗОЛОТА МЕЖДУ ИГРОКАМИ]
        Прямой P2P-трейд и почта — только в пределах суточного капа Уз (150g / 400g / 650g / 900g…).
        Аукцион — комиссия строго 5–15% (выше медианы на 250% → налог 90% или блок лота).
        Золото привязано к персонажу: нельзя в Общий сундук аккаунта, нельзя выбросить на землю.
                │
                ▼
  [ВЫВОД ЗОЛОТА (Sinks)]
    Еженедельная аренда жилья — 1000g/нед (просрочка в реальном времени → Трущобы).
    Налог на клановые койки — содержание из казны клана за каждого жильца (клан 2-го уровня).
    Вступление в Гильдию Магов — 5000g (стартовый капитал с продажи нагрудника).
    Поэтапная перековка ржавого железа в сталь + ремонт у кланового кузнеца.
    Устаревающие по уровню зелья (формулы с max(0, …) обнуляют тики к 30+ уровню).
    Сгорающие при удалении книги (SP остаётся в свободном пуле, книга уничтожается).
    Комиссия аукциона — строго 5–15% (массовый трансфер золота математически убыточен).
  ```

- **Узы (Bonds):** лимит передачи золота и ценностей между игроками привязан к таймеру совместной игры в группе, делая продажу валюты «с нуля» экономически невозможной.
- **Суточный кап Уз (дневной, а не «за сделку»):** все пороги передачи золота (150g / 400g / 650g / 900g и далее) — это **дневной кап на пару игроков**, счётчик пары сбрасывается раз в сутки. **Золото привязано к персонажу:** его нельзя положить в Общий сундук аккаунта и нельзя выбросить на землю (закрывает перелив через релог в укромном месте). Любая вещь, положенная в Общий сундук аккаунта, получает **Account Bound** — её нельзя продать ни на аукционе, ни в P2P (только носить твинками или разобрать на скрап).
- **Правило 24 часов и Ваучеры:** выбитая целая экипировка свободна для P2P-трейда и аукциона первые 24 часа. После этого она получает частичную привязку (жёлтый замок) и выставляется на 7-дневный аукцион только при наличии Ваучера продажи (выдаётся высокоуровневому игроку за помощь в убийстве босса новичку не более чем на 5 уровней ниже босса). После P2P-передачи вещь намертво привязывается к аккаунту (Account Bound).
- **Анти-буст на боссах:** вход в инстанс босса персонажем более чем на 5 уровней ниже босса запускает превентивный ваншот в кат-сцене без возможности воскрешения.
- **Фарм элиток и лайков:** моб мутирует в Элиту только при непустом инвентаре у погибшего и не более 1 раза на спавн; после смерти дебафф «Пережитый ужас» на 15 минут блокирует повторную мутацию. Лайки после данжа капаются на **+3 репутации в день**, повторный лайк от того же игрока — не чаще раза в 7 дней. Смерть накладывает дебафф «Пережитый ужас» на 15 минут.
- **Устаревающие расходники:** формулы зелий (например, `(30 − Уровень) / 2.5`) делают дешёвые банки неэффективными к мид-гейму, создавая постоянный Gold Sink. Глубина пояса ограничена 2 зельями каждого типа. Смерть накладывает дебафф «Пережитый ужас» на 15 минут.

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
- **Пассажирские повозки:** междугородняя повозка — это классическое платное перемещение персонажа между городами (телепорт от вокзала до вокзала за фиксированную плату), без сброса груза в склад при посадке и без ограничений на личный рюкзак. **Клановая казна и караваны (второй экономический контур):** казна полностью изолирована от выдачи золота игрокам/альтам и не может выдать золото персонажу напрямую (исключает слив на альтов и RMT через казну). Средства казны тратятся только на содержание Родового гнезда (стрелы, расходники, починка оборудования) и на оптовую закупку сырья (скрапметалл на переплавку и ресурсы, сданные новичками вендорам в городах) с доставкой клановым караваном по открытому миру (с риском перехвата в PvP-зоне). **Массовые торговые караваны** доступны **исключительно лидерам кланов** и запускаются через закупку в интерфейсе **Родового гнезда** (с наймом охраны и предоплатой).
- **Репутация и самооборона:** агрессор всегда получает флаг первым, а убийство нападавшего в самообороне даёт +1 к репутации. Серийные убийцы за 3 непровоцированных убийства за 5 минут падают до −20 (Искажённый) с потерей экипировки при смерти.
- **Превращение в Демона на −20:** при падении репутации до **−20** персонаж становится **Демоном** под прямым управлением игрока: `Базовый_урон × 2`, **броня 0** (все процентные срезы и плоская защита отключаются), карта и миникарта выключены, все вокруг — красные враждебные цели, счётчик репутации заморожен на −20. **Таймер 10 минут:** если Демона не убьют, он начинает терять HP (тик каждые 2 сек) и погибает сам. Смерть: выпадает 100% надетого оружия (броня не выпадает — поглощена телом), репутация возвращается на **−19**, перманентная метка **«Искупление»** (стандартная отмывка кармы закрывается навсегда). Выход из формы — только через смерть (в бою или по таймеру), самостоятельная отмена недоступна.
- **Кланы 2-го уровня:** бесплатная койка заменяется содержанием из казны клана за каждого жильца. Боевые баффы клана (+5%..+10% HP/урона на уровнях 4–5) **отключаются в PvP-зонах**, чтобы не ломать боевое плато 55–64 ур.

## English

### 1. Progression Curve (Levels 1–65, 76 SP Pool)

Progression is anchored by an economic class choice at the start, a four-way resource bottleneck at level 30, and a flat combat plateau across levels 55–64 so a 1–2 level gap never turns endgame PvP into a one-sided stomp. Pool formula: `7 + 64 + 2 + 3 = 76 SP` (7 at start + 64 for levels 2–65 + 2 for 1st Ascension at Lv. 30 + 3 for 2nd Ascension at Lv. 60).

- **Levels 1–19 (Village Sandbox):** Everyone starts identically as a Wanderer with no menu class selection. After the tutorial (levels 3–5, the training reward) the hero receives in their native village a rusty, incomplete grandfather's chestplate (−20% physical damage taken, −10% speed) and chooses their path: already in the village they can sell it at the general store for 5000g and pay for basic magic training/books in the village Mage Guild, or dismantle it into a blueprint and reforge it into steel. At level 20, upon entering the big city, access to the higher circles of the Mage Guild opens; a soft reward ceiling triggers.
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

- **Gold Flow Diagram (Faucets → Sinks):**

  ```
  [SOURCES (Faucets)]
    Adventurers' Guild contracts ──┐
    Selling scrap and trophies to vendors ──┤
    Boss rewards (drops + gold) ──┤
    One-time sale of the grandfather's chestplate at the village store (starting capital: the chestplate is received at lvl 3–5 in the village and can already be sold there at the general store for 5000g for basic magic training/books in the village; at lvl 20 in the city it opens the higher circles of the Mage Guild) ─┘
                │
                ▼
        [PLAYER-TO-PLAYER GOLD CIRCULATION]
        Direct P2P trade and mail — only within the daily Bonds cap (150g / 400g / 650g / 900g…).
        Auction — fee strictly 5–15% (listings 250% above the 6-hour median → 90% tax or block).
        Gold is character-bound: cannot go into the account Shared Vault, cannot be dropped on the ground.
                │
                ▼
  [GOLD SINKS]
    Weekly housing rent — 1000g/week (real-time default → eviction into the Slums).
    Clan cot upkeep — treasury deduction per resident (clan level 2).
    Mage Guild entry — 5000g (starting capital from the chestplate sale).
    Multi-stage reforging of rusted iron into steel + repairs at the clan blacksmith.
    Level-obsoleting potions (max(0, …) formulas zero out ticks at level 30+).
    Books destroyed on removal (SP stays in the free pool, the book is gone).
    Auction house fee — strictly 5–15% (mass gold transfer is mathematically unprofitable).
  ```

- **Bonds:** Gold and item transfer caps scale with shared party playtime, making fresh-account currency selling economically unviable.
- **Daily Bonds cap (per day, not "per trade"):** all gold-transfer thresholds (150g / 400g / 650g / 900g and beyond) are a **daily cap per player pair**, the pair counter resets once a day. **Gold is character-bound:** it cannot be placed into the account Shared Vault and cannot be dropped on the ground (closes relog-overflow in a secluded spot). Any item placed into the account Shared Vault receives **Account Bound** — it cannot be sold on the auction house or in P2P (only worn by alts or dismantled for scrap).
- **Boss Anti-Boost:** Entering a boss instance more than 5 levels below the boss triggers a preemptive cutscene one-shot with no resurrection.
- **Elite Farming & Likes:** a mob mutates into an Elite only if the slain player had a non-empty inventory, and at most once per spawn; after death the "Lingering Dread" debuff blocks a repeated mutation for 15 minutes. Dungeon likes are capped at **+3 reputation per day**, and a repeat like from the same player is allowed no more often than once every 7 days.
- **Obsolete Consumables:** Scaling potion formulas (e.g., `(30 − Level) / 2.5`) naturally phase out cheap potions by mid-game, creating a steady gold sink. Belt depth is capped at 2 potions per type. Death applies the "Lingering Dread" debuff for 15 minutes.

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
- **Passenger Wagons:** the intercity wagon is a classic paid character teleport between cities (station-to-station for a fixed fee), with no cargo dump into a warehouse on boarding and no restrictions on the personal backpack. **Clan Treasury & Caravans (second economic contour):** the treasury is fully isolated from issuing gold to players/alts and cannot pay gold directly to a character (this excludes draining funds to alts and RMT through the treasury). Treasury funds are spent only on the upkeep of the Noble House (arrows, consumables, equipment repairs) and on wholesale purchase of raw materials (scrap metal for smelting and resources sold by newcomers to city vendors), delivered by a clan caravan across the open world (with the risk of interception in a PvP zone). **Mass trade caravans** are available **exclusively to clan leaders** and are launched via a purchase in the **Noble House (Родовое гнездо)** interface (with hired guards and pre-payment).
- **Reputation & Self-Defense:** Aggressors always flag first, while killing an attacker in self-defense grants +1 reputation. Three unprovoked kills within 5 minutes drop reputation to −20 (Distorted), causing full gear loss on death.
- **Demon Transformation at −20:** when reputation falls to **−20**, the character becomes a **Demon** under direct player control: `Base_Damage × 2`, **armor 0** (all percentage cuts and flat defense are disabled), world map and minimap are off, everything around is a red hostile target, the reputation counter is frozen at −20. **10-minute timer:** if the Demon is not killed, it begins losing HP (tick every 2 sec) and dies on its own. On death: 100% of equipped weapons drop (armor does not — it was absorbed by the body on transformation), reputation returns to **−19**, and the character gains the permanent **"Expiation"** mark (standard karma washing is closed forever). Exiting the form is only possible through death (in combat or by the timer); self-cancel is unavailable.
- **Level-2 Clans:** the free cot is replaced by upkeep from the clan treasury per resident. Clan combat buffs (+5%..+10% HP/damage at levels 4–5) are **disabled in PvP zones** so the 55–64 combat plateau stays intact.
