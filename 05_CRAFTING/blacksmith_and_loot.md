# Кузнец, Дроп и Система Рецептов / Blacksmith, Loot & Recipe System

## Русский

### Философия: Честная Экономика, Логика Добычи и Мастерство
Всё в этом мире имеет цену. Мы создаем прозрачную экономику, где ценность моба всегда понятна игроку, а качество лута зависит от скилла, а не от удачи.

### 1. Система Ценностного Эквивалента (Loot = Value Equivalent)
С моба падает **либо** валюта, **либо** ресурс. Их ценность жестко привязана к медианной стоимости ресурсов в этой зоне.
*   **Пример (Золотой Скоробей в Рудной шахте):**
    *   Ресурс: "Кусочек золота" (1/10 слитка). Слиток = 100g. Значит, кусочек = 10g.
    *   Дроп: Либо 1 "Кусочек золота", либо 10 монет. Никогда оба сразу (шанс на дубль минимален).
*   **Эффект:** Экономика прозрачна. Игрок всегда знает реальную ценность моба. Инфляция контролируется, так как золото не генерируется из воздуха, а является эквивалентом ресурса.

### 2. Динамический шанс целого дропа: Коэффициент Сохранности
Шанс получить целую вещь с босса или элитного моба напрямую зависит от времени, затраченного на его убийство.
*   **Элегантное убийство (Быстро):** Если босс убит за время, близкое к "расчетному" (например, за 1-2 минуты), шанс выпадения целой вещи максимален. Трофей в идеальном состоянии.
*   **Затяжная бойня (Долго):** С каждой дополнительной минутой боя шанс выпадения целой вещи экспоненциально падает. Если ты мордовал главаря троллей 10 минут, его броня превратилась в кусок гематомы и металлолома. Шанс целого дропа стремится к нулю.
*   *Эффект:* Это поощряет игрока изучать механики и убивать быстро и чисто, а не просто "затаптывать" босса DPS-ом.

### 3. Скрап и Переплавка (Immersion Drops)
С гуманоидных противников в броне всегда падают **обломки**, подтверждающие факт победы (помятые латы, обрывки кожи, тряпичные лоскуты).
*   **Переплавка:** У кузнеца любой скрап брони автоматически разбирается на базовые слитки или материалы того типа, из которого она была сделана (железо, сталь, кожа). Это основной источник сырья для крафта.

### 4. Механика "Сборки Чертежа" (The Blueprint Assembly)
Скрап — это фрагменты знаний. Собрав **500 единиц** специфического скрапа с одного типа врагов, игрок может "собрать" их в единый **Полный Чертеж Комплекта**. Этот Чертеж является Tradable-предметом, который можно изучить самому или выгодно продать на Аукционе крафтерам.

### 5. Гибкость Материалов: "База есть База"
Рецепт у кузнеца описывает **конструкцию** предмета, а не жестко фиксирует материалы.
*   **Пример:** Рецепт "Броня Ночных Ведьм" требует "Ткань".
*   **Реализация:** Игрок может скрафтить её из базового льна, но если у него есть "Восточный крашеный шелк", он может использовать его. Чертеж адаптируется, и итоговый предмет получает бонусы или визуальные особенности выбранного материала.
*   *Эффект:* Это дает крафтерам свободу, позволяет использовать альтернативные ресурсы и делает каждый скрафченный предмет уникальным.

### 6. Кузница: Интерфейс и Региональные Стили
Окно кузнеца разделено на две вкладки:
1.  **Каталог Кузнеца:** Базовые вещи, доступные в этом регионе.
2.  **Мои Рецепты:** Чертежи, разблокированные игроком.

**Региональная и Фракционная блокировка:**
Кузнецы в разных частях мира используют разные технологии. Ты не сможешь скрафтить "Изогнутый демонический клинок" у кузнеца в человеческом соборе. Там куют только прямые паладинские мечи. Демонический стиль требует кузнеца в землях хаоса.

### 7. Процесс Крафта и Импринтинга (One-Stop Shop)
1.  Выбор рецепта из "Моих Рецептов".
2.  Выбор материалов (с учетом правила "Гибкости материалов").
3.  Создание **Заготовки** (Болванки) или готовой вещи. Термин «Болванка»/«Заготовка» относится только к предмету, скрафченному кузнецом; из мобов падают не целые вещи, а искорёженные части (скрап) для сборки чертежа.
4.  **Перенос навыков оружия:** При разборе качественной магической вещи её свойство/навык можно перенести на другой предмет с потерей качества и штрафом за несовпадение типа оружия (например, «Ядовитое жало» с лука: на колющее −10%, на рубящее −15%, на дробящее −25%). Перенос без потери качества доступен только на высоких рангах редкой выбиваемой **книги кузнеца**.
5.  **Мгновенный Импринтинг:** Вложение "Свитка Отпечатка" навыка прямо в окне кузнеца.

---

## English

### Philosophy: Honest Economy, Logical Loot & Mastery
Everything in this world has a price. We create a transparent economy where the value of a mob is always clear to the player, and loot quality depends on skill, not luck.

### 1. Value Equivalent System (Loot = Value)
A mob drops **either** currency **or** a resource. Their value is strictly tied to the median resource cost in that zone.
*   **Example (Gold Scarab in Ore Mine):**
    *   Resource: "Gold Chunk" (1/10 ingot). Ingot = 100g. Thus, chunk = 10g.
    *   Drop: Either 1 "Gold Chunk" OR 10 coins. Never both (double drop chance is minimal).
*   **Effect:** The economy is transparent. The player always knows the real value of a mob. Inflation is controlled, as gold is not generated from thin air but is equivalent to a resource.

### 2. Dynamic Intact Drop Chance: Preservation Coefficient
The chance to get an intact item from a boss or elite mob depends directly on the time taken to kill it.
*   **Elegant Kill (Fast):** If the boss is killed near the "baseline" time (e.g., 1-2 minutes), the chance for an intact drop is maximal. The trophy is in pristine condition.
*   **Prolonged Slaughter (Slow):** With each additional minute, the chance of an intact drop exponentially decays. If you battered the troll chief for 10 minutes, his armor is a hematoma and scrap metal. The intact drop chance nears zero.
*   *Effect:* This encourages players to learn mechanics and kill quickly and cleanly, rather than just "zerging" the boss with DPS.

### 3. Scrap & Smelting (Immersion Drops)
Humanoid enemies in armor always drop **debris** (bent plate, leather scraps, cloth rags).
*   **Smelting:** At the blacksmith, any armor scrap is automatically broken down into the base ingots or materials it was made of (iron, steel, leather). This is the primary source of crafting raw materials.

### 4. The Blueprint Assembly Mechanic
Scrap is fragments of knowledge. By collecting **500 units** of specific scrap from one enemy type, the player can "assemble" them into a **Full Set Blueprint**. This Blueprint is a tradable item that can be studied or sold on the Auction House to crafters.

### 5. Material Flexibility: "Base is Base"
A blacksmith's recipe describes the **construction** of an item, not rigidly fixed materials.
*   **Example:** The "Night Witch Armor" recipe requires "Cloth".
*   **Execution:** The player can craft it from basic linen, but if they have "Eastern Dyed Silk", they can use that instead. The blueprint adapts, and the final item gains bonuses or visual traits of the chosen material.
*   *Effect:* This gives crafters freedom, allows the use of alternative resources, and makes every crafted item unique.

### 6. The Blacksmith: Interface & Regional Styles
The blacksmith window is divided into two tabs:
1.  **Blacksmith's Catalog:** Base items available in this region.
2.  **My Recipes:** Blueprints unlocked by the player.

**Regional & Factional Lock:**
Blacksmiths in different parts of the world use different technologies. You cannot craft a "Curved Demonic Blade" at a blacksmith in a human cathedral. They only forge straight paladin swords. Demonic style requires a blacksmith in the lands of chaos.

### 7. Crafting & Imprinting Process (One-Stop Shop)
1.  Select recipe from "My Recipes".
2.  Select materials (utilizing the "Material Flexibility" rule).
3.  Craft a **Blank** (Заготовка) or a base-quality item. The term "Blank"/"Заготовка" refers only to an item crafted by the blacksmith; mobs drop mangled parts (scrap) for blueprint assembly, not whole items.
4.  **Weapon skill transfer:** When dismantling a quality magic item, its property/skill can be transferred to another item with a loss of quality and a penalty for weapon-type mismatch (e.g., "Poisonous Sting" from a bow: -10% to piercing, -15% to slashing, -25% to blunt). Transfer without quality loss is available only at high ranks of the rare dropped **blacksmith's book**.
5.  **Instant Imprinting:** Embed an "Imprint Scroll" directly in the blacksmith window.