# Система Воздушного Транзита и Баллистики (Aerial Transit & Ballistics)

В "Project Nightmares" быстрое перемещение между городами — это платная сеть пассажирских повозок (мгновенный телепорт персонажа от вокзала до вокзала за фиксированную плату). Физика гравитации, аэродинамика и лимит полётного веса (50 единиц) действуют для планерных вышек при десантировании в открытый мир. Система разделена на классы брони, зоны высадки и лимиты веса.

### 1. Физика падения: Классы Брони и Гравитация
Способность игрока пережить прыжок с вышки напрямую зависит от его экипировки.
*   **Тяжелая броня (Латы/Плате):** Персонажи в тяжёлой броне **не могут пользоваться планерными вышками вообще** — для перемещения между городами они используют повозки. Прыжок с вышки в дикую местность для латника гарантированно смертелен ("Splat").
*   **Средняя броня (Кольчуга с элементами пластин):** Компромиссный вариант. Планер раскрывается, но инерция высокая. Радиус случайного разброса (scatter) при приземлении увеличен, а окно уязвимости после посадки дольше.
*   **Легкая броня (Ткань/Кожа):** Полноценный контроль планера. Минимальный разброс при приземлении, быстрое восстановление после посадки.

### 2. Зонирование и Точки Высадки (Drop Zones)
При входе на вышку игрок открывает тактическую карту мира.
*   **Внутри городов планеров и вышек нет** (запрещено правилами безопасности города из-за риска разрушений при посадке).
*   **Между городами** перемещение идёт на **пассажирских повозках** — классическое мгновенное платное перемещение персонажа между городами (телепорт от вокзала до вокзала за фиксированную плату). Повозка перевозит самого персонажа; никаких правил про сброс вещей в ящик/склад при посадке и никаких ограничений на личный рюкзак игрока у пассажирской повозки нет.
*   **Вышки воздушного транзита** расположены в открытом мире и на подступах к городам — они используются для вылета на планере в фарм-зоны (с небольшим рандомом точки приземления).
*   **Город-Дикая местность (Wilderness Scatter):** Игрок выбирает не конкретную точку (X,Y), а **Зону (Hex/Region)**. Приземление происходит **рандомно** в пределах этой зоны. Игрок должен быть готов к тому, что он приземлится в болоте, на дереве или в 300 метрах от нужной пещеры.
*   **Запретные Зоны (Boss / Nightmare Rifts):** Зоны обитания Эндгейм-боссов и элитных угроз имеют статус "No-Fly Zone".
    *   *Обоснование:* Мощные магические турбулентности, миазмы или восходящие потоки тепла от логов боссов просто разрывают планеры.
    *   *Геймплейный смысл:* Чтобы добраться до босса, игроки должны десантироваться на безопасном расстоянии и **идти пешком**, изучая местность и расставляя ловушки/баффы. Это сохраняет темп и напряжение.

### 3. Лимит Грузоподъемности (Aerodynamic Encumbrance)
Вес инвентаря + вес экипировки = **Полетный Груз (Flight Weight)**.
*   **Оптимальный порог (до 50 единиц):** Игрок летит по заданной траектории.
*   **Перегруз (свыше 50 единиц):** Аэродинамика падает. Игрок начинает терять высоту. Чем больше перегруз, тем выше шанс **недолететь** до выбранной зоны и рухнуть в соседней, более опасной локации (или разбиться, если перегруз критический).

### 4. Синергия с Экономикой и Социалкой
Эта система создает мощный экономический драйвер:
*   **Проблема:** Игрок в легкой броне убил элитного моба, собрал 80 единиц тяжелого скрапа (руды/деталей). Он перегружен и не может улететь обратно в город через вышку.
*   **Решение (Meaningful Friction):** Игрок вынужден либо:
    1. Идти пешком, рискуя быть убитым ПК-шниками ради его лута.
    2. Закопать/спрятать часть лута в тайник и вернуться за ним позже.
    3. Дойти до ближайшего городского вокзала (платная повозка) или попросить друзей с вьючными животными, чтобы безопасно вывезти ресурсы.
*   **Личная логистика не создаёт трения:** перемещение собственных вещей между городами (вокзал, вьючная лошадь, помощь друзей) не создаёт экономического трения — оно живёт во втором контуре (оптовые закупки казной клана и клановые караваны).
*   **Клановые караваны и второй экономический контур (Родовое гнездо):** караваны не связаны с личным рюкзаком игрока — это логистика второго экономического контура (казны клана). Лидер клана через интерфейс Родового гнезда закупает оптовые партии ресурсов в городах исключительно за счёт казны клана — для крафта и обязательного содержания самого гнезда (стрел, расходников и регулярной починки оборудования). Цены и объём доступных оптовых партий в городах формируются от реального предложения: сколько скрапметалла на переплавку, руды и сырья сдали городским вендорам новички и игроки. Если в городе не продавали скрап и ресурсы — Родовое гнездо физически испытывает дефицит и не может закупать сырьё. Закупленная партия доставляется в Родовое гнездо физическим клановым караваном по открытому миру (с риском перехвата в PvP-зоне). Массовые торговые караваны (перевозка тяжёлых грузов между городами) доступны **исключительно лидерам кланов** и запускаются через закупку в интерфейсе **Родового гнезда** (с наймом охраны и предоплатой, см. `04_ECONOMY/caravans.md`). Обычный игрок не может «отправить караван» — только попросить КЛ или наняться в охрану.
*   *Итог:* Система перемещения напрямую стимулирует социальное взаимодействие и создает органический PvPvE-контент на дорогах.

### 5. Механика Переноса Базы: Аренда Лошади и Сундука (Chest Relocation)
В мире Project Nightmares не существует "магических сундуков", доступных бесплатно в каждом городе. Личное хранилище — это физический объект.

*   **Проблема:** Игрок хочет перенести свою основную базу лута и крафта в новый, более выгодный регион для фарма.
*   **Решение:** Игрок должен арендовать специальную вьючную лошадь с закрепленным на ней сундуком у конюха.
*   **Ограничения и Риски (Meaningful Friction):**
    1.  **Стоимость:** Аренда стоит значительных денег (Gold Sink), зависящих от расстояния между городами.
    2.  **Скорость:** Лошадь с груженым сундуком движется медленно, по скорости пешехода.
    3.  **Уязвимость:** Игрок, ведущий такую лошадь, не может использовать планер или быстро сбежать. Он становится приоритетной и легкой мишенью для ПК-шников или бандитов на дорогах.
*   **Синергия с социалкой:** Чтобы безопасно перевезти сундук через опасные Дикие Земли, игрок вынужден либо объединяться с соклановцами для эскорта, либо нанимать охрану (см. систему Клановых Караванов). Это превращает рутинный "переезд" в полноценное микро-приключение.

---

# Aerial Traversal & Ballistics

In "Project Nightmares", fast travel between cities is a paid passenger-wagon network (instant character teleport from station to station for a fixed fee). The physics of gravity, aerodynamics, and the flight-weight limit (50 units) apply to glider towers when dropping into the open world. The system is divided into armor classes, drop zones, and weight limits.

### 1. Fall Physics: Armor Classes & Gravity
A player's ability to survive a jump from a tower depends entirely on their equipment.
*   **Heavy Armor (Plate):** Characters in heavy armor **cannot use glider towers at all** — for travel between cities they use wagons. A tower jump into the wilderness for a plate-clad player is guaranteed fatal ("Splat").
*   **Medium Armor (Chainmail with plate elements):** A compromise. The glider deploys, but inertia is high. The random scatter radius upon landing is increased, and the landing recovery vulnerability window is longer.
*   **Light Armor (Cloth/Leather):** Full glider control. Minimal landing scatter, fast landing recovery.

### 2. Zoning & Drop Zones
When entering a tower, the player opens the tactical world map.
*   **No gliders or towers inside cities** (forbidden by city safety rules due to the risk of destruction on landing).
*   **Between cities** travel happens on **passenger wagons** — a classic instant paid character transfer between cities (teleport from station to station for a fixed fee). The wagon carries the character; there are no rules about dumping items into a crate/warehouse on boarding and no restrictions on the player's personal backpack.
*   **Air transit towers** are located in the open world and on the approaches to cities — they are used to launch a glider into farming zones (with a small randomization of the landing point).
*   **City-to-Wilderness (Wilderness Scatter):** The player selects a Zone (Hex/Region) instead of a specific X,Y coordinate. Landing is randomized within that zone. The player must be prepared to land in a swamp, a tree, or 300 meters away from the target cave.
*   **Boss / Nightmare Rifts (No-Fly Zones):** Endgame boss zones and elite threats have a "No-Fly Zone" status.
    *   *Lore Justification:* Powerful magical turbulence, miasmas, or thermal updrafts from boss lairs simply tear gliders apart.
    *   *Gameplay Purpose:* To reach a boss, players must drop at a safe distance and trek on foot, scouting the terrain and pre-buffing. This preserves pacing and tension.

### 3. Aerodynamic Encumbrance
Inventory Weight + Equipment Weight = **Flight Weight**.
*   **Optimal Threshold (under 50 units):** The player flies on the intended trajectory.
*   **Overweight (over 50 units):** Aerodynamics drop. The player begins to lose altitude. The higher the overweight, the higher the chance of falling short into an adjacent, more dangerous zone (or dying if critically overloaded).

### 4. Synergy with Economy & Social Systems
This system creates a powerful economic driver:
*   **Problem:** A player in light armor kills an elite mob and loots 80 units of heavy scrap (ore/parts). They are overloaded and cannot fly back to the city via a tower.
*   **Solution (Meaningful Friction):** The player is forced to either:
    1. Walk on foot, risking being killed by PKers for their loot.
    2. Bury/stash part of the loot in a cache and return for it later.
    3. Reach the nearest city station (paid wagon) or ask friends with pack animals to safely transport the resources.
*   **Personal logistics create no friction:** moving one's own belongings between cities (station, pack horse, friends' help) creates no economic friction — it lives in the second contour (clan-treasury wholesale purchases and clan caravans).
*   **Clan Caravans & the Second Economic Contour (Noble House):** caravans are not tied to the player's personal backpack — this is the logistics of the second economic contour (the clan treasury). The clan leader, through the Noble House (Родовое гнездо) interface, buys wholesale batches of resources in cities strictly at the expense of the clan treasury — for crafting and the mandatory upkeep of the house itself (arrows, consumables, and regular equipment repairs). The prices and available volume of wholesale batches in cities are formed from real supply: how much scrap metal for smelting, ore and raw materials newbies and players actually sold to city vendors. If no scrap and resources were sold in a city, the Noble House physically experiences a shortage and cannot purchase raw materials. The purchased batch is delivered to the Noble House by a physical clan caravan across the open world (with the risk of interception in a PvP zone). Mass trade caravans (heavy inter-city hauling) are available **exclusively to clan leaders** and are launched via a purchase in the **Noble House (Родовое гнездо)** interface (with hired guards and pre-payment, see `04_ECONOMY/caravans.md`). A regular player cannot "send a caravan" — only ask their CL or sign up as a guard.
*   *Result:* The traversal system directly stimulates social interaction and creates organic PvPvE content on the roads.

### 5. Base Relocation Mechanics: Horse & Chest Rental
In the world of Project Nightmares, there are no "magic chests" available for free in every city. Personal storage is a physical object.

*   **Problem:** A player wants to move their main loot and crafting base to a new, more profitable farming region.
*   **Solution:** The player must rent a special pack horse with an attached chest from a stablemaster.
*   **Limitations & Risks (Meaningful Friction):**
    1.  **Cost:** Rental costs a significant amount of gold (Gold Sink), scaling with the distance between cities.
    2.  **Speed:** A horse carrying a loaded chest moves slowly, at walking pace.
    3.  **Vulnerability:** A player leading such a horse cannot use a glider or flee quickly. They become a priority and easy target for PKers or bandits on the roads.
*   **Synergy with Social Systems:** To safely transport a chest across dangerous Wilds, the player is forced to either group up with clanmates for an escort or hire guards (see Clan Caravan system). This turns a routine "relocation" into a full-fledged micro-adventure.
