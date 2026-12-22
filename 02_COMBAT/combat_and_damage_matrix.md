# Матрица Урона, Статусы и Алхимия / Damage Matrix, Status Effects & Alchemy

## Русский

### Философия: Физическая логика и Тактическая Глубина
Матрица урона построена на здравом смысле. Нет абстрактных цифр, есть логика взаимодействия материалов. DoT-эффекты и алхимия жестко привязаны к типу оружия и броне, превращая бой в тактические шахматы.

**Важно:** Алхимия, яды и контроль зоны вынесены в отдельный файл [`02_COMBAT/alchemy_and_poisons.md`](02_COMBAT/alchemy_and_poisons.md). Здесь остаются только матрицы урона и статусные эффекты; уникальный блок про Метамую Склянку, отравление колчана и типы ядов живёт в файле алхимии.

### 1. Классы Брони и Физический Урон
*   **Тяжелая / Ультратяжелая (Паладины, Танки, Рыцари):** 
    *   *Рубящий (Slashing):* Отличная защита (0.5x). Меч соскальзывает или застревает.
    *   *Дробящий (Blunt):* Хорошая защита от легкого дробления, но тяжелые молоты вызывают **потерю выносливости** и оглушение, даже если HP не падает сильно.
    *   *Колющий (Piercing):* **Слабая защита** (1.3x). Арбалетный болт или стилет в щель сочленения проходит насквозь, игнорируя часть брони.
*   **Легкая / Средняя (Ловкачи, Барды, Плуты, Охотники):**
    *   *Защита:* Сбалансированная (1.0x) против Рубящего, Дробящего и Колющего. Главный бонус — высокая подвижность для уклонения.
*   **Робы (Маги, Жрецы, Клерик):**
    *   *Защита:* Нулевая физическая защита (1.5x ко всем физическим типам). Выживание зависит от дистанции и контроля.

### 2. Элементальная Матрица (Стихии vs Броня)
*   **Электричество (Lightning):** *Тяжелая:* **Отлично** (1.5x, клетка Фарадея + стан). *Легкая:* Плохо (0.8x). *Робы:* **Почти 0** (0.5x, диэлектрик).
*   **Холод / Лёд (Cold):** *Тяжелая:* Хорошо (1.2x, хрупкость металла). *Легкая:* Отлично (1.4x). *Робы:* **Вымораживает наглухо** (1.8x, мгновенное промерзание и замедление каста).
*   **Огонь (Fire):** *Тяжелая:* Почти не повреждает (0.6x). *Легкая:* Умеренно (1.1x). *Робы:* **Бонусный урон** (1.5x, мгновенное возгорание, кроме огнеупорных зачарований).
*   **Земля (Earth):** Считается **Дробящим (Blunt)** уроном с элементами замедления.
*   **Чистая Магия / Аркана (Arcane):** Игнорирует физическую броню на 100%. Урон идет по "Магическому Сопротивлению". **Правило:** В игре нет школы магии ядов. Яд — только физическая алхимия.

### 3. Статусные Эффекты (DoT) и Привязка к Типу Урона
DoT не существуют в вакууме. Их сила зависит от типа оружия, нанесшего урон.

*   **Кровотечение (Bleeding):**
    *   *От Колющего (Piercing):* **Слабое.** Глубокая, узкая рана. Кровь быстро сворачивается. Минимальный DoT.
    *   *От Рубящего (Slashing):* **Сильное.** Широкий разрез. Кровь хлещет, мощный DoT.
    *   *Взаимодействие с броней:* В **тяжелой броне** — это ад (внутренние разрывы). Наложить повязку (F) почти невозможно. Лечится *только* зельями (йод/зеленка). В **легкой броне** и **робах** (ткань как тампон) повязки работают отлично.
*   **Яд (Poison):**
    *   *От Колющего (Piercing):* **Идеальное проникновение.** Яд вводится в кровоток, игнорируя броню. Отравленная рапира — имба против танков.
    *   *От Рубящего/Дробящего (Slashing/Blunt):* **Поверхностное.** Яд остается на поверхности. Бесполезен против тяжелых лат (просто вытирается). Эффективен против легкой брони и роб.

---

## English

### Philosophy: Physical Logic & Tactical Depth
The damage matrix is built on common sense. No abstract numbers, just material interaction logic. DoTs and alchemy are strictly tied to weapon and armor types, turning combat into tactical chess.

**Important:** Alchemy, poisons and area denial have been moved to a dedicated file [`02_COMBAT/alchemy_and_poisons.md`](02_COMBAT/alchemy_and_poisons.md). This file keeps only the damage matrices and status effects; the unique block about the Meta-Vial, poisoned quiver and poison types lives in the alchemy file.

### 1. Armor Classes & Physical Damage
*   **Heavy / Ultra-Heavy (Paladins, Tanks, Knights):** 
    *   *Slashing:* Excellent defense (0.5x). Swords glance off or get stuck.
    *   *Blunt:* Good defense against light blunt, but heavy hammers cause **Stamina Drain** and stagger, even if HP doesn't drop heavily.
    *   *Piercing:* **Weak defense** (1.3x). Crossbow bolts or stilettos punch through joint gaps, ignoring armor.
*   **Light / Medium (Agility, Bards, Rogues, Hunters):**
    *   *Defense:* Balanced (1.0x) against Slashing, Blunt, and Piercing. Main bonus is high mobility to dodge.
*   **Robes (Mages, Priests, Clerics):**
    *   *Defense:* Zero physical defense (1.5x to all physical types). Survival depends on distance and crowd control.

### 2. Elemental Matrix (Elements vs Armor)
*   **Lightning:** *Heavy:* **Excellent** (1.5x, Faraday cage + stun). *Light:* Poor (0.8x). *Robes:* **Almost 0** (0.5x, dielectric).
*   **Cold / Ice:** *Heavy:* Good (1.2x, brittle metal). *Light:* Excellent (1.4x). *Robes:* **Freezes Solid** (1.8x, instant freezing and cast slow).
*   **Fire:** *Heavy:* Almost no damage (0.6x). *Light:* Moderate (1.1x). *Robes:* **Bonus Damage** (1.5x, instant ignition, except fireproof enchantments).
*   **Earth:** Treated as **Blunt** damage with a slow effect.
*   **Arcane / Pure Magic:** Ignores physical armor 100%. Damage goes against "Magic Resistance". **Rule:** No School of Poison Magic exists. Poison is strictly physical alchemy.

### 3. Status Effects (DoTs) & Damage Type Dependency
DoTs do not exist in a vacuum. Their strength depends on the weapon type that inflicted the damage.

*   **Bleeding:**
    *   *From Piercing:* **Weak.** Deep, narrow wound. Blood clots fast. Minimal DoT.
    *   *From Slashing:* **Strong.** Wide gash. Blood pours, heavy DoT.
    *   *Armor Interaction:* In **Heavy Armor**, bleeding is hell (internal ruptures). Bandaging (F) is nearly impossible. Cured *only* by potions (iodine). In **Light Armor** and **Robes** (fabric acts as tampon), bandages work perfectly.
*   **Poison:**
    *   *From Piercing:* **Perfect Penetration.** Poison is injected into the bloodstream, ignoring armor. A poisoned rapier is imba against tanks.
    *   *From Slashing/Blunt:* **Surface Poisoning.** Poison stays on the surface. Useless against heavy plate (just wipes off). Effective against light armor and robes.