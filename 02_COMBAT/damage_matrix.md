# Матрица урона и выживания / Damage & Survival Matrix

## Русский

### 1. Физическая матрица: Тип оружия vs Тип брони
Без привязки к конкретным названиям предметов — только типы оружия и типы брони.

#### 1.1. Ткань / Роба (высокий базовый уворот, 0 демпфирования)
- **Рубящее:** **75%** урона (клинок вязнет в складках ткани, у цели высокий уворот). При **Крите — 150% (+50%)** урона.
- **Колющее:** **100%** урона, но **штраф к точности** (в просторном балахоне легко увернуться).
- **Дробящее:** **115% (+15%)** урона и **+12.5% к шансу попадания**; сильный удар может открыть **кровотечение**.

#### 1.2. Средняя / Кожаная броня (кирасы гладиаторского типа, есть демпфирование)
- **Рубящее:** **90%** урона.
- **Колющее:** **85%** урона (рабочий диапазон 80–90%).
- **Дробящее:** **70%** урона (кожа с подкладкой отлично гасит тупой удар).

#### 1.3. Тяжёлая броня / Латы
Классовый бонус снижения физического урона `B` — от **20%** до **50%** в зависимости от комплектности. Процентный срез лат считается по формуле:

```
Итоговый_срез (%) = B × (1 + K_типа)
```

- **Против Рубящего (`K = +15%`):** `B × 1.15` → при `B = 20%` срез **23%**, при `B = 50%` срез **57.5%**.
- **Против Колющего (`K = +20%`):** `B × 1.20` → при `B = 20%` срез **24%**, при `B = 50%` срез **60%** (компенсируется критом в стыки и заносом яда в кровь).
- **Против Дробящего (`K = +7.5%`):** `B × 1.075` → при `B = 20%` срез **21.5%**, при `B = 50%` срез **53.75%**.

#### 1.4. Двухэтапная формула физического удара (без двойного учёта корпуса)
Удар по броне считается в два независимых этапа, чтобы корпус (нагрудник даёт основной вес защиты) не вычитался дважды — один раз в цифре и один раз в проценте.

- **Этап 1 — базовый урон по броне:**
  ```
  Базовый_урон_по_броне = (Сила + Урон_оружия) − Суммарная_цифровая_защита
  ```
  где `Суммарная_цифровая_защита` = цифровой рейтинг корпуса (основной вес) + сумма цифровых рейтингов остальных надетых слотов брони. Если результат ≤ 0 — удар не пробил броню (для яда это «удар в глухие латы», заряд не расходуется).
- **Этап 2 — процентный срез брони:**
  ```
  Итоговый_урон = Базовый_урон_по_броне × (1 − Итоговый_срез_брони)
  ```
  где для лат `Итоговый_срез_брони = B × (1 + K_типа)` (секция 1.3; `K` = +15% рубящее / +20% колющее / +7.5% дробящее). Для не-лат `Итоговый_срез_брони` берётся из матрицы секции 1.1–1.2 напрямую.
- **Магический урон идёт мимо плоской физической защиты** (Этап 1 не применяется): он сразу идёт по Магическому Сопротивлению (секция 3), а процентные модификаторы стихий применяются на Этапе 2.

#### 1.5. Вторичный расчёт и локализация попадания
Поверх процентного среза (секция 1.3) вычитается плоская защита по зонам попадания: первичный чек всегда по корпусу + сумма цифрового рейтинга защиты всех надетых слотов брони. Это отдельный шаг конвейера (см. секцию 4, шаг 3). При этом корпус участвует в Этапе 1 (цифра) и в локализации (зона), но не дважды в одном и том же вычите — Этап 1 берёт цифровую сумму, Этап 2 берёт процентный срез.

#### 1.5. Некромантия и призыв
Не являются отдельной школой магии. Снаряды некромантии наносят **физический урон** (череп — слабый дробящий, кость — колющий) и считаются по физической матрице выше. Призыв не добавляет магический тип урона сам по себе.

### 2. Физические эффекты и Кинетический перегруз

#### 2.1. Кинетический перегруз (Дробящее оружие)
Это не магический дебафф, а физический эффект; быстрее всего набивается дробящим оружием.
- **Порог срабатывания:** `Сумма_цифровой_защиты_брони × 10`. Пример: при суммарной цифровой защите `230` порог = `2300` ед.
- **Накопление:** каждый удар дробящим добавляет `Сила_атакующего + Базовый_урон_оружия` (без перемножения статов — чтобы исключить опрокидывание хай-левелов новичками). Счётчик постепенно остывает между сериями ударов.
- **Эффект на 100% порога:** цель теряет **80% текущей стамины** и получает **сбитие с ног (Knockdown)**; счётчик перегруза сбрасывается.
- Спасает только идеальный кувырок или навык «Заземления».

#### 2.2. Кровотечение (Suppressed Bleed)
- Наносит DoT-урон.
- Подчиняется **Парадоксу Метаболизма**: высокий резист к яду ускоряет вывод токсинов, но *усиливает* тик кровотечения (больше урон в секунду, но короче общая длительность).
- Останавливается перевязкой (`F`, 1.5 сек) на **15 сек**.
- Кувырок во время действия таймера срывает повязку и возобновляет кровотечение (тактическая дилемма: терпеть удар или потерять лечение).

#### 2.3. Яд на оружии (заряды по плоти)
- Работает как бафф на `N` удачных попаданий **по плоти** — только когда урон пробил защиту и прошёл в HP.
- Удар в глухие латы или щит **без пробития не расходует заряд яда**.

### 3. Магические типы урона (3 стихии)
Урон идёт по Магическому Сопротивлению, а не по физической броне.

- **Огонь:**
  - **125%** по Ткани/Робе, **100%** по Коже, **75%** по Латам.
  - Вешает **Горение** (DoT).
  - По кровоточащей цели «прижигает» рану: снимает кровотечение разовым всплеском урона.
- **Молния:**
  - **85%** по Ткани/Коже, **135%** по Латам (металл проводит ток).
  - Вешает **Шок**: выжигает стамину/ману и ускоряет накопление Кинетического перегруза по латам.
- **Лёд:**
  - **100%** по всем типам брони.
  - Вешает **Охлаждение**: снижает скорость бега и атаки.

### 4. Конвейер расчёта итогового попадания (Pipeline)
Краткий 4-шаговый алгоритм расчёта удара:

1. **Проверка попадания/уворота.** Если удар не попал (уворот, промах) — конвейер останавливается, расход заряда яда и накопление перегруза не происходят.
2. **Модификатор типа оружия/стихии по броне и классовый срез `B`.** Применяется физическая матрица (секция 1) или магические типы (секция 3). Для лат поверх процентного среза применяется формула `B × (1 + K_типа)` (секция 1.3). Для атак боссов в «Классике» на этом шаге вместо матрицы используется фиксированный диапазон **10–20% от макс. HP** цели (скриптовые механики энкаунтера — как хлопушка Плюшевого Медведя, оставляющая 5% HP, — прописываются индивидуально в таблице атак босса и не подчиняются общему правилу).
3. **Вычет цифровой защиты с локализацией.** Поверх процентного среза вычитается плоская защита по зонам попадания: первичный чек по корпусу + сумма цифрового рейтинга защиты всех надетых слотов брони. Если урон не пробил защиту и не прошёл в HP — это «удар в глухую броню/щит без пробития», заряд яда не расходуется (секция 2.3).
4. **Накопление перегруза / расход заряда яда / стихийный статус.** При успешном пробитии: накопление Кинетического перегруза (для дробящего), расход одного заряда яда (если он активен), применение стихийного статуса (Горение / Шок / Охлаждение). При достижении 100% порога перегруза — срабатывание Knockdown и сброс счётчика.

---

## English

### 1. Physical Matrix: Weapon Type vs Armor Type
No ties to specific item names — only weapon types and armor types.

#### 1.1. Cloth / Robe (high base dodge, 0 damping)
- **Slashing:** **75%** damage (the blade bogs down in fabric folds; the target has high dodge). On a **Crit — 150% (+50%)** damage.
- **Piercing:** **100%** damage, but a **penalty to accuracy** (easy to dodge in a roomy cassock).
- **Blunt:** **115% (+15%)** damage and **+12.5% to hit chance**; a strong hit can open a **bleed**.

#### 1.2. Medium / Leather armor (gladiator-type cuirasses, has damping)
- **Slashing:** **90%** damage.
- **Piercing:** **85%** damage (working range 80–90%).
- **Blunt:** **70%** damage (leather with lining absorbs blunt impact very well).

#### 1.3. Heavy armor / Plate
Class bonus of physical damage reduction `B` — from **20%** to **50%** depending on set completeness. The plate percentage cut is calculated as:

```
Final_cut (%) = B × (1 + K_type)
```

- **vs Slashing (`K = +15%`):** `B × 1.15` → at `B = 20%` the cut is **23%**, at `B = 50%` the cut is **57.5%**.
- **vs Piercing (`K = +20%`):** `B × 1.20` → at `B = 20%` the cut is **24%**, at `B = 50%` the cut is **60%** (compensated by crits into the joints and by driving poison into the bloodstream).
- **vs Blunt (`K = +7.5%`):** `B × 1.075` → at `B = 20%` the cut is **21.5%**, at `B = 50%` the cut is **53.75%**.

#### 1.4. Two-Stage Physical Hit Formula (no double-counting of the torso)
A hit against armor is calculated in two independent stages so the torso (the chestplate carries the main weight of defense) is not subtracted twice — once in the flat number and once in the percentage.

- **Stage 1 — base damage against armor:**
  ```
  Base_damage_against_armor = (Strength + Weapon_Damage) − Total_Digital_Armor
  ```
  where `Total_Digital_Armor` = the digital rating of the torso (main weight) + the sum of the digital ratings of all other equipped armor slots. If the result ≤ 0 — the blow did not pierce the armor (for poison this is a "hit into solid plate"; the charge is not spent).
- **Stage 2 — percentage armor cut:**
  ```
  Final_damage = Base_damage_against_armor × (1 − Final_Armor_Cut)
  ```
  where for plate `Final_Armor_Cut = B × (1 + K_type)` (section 1.3; `K` = +15% slashing / +20% piercing / +7.5% blunt). For non-plate the `Final_Armor_Cut` is taken directly from the matrix in sections 1.1–1.2.
- **Magical damage skips the flat physical defense** (Stage 1 is not applied): it goes straight against Magic Resistance (section 3), and the elemental percentage modifiers are applied at Stage 2.

#### 1.5. Secondary calculation & hit localization
On top of the percentage cut (section 1.3) a flat defense by hit zone is subtracted: the primary check is always on the torso + the sum of the digital defense rating of all equipped armor slots. This is a separate pipeline step (see section 4, step 3). The torso participates in Stage 1 (the digital sum) and in localization (the zone), but not twice in the same subtraction — Stage 1 takes the digital sum, Stage 2 takes the percentage cut.

#### 1.5. Necromancy & summoning
Not a separate magic school. Necromancy projectiles deal **physical damage** (a skull — weak blunt, a bone — piercing) and are counted by the physical matrix above. Summoning does not add a magic damage type by itself.

### 2. Physical Effects & Kinetic Overload

#### 2.1. Kinetic Overload (Blunt weapons)
Not a magical debuff, but a physical effect; it builds fastest from blunt weapons.
- **Trigger threshold:** `Sum_of_armor_digital_defense × 10`. Example: at a total digital defense of `230` the threshold is `2300` units.
- **Accumulation:** each blunt hit adds `Attacker_Strength + Weapon_Base_Damage` (without multiplying stats — to prevent high-levels from being knocked over by newbies). The counter gradually cools down between hit series.
- **Effect at 100% of the threshold:** the target loses **80% of current stamina** and receives a **Knockdown**; the overload counter resets.
- Only a perfect dodge roll or the "Grounding" skill saves you.

#### 2.2. Bleeding (Suppressed Bleed)
- Deals DoT damage.
- Obeys the **Metabolism Paradox**: high poison resistance speeds up toxin removal, but *intensifies* the bleed tick (more damage per second, but shorter total duration).
- Stopped by bandaging (`F`, 1.5 sec) for **15 sec**.
- A dodge roll during the timer rips the bandage off and resumes the bleed (tactical dilemma: tank the hit or lose the heal).

#### 2.3. Weapon poison (charges on flesh)
- Works as a buff for `N` successful hits **on flesh** — only when the damage pierced the defense and landed in HP.
- A hit into solid plate armor or a shield **without piercing does not consume a poison charge**.

### 3. Magical Damage Types (3 elements)
Damage goes against Magic Resistance, not physical armor.

- **Fire:**
  - **125%** vs Cloth/Robe, **100%** vs Leather, **75%** vs Plate.
  - Applies **Burning** (DoT).
  - On a bleeding target it "cauterizes" the wound: removes the bleed with a one-time damage burst.
- **Lightning:**
  - **85%** vs Cloth/Leather, **135%** vs Plate (metal conducts current).
  - Applies **Shock**: burns stamina/mana and speeds up Kinetic Overload accumulation on plate.
- **Ice:**
  - **100%** vs all armor types.
  - Applies **Chill**: reduces run and attack speed.

### 4. Hit Calculation Pipeline
A short 4-step algorithm for calculating a hit:

1. **Hit/dodge check.** If the blow did not land (dodge, miss) — the pipeline stops; no poison charge is spent and no overload is accumulated.
2. **Weapon/element type modifier vs armor and the class cut `B`.** The physical matrix (section 1) or the magical types (section 3) are applied. For plate, the formula `B × (1 + K_type)` (section 1.3) is applied on top of the percentage cut. For boss attacks in "Classic" this step uses the fixed range of **10–20% of the target's max HP** instead of the matrix (scripted encounter mechanics — like the Plush Bear's party popper leaving 5% HP — are defined individually in the boss's attack table and do not follow the general rule).
3. **Digital defense subtraction with localization.** On top of the percentage cut, a flat defense by hit zone is subtracted: the primary torso check + the sum of the digital defense rating of all equipped armor slots. If the damage did not pierce the defense and did not land in HP — this is a "hit into solid armor/shield without piercing"; the poison charge is not spent (section 2.3).
4. **Overload accumulation / poison charge spend / elemental status.** On a successful pierce: Kinetic Overload accumulation (for blunt), one poison charge spent (if active), elemental status application (Burning / Shock / Chill). On reaching 100% of the overload threshold — Knockdown triggers and the counter resets.