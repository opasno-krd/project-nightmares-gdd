# Боевая система / Combat System

## Русский

### Управление
- **WASD** — движение
- **ЛКМ** — базовая атака
- **ПКМ** — тяжелая/особая атака
- **Пробел** — кувырок (уклонение с i-frames)
- **E/Q** — утилити (зелье, взаимодействие)

Никакого авто-таргета. Никакого геймпада. Только клавиатура и мышь.

### Ресурсы
- **Выносливость (Stamina):** тратится на кувырок и физические навыки. Восстанавливается со временем и обычными атаками.
- **Мана (Mana):** тратится только на заклинания. Восстанавливается пассивно или от зелий.

### Навыки от оружия
Оружие дает 2-3 уникальных активных навыка. Меч — это не просто урон, это пакет способностей.

### Боссы
- **Режимы (голосование группы перед боем):**
  - *«Классика»:* повышенный дроп, фазы боя, синематики, урон проходит по процентной матрице (от макс. HP). Первое убийство. Лучший лут.
  - *«Аркада»:* без стадий и синематиков, стандартный DPS/Defense-чек. Повторные заходы. Полный урон игрока. Быстрый фарм.
- **Стандартные удары босса («Классика»):** снимают **10-20% от макс. HP**. Это не гир-чек, это проверка реакции.
- **Скриптовые механики окружения/энкаунтера** (как хлопушка Плюшевого Медведя в режиме «История», оставляющая ровно 5% HP, или безопасный отброс у Щербатого): прописываются индивидуально в таблице атак конкретного босса и не подчиняются общему правилу 10-20%. **«История» — это скриптовый/анимационный под-режим внутри «Классики» для уникальных механик энкаунтера, а не отдельный режим голосования.**
- **Телеграфы:** никаких ваншотов без анимации. Босс замахивается — у тебя есть время среагировать.
- **Жёсткий ограничитель:** если в инстанс к боссу (в группе или соло) заходит персонаж **более чем на 5 уровней ниже босса**, перед началом боя запускается кат-сцена, где босс превентивно ваншотит его абилкой **без возможности воскрешения** до конца боя и отпускает презрительную насмешку.

---

## English

### Controls
- **WASD** — movement
- **LMB** — basic attack
- **RMB** — heavy/special attack
- **Space** — dodge roll (i-frames)
- **E/Q** — utility (potion, interaction)

No auto-target. No gamepad. Keyboard and mouse only.

### Resources
- **Stamina:** spent on dodge roll and physical skills. Regenerates over time and from basic attacks.
- **Mana:** spent only on spells. Regenerates passively or from potions.

### Weapon Skills
Weapons provide 2-3 unique active skills. A sword is not just damage — it's a package of abilities.

### Bosses
- **Modes (party vote before the fight):**
  - *"Classic":* increased drop, fight phases, cinematics, damage goes through the percentage matrix (from max HP). First kill. Best loot.
  - *"Arcade":* no stages or cinematics, standard DPS/Defense check. Repeat runs. Full player damage. Fast farming.
- **Standard boss strikes ("Classic"):** deal **10-20% of max HP**. Not a gear check, but a reaction check.
- **Scripted environment/encounter mechanics** (like the Plush Bear's party popper in "Story" mode, leaving exactly 5% HP, or the safe knockback from Scherbaty): are defined individually in each boss's attack table and do not follow the general 10-20% rule. **"Story" is a scripted/animated sub-mode inside "Classic" for unique encounter mechanics, not a separate voting mode.**
- **Telegraphs:** no one-shots without animation. Boss winds up — you have time to react.
- **Hard limiter:** if a character enters the boss instance (in a party or solo) **more than 5 levels below the boss**, a cutscene plays before combat starts: the boss preemptively one-shots them with an ability **without any chance of resurrection** for the rest of the fight and delivers a scornful taunt.