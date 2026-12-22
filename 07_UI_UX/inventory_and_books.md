# Инвентарь и Меню Книг Навыков / Inventory & Skill Books Menu

## Русский

### Философия: Сетка и Анатомия
Инвентарь — это классическая, понятная сетка в стиле Diablo. Меню книг навыков использует анатомический интерфейс для атмосферы, но механически опирается только на уровневые ограничения, чтобы избежать сложностей с балансировкой.

### 1. Инвентарь (Правая треть экрана)
При открытии (клавиша `I`) инвентарь занимает правую 1/3 экрана. Слева от него открывается панель экипировки и книг. Инвентарь — это плавающее окно, которое **НЕ перекрывает** нижний HUD.

**Сетка инвентаря:**
- **Размер:** 6x12 ячеек (72 слота).
- **Размеры предметов (в ячейках):**
  - Зелья, кольца, амулеты: 1x1 (1 ячейка)
  - Пояс: 2x1 (2 ячейки)
  - Перчатки, сапоги, шлем, книги навыков: 2x2 (4 ячейки)
  - Одноручное оружие: 1x3 (3 ячейки)
  - Броня (нагрудник), Двуручное оружие: 2x3 (6 ячеек)

**Слоты экипировки (Классика, всего 11):**
Шлем, Амулет, Нагрудник, Левая рука, Правая рука, 2 Кольца, Пояс, **Перчатки (2×2)**, **Штаны/Поножи (2×3)**, Сапоги. Никакого разделения на «верх» и «низ» — только цельный нагрудник; добавленные Перчатки и Штаны/Поножи доводят общее число слотов экипировки до 11 и совпадают с остальными файлами.

### 2. Меню Книг Навыков (Анатомический интерфейс и Туман Войны)
Это выезжающий модуль слева от инвентаря. Игрок видит **силуэт своего персонажа**. Книги навыков «вкладываются» в части тела, создавая визуальную связь. Ограничением для размещения книги является **только уровень слота и уровень самой книги**.

**UI Книги (Туман Войны / Fog of War):**
Когда игрок кликает на экипированную книгу, она открывается в интерфейсе ровно на той странице, до которой он её прокачал.
*   **Текущая страница:** Показывает текущие пассивные бонусы (например, "+5% к скорости бега").
*   **Следующий навык:** Иконка следующего активного навыка **скрыта (размыта или закрыта чернильным пятном)**. Игрок видит только индикатор прогресса: *"Вложите еще 3 SP, чтобы открыть страницу"*.
*   **Разблокировка:** Как только игрок вливает нужное количество SP, страница с анимацией переворачивается. Открывается иконка активного навыка, которую можно **перетащить на панель быстрого доступа**.
*   **Будущее:** Что находится на следующих страницах — игрок не видит. Это стимулирует исследование, обмен опытом и создание гайдов сообществом (YouTube, форумы).

**Прогрессия слотов (6 книг по телу + 1 слот Реликвии):**
1. **1 ур. (старт, 3 книги):** *Левая рука, Правая рука, Грудь*.
2. **30 ур. (+2 книги = 5):** *Живот (Кор), Ноги*.
3. **55 ур. (+1 книга = 6):** *Голова* (финальная книга для доводки билда).
4. **60 ур. (7-й слот):** открывается слот **«Реликвия»** рядом со слотом «Голова» — отдельный 7-й слот рядом со слотом «Голова», он не занимает ни один из 6 слотов книг по телу (включая слот книги Голова). Это гибридный универсальный слот (дает атаку, защиту, навыки или меняет механики). На 60 ур. слот разблокируется в UI как цель («морковка»), а на **65 ур.** в него можно вставить сам предмет-реликвию.

### 3. Таймеры и Визуализация (24 часа и Кровотечение)
- **Таймер 24 часов:** В углу иконки предмета в инвентаре появляется тонкая цветная полоска. Зеленая (свежий дроп) -> Желтая (прошло 12 часов) -> Красная (осталось <1 часа). По истечении 24 часов вещь получает статус «Частичная привязка» (жёлтый замочек): P2P-трейд закрывается, продажа на аукционе возможна только с Ваучером продажи.
- **Замороженное кровотечение:** Когда игрок накладывает повязку (F), рядом со столбом HP появляется иконка бинта с обратным отсчетом (15 сек). Если игрок делает кувырок, иконка «рвется» с характерным звуком, и таймер исчезает.

---

## English

### Philosophy: Grid and Anatomy
The inventory is a classic, intuitive Diablo-style grid. The Skill Books menu uses an anatomical interface for atmosphere, but mechanically relies only on level restrictions to avoid balancing complexities.

### 1. Inventory (Right 1/3 of the screen)
When opened (`I` key), the inventory takes up the right 1/3 of the screen. To its left, the equipment and books panel slides out. The inventory is a floating window that does **NOT overlap** the bottom HUD.

**Inventory Grid:**
- **Size:** 6x12 cells (72 slots).
- **Item Sizes (in cells):**
  - Potions, rings, amulets: 1x1 (1 cell)
  - Belt: 2x1 (2 cells)
  - Gloves, boots, helmet, skill books: 2x2 (4 cells)
  - One-handed weapons: 1x3 (3 cells)
  - Armor (Chest), Two-handed weapons: 2x3 (6 cells)

**Equipment Slots (Classic, 11 total):**
Helmet, Amulet, Chest, Left Hand, Right Hand, 2 Rings, Belt, **Gloves (2×2)**, **Legs/Pants (2×3)**, Boots. No "top/bottom" armor split — just a unified chest piece; the added Gloves and Legs/Pants bring the total equipment slots to 11 and match the other files.

### 2. Skill Books Menu (Anatomical Interface & Fog of War)
This is a sliding module to the left of the inventory. The player sees a **silhouette of their character**. Skill books are "slotted" into body parts, creating a visual connection. The only restriction for placing a book is the **slot level and the book's level**.

**Book UI (Fog of War):**
When the player clicks on an equipped book, it opens in the interface exactly on the page they have leveled up to.
*   **Current Page:** Shows current passive bonuses (e.g., "+5% run speed").
*   **Next Skill:** The icon of the next active skill is **hidden (blurred or covered in an ink blot)**. The player only sees a progress indicator: *"Invest 3 more SP to turn the page"*.
*   **Unlock:** Once the player invests the required SP, the page turns with an animation. The active skill icon is revealed and can be **dragged to the hotbar**.
*   **The Future:** What lies on the next pages is unseen. This encourages exploration, knowledge sharing, and community-driven content (YouTube guides, wikis).

**Slot Progression (6 body books + 1 Relic slot):**
1. **Lvl 1 (start, 3 books):** *Left Hand, Right Hand, Chest*.
2. **Lvl 30 (+2 books = 5):** *Stomach (Core), Legs*.
3. **Lvl 55 (+1 book = 6):** *Head* (final book for build tuning).
4. **Lvl 60 (7th slot):** the **"Relic"** slot unlocks next to the "Head" slot — a separate 7th slot next to the "Head" slot, it does not occupy any of the 6 body book slots (including the Head book slot). This is a hybrid universal slot (grants attack, defense, skills, or changes mechanics). At lvl 60 the slot unlocks in the UI as a goal ("carrot"), and at **lvl 65** the relic item itself can be inserted.

### 3. Timers & Visualization (24 Hours & Bleeding)
- **24-Hour Timer:** A thin colored bar appears in the corner of the item icon. Green (fresh drop) -> Yellow (12 hours passed) -> Red (<1 hour left). After 24 hours the item receives the "Partial Bind" status (yellow lock): P2P trade closes, auction sale is possible only with a Sale Voucher.
- **Suppressed Bleeding:** When the player bandages (F), a bandage icon with a countdown (15 sec) appears next to the HP bar. If the player dodge rolls, the icon "rips" with a distinct sound, and the timer disappears.
