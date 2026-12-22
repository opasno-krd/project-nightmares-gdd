# Система Расходников: Искусство Баланса и Риска / Consumables System: Balance & Risk

## Русский

### Философия: Само-балансирующаяся экономика
Мы отказываемся от статичных цифр лечения. Эффективность зелий масштабируется от уровня персонажа. Дешевые зелья естественным образом устаревают, заставляя игрока инвестировать в более дорогие аналоги. Это создает стабильный, предсказуемый отток золота (Gold Sink).

### 1. Зелье Подмастерья (Apprentice Potion) — Стартовый выбор
Идеально для новичков, но быстро становится бесполезным.
*   **Мгновенный хил:** 10% от макс. HP.
*   **Доотхил (DoT):** 5 секунд. Формула одного тика (1 сек): `max(0, (30 - Уровень персонажа) / 2.5)`. На 30+ уровне результат **не уходит в минус** — тик просто становится нулевым (зелье «пустое», сигнал к смене), а не вычитает HP.
*   **Эффект:** На 1-м уровне лечит ~68% HP (вау-эффект). На 30-м уровне лечит только 10% HP (сигнал к смене зелья).

### 2. Зелье Мастера (Master Potion) — Золотой стандарт
Надежное выживание для мид-гейма.
*   **Мгновенный хил:** 15% от макс. HP.
*   **Доотхил (DoT):** 3 секунды (3 тика). Формула одного тика: `(76 - Уровень персонажа) / 4`.
*   **Эффект:** На 1-м уровне лечит ~71% HP. На 65-м уровне лечит ~23% HP. Отличный экстренный хил, но не панацея.

### 3. Слеза Девы (Grand Healing) — Рейдовый эталон
Топовое зелье для сложных боссов и высокого уровня.
*   **Мгновенный хил:** 20% от макс. HP.
*   **Доотхил (DoT):** 2 секунды (2 тика). Формула одного тика: `(100 - Уровень персонажа) / 3`.
*   **Эффект:** На 1-м уровне лечит ~86% HP. На 65-м уровне лечит ~43% HP. Спасает жизнь в критических ситуациях на эндгейме.
*   **Цена (фиксированная):** **3000g** у вендора. Это рейдовый эталон, относительно которого балансируется Фляга Арлекина (см. ниже): Слеза лечит ~43.3% на 65-м уровне, Фляга обязана быть слабее по среднему выходу.

### 4. Фляга Арлекина / Слёзы Мавроди (Harlequin's Flask) — Казино
Уникальное хай-лвл зелье. Это не просто лечение, это ставка на выживание и удачу, которая напрямую влияет на урон игрока.
*   **Мгновенный хил (исключительно instant):** Фляга Арлекина даёт исключительно мгновенное случайное восстановление от **25% до 48%** макс. HP (в среднем ~36.5% HP). Диапазон намеренно **сдвинут ниже эталона «Слезы Девы» (~43.3% на 65-м уровне)**: Фляга — это «казино», а не топ-хил; средний выход слабее рейдового эталона, зато есть шанс на удачный ролл выше него.
*   **Экономико-тактическое обоснование через кап пояса (максимум 2 зелья каждого типа):** хотя по соотношению «процент отхила за 1 золото» Фляга (1500g, ~36.5%) выгоднее для соло-фарма, в хай-энд рейдах (60–65 ур.) решает абсолютный потолок лечения за 2 слота пояса: два гарантированных приёма «Слезы Девы» (3000g) дают 86.6% HP против средних 73% HP у двух «Фляг Арлекина». Поэтому для прогресса в хай-энд рейдах 60–65 ур. выгодна гарантированная «Слеза Девы» за 3000g.
*   **Вторичный эффект: Рулетка Урона (Damage Roulette):**
    *   При использовании зелье накладывает случайный модификатор к итоговому урону персонажа.
    *   *Диапазон:* От **-7%** до **+3%** (шаг 1%). Значение роллится один раз простым рандомом в этих пределах.
    *   *Тактика:* Танкам и хилерам этот модификатор не важен. Но для ДД (DPS) это критично. Игрок должен учитывать, что его урон временно просел или вырос, и адаптировать ротацию.
*   **UI и Нотификация:** При использовании на экране появляется четкая всплывающая подсказка: 
    *   *"Восстановлено [X]% HP. Модификатор урона: [Y]%"* (например, "+2% ATK" или "-5% ATK"). Цвет текста меняется: зеленый для плюса, красный для минуса.
*   **Эффект на 65-м уровне:** 
    *   *Плохой ролл:* ~25% HP (нижняя граница актуального диапазона 25–48%) и -7% к урону. Игрок выжил на минимуме, DPS просел — вайп на таймере босса реален.
    *   *Хороший ролл:* ~48% HP (верхняя граница) и +3% к урону. Лишь незначительно превышает стабильный рейдовый эталон «Слезы Девы» (43.3% на 65-м уровне) — редкая удача, ради неё и пьют Флягу.
*   **Цена (фиксированная):** **1500g** у вендора — ровно половина от «Слезы Девы» (3000g). Правило: Фляга дешевле эталона в 2 раза, лечит в среднем слабее (~36.5% против ~43.3%), но оставляет шанс на ролл выше эталона. Даже максимальный прок Фляги (48%) лишь незначительно превышает эталон, а в среднем рулетка уступает ему, поэтому для прогресса в хай-энд рейдах 60–65 ур. выгодна гарантированная «Слеза Девы» за 3000g. Платишь меньше — получаешь казино, а не гарантию.
	
### 5. Правило Глубины Пояса
Все зелья стакаются до 20 000 единиц. В поясе (быстрый доступ) хранится максимум 2 единицы каждого типа. Когда первая выпивается, вторая мгновенно занимает её место.

---

## English

### Philosophy: Self-Balancing Economy
We reject static healing numbers. Potion effectiveness scales with the character's level. Cheap potions naturally become obsolete, forcing the player to invest in more expensive alternatives. This creates a stable, predictable Gold Sink.

### 1. Apprentice Potion — Starter Choice
Perfect for newbies, but quickly becomes useless.
*   **Instant Heal:** 10% of max HP.
*   **Heal over Time (DoT):** 5 seconds. Formula per tick (1 sec): `max(0, (30 - Character Level) / 2.5)`. At level 30+ the result **never goes negative** — the tick simply becomes zero (the potion is "empty", a signal to upgrade), and does not subtract HP.
*   **Effect:** At level 1, heals ~68% HP (wow effect). At level 30, heals only 10% HP (signal to upgrade).

### 2. Master Potion — The Gold Standard
Reliable survival for mid-game.
*   **Instant Heal:** 15% of max HP.
*   **Heal over Time (DoT):** 3 seconds (3 ticks). Formula per tick: `(76 - Character Level) / 4`.
*   **Effect:** At level 1, heals ~71% HP. At level 65, heals ~23% HP. Great emergency heal, but not a panacea.

### 3. Grand Healing (Virgin's Tear) — Raid Standard
Top-tier potion for difficult bosses and high levels.
*   **Instant Heal:** 20% of max HP.
*   **Heal over Time (DoT):** 2 seconds (2 ticks). Formula per tick: `(100 - Character Level) / 3`.
*   **Effect:** At level 1, heals ~86% HP. At level 65, heals ~43% HP. Saves lives in critical endgame situations.
*   **Price (fixed):** **3000g** from the vendor. This is the raid benchmark against which the Harlequin's Flask is balanced (see below): Virgin's Tear heals ~43.3% at level 65, and the Flask must be weaker on average output.

### 4. Harlequin's Flask / Mavrodi's Tears — The Casino
A unique high-level potion. This is not just healing; it is a gamble on survival and luck that directly affects the player's damage output.
*   **Instant Heal (exclusively instant):** the Harlequin's Flask gives exclusively an instant random restore from **25% to 48%** of max HP (average value ~36.5% HP). The range is deliberately **shifted below the "Virgin's Tear" benchmark (~43.3% at level 65)**: the Flask is a "casino", not a top heal; the average output is weaker than the raid benchmark, but there is a chance for a lucky roll above it.
*   **Economic & tactical justification via the belt cap (max 2 potions of each type):** although by the "heal percent per 1 gold" ratio the Flask (1500g, ~36.5%) is more profitable for solo farming, in high-end raids (levels 60–65) the absolute healing ceiling for 2 belt slots decides: two guaranteed "Virgin's Tear" uses (3000g) give 86.6% HP versus an average 73% HP from two "Harlequin's Flasks". Therefore, for progression in high-end raids at levels 60–65, the guaranteed "Virgin's Tear" for 3000g is the profitable choice.
*   **Secondary Effect: Damage Roulette:**
    *   Upon use, the potion applies a random modifier to the character's total damage output.
    *   *Range:* From **-7%** to **+3%** (1% step). The value is rolled once via simple random within these limits.
    *   *Tactics:* This modifier is irrelevant for Tanks and Healers. However, for DPS, it is critical. The player must account for their temporarily reduced or increased damage and adapt their rotation.
*   **UI & Notification:** Upon use, a clear pop-up appears on the screen: 
    *   *"Restored [X]% HP. Damage Modifier: [Y]%"* (e.g., "+2% ATK" or "-5% ATK"). Text color changes: green for a bonus, red for a penalty.
*   **Effect at Level 65:** 
    *   *Bad Roll:* ~25% HP (the floor of the current 25–48% range) and -7% damage. The player survived on the bare minimum, DPS dropped — a wipe on the boss timer is real.
    *   *Good Roll:* ~48% HP (the ceiling) and +3% damage. Only slightly above the stable raid benchmark of "Virgin's Tear" (43.3% at level 65) — a rare luck worth drinking the Flask for.
*   **Price (fixed):** **1500g** from the vendor — exactly half of "Virgin's Tear" (3000g). Rule: the Flask is 2x cheaper than the benchmark, heals weaker on average (~36.5% vs ~43.3%), but keeps a chance to roll above the benchmark. Even the Flask's maximum proc (48%) only slightly exceeds the benchmark, while on average the roulette falls short of it; therefore, for progression in high-end raids at levels 60–65, the guaranteed "Virgin's Tear" for 3000g is the profitable choice. You pay less — you get a casino, not a guarantee.
	
### 5. Belt Depth Rule
All potions stack up to 20,000 units. The belt (quick access) stores a maximum of 2 units of each type. When the first is consumed, the second instantly takes its place.
