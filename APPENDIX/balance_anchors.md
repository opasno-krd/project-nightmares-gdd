# Якорная таблица статов и TTK / Stat & TTK Anchor Table

Этот файл — компактный ориентир для баланса: сколько HP/урона/защиты у игрока и моба на ключевых вехах прогрессии. Все цифры — контрольные точки для настройки формул из `02_COMBAT/damage_matrix.md` (двухэтапная формула удара, срез брони `B × (1 + K)`, порог Кинетического перегруза `Сумма_защиты × 10`). Никакого «плоского» TTK в секундах не фиксируется — время убийства вытекает из матрицы и этих якорей.

## Русский

### 1. Таблица ориентиров (якоря)

| Уровень | Игрок HP | Моб HP | Урон игрока | Цифровая защита игрока |
| :--- | :--- | :--- | :--- | :--- |
| **1 ур.** (старт) | 100 HP | 15–25 HP | 10–12 | 20 |
| **10 ур.** | 220 HP | 65–80 HP | 25 | 60 |
| **30 ур.** (1-е восхождение) | 650 HP | 250–320 HP | 65 | 150 |
| **55–64 ур.** (боевое плато) | 1450 HP | 900–1200 HP | 135 | 240 |

### 2. Правила чтения таблицы
- **Урон игрока** — базовый (до Этапа 1: `(Сила + Урон_оружия) − Суммарная_цифровая_защита`). На 1-м уровне стартовый моб умирает за 1–2 удара (TTK ≈ 2 удара), на 30-м — за 4–6 ударов с учётом среза лат, на плато 55–64 — за 8–10 ударов (плато не резких скачков).
- **Цифровая защита игрока** — сумма рейтинга корпуса (основной вес) и остальных слотов. Суммарная защита персонажа рассчитывается по 11 слотам экипировки, включая Перчатки и Штаны. Корпусная броня выполнена цельным нагрудником (без деления кирасы на верх и низ), при этом Перчатки и Штаны являются отдельными слотами экипировки в общей системе 11 слотов. Для лат на 30 ур. `B = 20%`, `K_дробящее = +7.5%` → срез `21.5%`; на плато `B = 50%` → срез `53.75%` против дробящего. «Полный комплект» (Full Set) для активации максимального среза лат (20–50% в зависимости от типа оружия по физической матрице «Оружие vs Броня») учитывает корректное распределение брони по всем 11 слотам без пустых или некомплектных частей.
- **Порог Кинетического перегруза** = `Цифровая_защита × 10`: 1 ур. → 200, 10 ур. → 600, 30 ур. → 1500, плато → 2400. Сбитие с ног наступает на 100% порога.
- **TTK против моба** не задаётся константой: он вытекает из (урон игрока − цифровая защита моба) × (1 − срез брони моба). Якоря фиксируют только входные числа, а не секунды.

### 3. Связь с другими файлами
- Матрица и двухэтапная формула: `02_COMBAT/damage_matrix.md`.
- Пул 76 SP и лестница вех (30/55/60/65): `03_PROGRESSION/skill_mechanics.md`, `skill_books.md`.
- Слоты экипировки (11) и книг (6+1): `07_UI_UX/inventory_and_books.md`.
- Боссы в «Классике» бьют 10–20% макс. HP цели независимо от якорей (скриптовые механики — индивидуально в таблицах атак боссов).

## English

### 1. Reference Table (Anchors)

| Level | Player HP | Mob HP | Player Damage | Player Digital Armor |
| :--- | :--- | :--- | :--- | :--- |
| **Lvl 1** (start) | 100 HP | 15–25 HP | 10–12 | 20 |
| **Lvl 10** | 220 HP | 65–80 HP | 25 | 60 |
| **Lvl 30** (1st ascension) | 650 HP | 250–320 HP | 65 | 150 |
| **Lvl 55–64** (combat plateau) | 1450 HP | 900–1200 HP | 135 | 240 |

### 2. How to Read the Table
- **Player Damage** is the base (before Stage 1: `(Strength + Weapon_Damage) − Total_Digital_Armor`). At lvl 1 a starter mob dies in 1–2 hits (TTK ≈ 2 hits); at lvl 30 in 4–6 hits after the plate cut; on the 55–64 plateau in 8–10 hits (no sharp jumps).
- **Player Digital Armor** = torso rating (main weight) + other slots. The character's total defense is calculated across all 11 equipment slots, including Gloves and Pants/Leggings. The torso armor is a single-piece chestplate (no splitting the cuirass into top and bottom), while Gloves and Pants/Leggings are separate equipment slots in the shared 11-slot system. For plate at lvl 30 `B = 20%`, `K_blunt = +7.5%` → cut `21.5%`; on the plateau `B = 50%` → cut `53.75%` vs blunt. A "Full Set" for activating the maximum plate cut (20–50% depending on weapon type per the physical "Weapon vs Armor" matrix) accounts for correct armor distribution across all 11 slots with no empty or incomplete parts.
- **Kinetic Overload threshold** = `Digital_Armor × 10`: lvl 1 → 200, lvl 10 → 600, lvl 30 → 1500, plateau → 2400. Knockdown triggers at 100% of the threshold.
- **TTK vs mob** is not a fixed constant: it falls out of (player damage − mob digital armor) × (1 − mob armor cut). The anchors fix only the input numbers, not seconds.

### 3. Cross-File Links
- Matrix and two-stage formula: `02_COMBAT/damage_matrix.md`.
- 76 SP pool and milestone ladder (30/55/60/65): `03_PROGRESSION/skill_mechanics.md`, `skill_books.md`.
- Equipment slots (11) and book slots (6+1): `07_UI_UX/inventory_and_books.md`.
- Bosses in "Classic" hit 10–20% of the target's max HP regardless of the anchors (scripted mechanics are defined individually in boss attack tables).