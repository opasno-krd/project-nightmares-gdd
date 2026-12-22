# Матрица урона и выживания / Damage & Survival Matrix

## Русский

### Типы физического урона и защиты
- **Рассекающий (Slashing):** Мечи, топоры, хлысты. *Контрмера:* Парирование, тяжелая броня (отклонение).
- **Колющий (Piercing):** Копья, кинжалы, стрелы. *Контрмера:* Плотная одежда (гамбезон), уклонение (острие вязнет).
- **Дробящий (Blunt):** Молоты, дубины. *Контрмера:* Стойкость (Bracing), высокая Живучесть (амортизация удара).

### Типы магического и физического урона и эффекты
Чёткое разделение двух вещей:

- **Кинетический перегруз (физический эффект):** Это не магический дебафф, а кинетический перегруз. Накопление «Порога Перегрузки» вызывает жесткий стан (потерю управления). Спасает только идеальный кувырок или навык «Заземления». Быстрее всего набивается дробящим оружием.
- **Магические типы урона:** Огонь, Холод/Лёд, Электричество, Земля (считается Дробящим с замедлением), Чистая Магия/Аркана. Урон идёт по Магическому Сопротивлению, а не по физической броне.

### Механика Кровотечения (Suppressed Bleed)
1. **Активное кровотечение:** Наносит урон со временем.
2. **Перевязка (клавиша F):** Занимает 1.5 секунды (уменьшается с прокачкой). Останавливает урон, запускает таймер (напр., 15 сек).
3. **Срыв повязки:** Если игрок делает **Кувырок** во время действия таймера, повязка слетает, и кровотечение возобновляется. Это создает тактическую дилемму: терпеть удар или потерять лечение.
4. **Парадокс Метаболизма:** Высокий резист к яду ускоряет вывод токсинов, но *ускоряет* кровотечение (больше урон в секунду, но короче общее время).

## English

### Physical Damage Types & Counters
- **Slashing:** Swords, axes, whips. *Counter:* Parrying, heavy armor (deflection).
- **Piercing:** Spears, daggers, arrows. *Counter:* Dense clothing (gambeson), dodging (blade gets stuck).
- **Blunt:** Hammers, maces. *Counter:* Bracing stance, high Vitality (shock absorption).

### Magical & Physical Damage Types and Effects
A clear split between two things:

- **Kinetic Overload (physical effect):** Not a magical debuff, but a kinetic overload. Accumulating "Overload Threshold" causes a hard stun (loss of control). Saved only by a perfect dodge roll or "Grounding" skill. It builds fastest from blunt weapons.
- **Magical Damage Types:** Fire, Cold/Ice, Lightning, Earth (treated as Blunt with a slow), Arcane/Pure Magic. Damage goes against Magic Resistance, not physical armor.

### Bleeding Mechanics (Suppressed Bleed)
1. **Active Bleed:** Deals damage over time.
2. **Bandaging (F key):** Takes 1.5 seconds (reduced by upgrades). Stops damage, starts a timer (e.g., 15 sec).
3. **Ripped Bandage:** If the player performs a **Dodge Roll** during the timer, the bandage rips off, and bleeding resumes. Creates a tactical dilemma: tank the hit or lose the heal.
4. **Metabolism Paradox:** High poison resistance speeds up toxin removal, but *accelerates* bleeding (higher DPS, but shorter total duration).