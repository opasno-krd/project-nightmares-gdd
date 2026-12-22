# Система Человечности и Репутации / Humanity & Reputation System

## Русский

### Философия: Репутация — это не цифра, это твоя сущность
В этом мире репутация не сбрасывается по щелчку. Это постепенная потеря или обретение человечности. Высокая репутация делает персонажа визуально здоровым и уважаемым, низкая — превращает его в изгоя, а в крайних случаях — в монстра.

### 1. Шкала Репутации (Диапазон: от +50 до -20)
*   **Праведник (+30 до +50):** Достигается выполнением сложных квестов, убийством ключевых боссов и позитивной социализацией. Открывает доступ к эксклюзивным диалогам, лучшим ценам и уважению NPC.
*   **Гражданин (0 до +29):** Стандартное состояние. Нейтральное отношение мира.
*   **Изгой (-1 до -19):** Подозрительная личность. Стража в столицах не пускает в город (придется пользоваться трущобами или обходными путями). Цены у вендоров выше на 10-15%. Клановые кузнецы и торговцы разговаривают неохотно, предлагая худшие условия.
*   **Искаженный (-20):** Последняя ступень перед пропастью. При достижении **−20** срабатывает **Проклятие Искажения (Форма Демона)**.

### 1.1. Приоритет проверки стражи на входе в город («встречают по одёжке»)
Единая последовательность проверки на входе в город:
1.  **Режим Трущоб (закрытый хаб/данж для нищих):** Пока персонаж в рваных тряпьях из Трущоб и без денег, стража в радиусе входа разворачивает его обратно в закрытую зону Трущоб, пока он не заработает на нормальную одежду (цикл Варгуса за 3 золота).
2.  **Внешний мир:** Как только персонаж одет и вышел в основной мир, на городских воротах работает **проверка репутации** (Изгоев `-1..-19` стража не пускает в столицы).

### 1.2. Механика −20: Проклятие Искажения / Форма Демона
Когда репутация падает до **−20**, персонаж превращается в **Демона** под прямым управлением игрока (осознанная опция для отчаявшихся PK-игроков, а не автоматический «гейм-овер»):
- **Статы:** урон удваивается (`Базовый_урон × 2`), но **броня падает до 0** (все процентные срезы и плоская защита отключаются).
- **Интерфейс:** карта мира и миникарта отключаются. Все вокруг — и мобы, и игроки — отображаются как **красные враждебные цели**. Отмыть карму на мобах нельзя: счётчик репутации заморожен на −20 на всё время формы.
- **Жёсткая изоляция (анти-абуз «карманного Демона»):** при переходе в Форму Демона персонаж автоматически исключается из группы/рейда, не может вступать в группы, не получает исцеление и баффы от других игроков, а городская стража атакует его без предупреждения. Это исключает абуз с «карманным Демоном» под хилом ПК-сквада.
- **Таймер:** если Демона не убьют за **10 минут**, он начинает терять HP (тик каждые 2 сек) и погибает сам по истечении таймера.
- **Смерть и Искупление:** при смерти Демона выпадает **100% надетого оружия** (броня не выпадает — она была поглощена телом в момент превращения). После гибели репутация возвращается на **−19** (персонаж перестаёт быть всеобщим рейдовым боссом), но он получает перманентную метку **«Искупление»**: стандартная отмывка кармы (мобы/квесты/боссы) закрывается навсегда, остаётся только тяжёлое искупление (см. исключение в `06_WORLD/nightmare_dungeons.md`).
- **Выход из формы** только через смерть (в бою или по 10-минутному таймеру). Самостоятельная отмена недоступна.

### 2. Механика "Эскалации Агрессии" (Правило 5 минут)
Система различает "разовую месть" и "серийное гриферство", наказывая последнее с математической жестокостью.
*   **Первое убийство:** Игрок получает **-1 к репутации**. Открывается 5-минутное окно "Эскалации".
*   **Второе убийство (в течение 5 минут):** Если игрок убивает второго персонажа, который **НЕ атаковал его первым** (непровоцированное убийство), штраф составляет **-5 к репутации**.
*   **Третье убийство (в течение 5 минут):** Штраф составляет **-15 к репутации**.
*   **Итог:** Всего 3 неспровоцированных убийства за 5 минут дают **-21 к репутации**. Поскольку порог превращения в Демона составляет -20, это гарантирует мгновенное срабатывание **Проклятия Искажения**.
*   **Исключение (Самооборона):** Если жертва атаковала игрока первой, убийство в ответ не считается "непровоцированным" и **не запускает эскалацию штрафов**. Агрессор вне дуэли в любом случае получает **−1 к репутации** и запуск 5-минутного окна эскалации. Защитник (тот, кто не нападал первым) при победе над агрессором **не получает штрафа** и зарабатывает **+1 к репутации** за «Благородную защиту».
*   **Эффект:** Игрок может "прибить мудака" в цивилизованном обществе, и мир его за это не уничтожит. Но попытка устроить резню на площади приведет к мгновенной потере персонажа и его экипировки. Серийный ПК становится математическим самоубийством.

### 3. Асимметричная Социальная Система (Голосование)
Чтобы поощрять кооперацию, но избежать токсичности, система голосования работает асимметрично:
*   **Палец Вверх (+1):** После успешного прохождения данжа или выполнения квеста в группе, сопартийцы могут "лайкнуть" игрока. Это дает мгновенный +1 к репутации (максимум +3 за данж). Это поощряет помощь и адекватность.
*   **Палец Вниз (Накопительный штраф):** Мгновенного минуса за одно действие нет (чтобы избежать мести за распределение лута). Однако система отслеживает паттерны. Если игрок получает **5 "пальцев вниз" в течение 7 дней** (например, за то, что завел новичка на моба и кикнул его из группы), он автоматически получает **-10 к репутации**. Это ловит серийных гриферов, не наказывая за разовые конфликты.

### 4. Визуальная Деградация и Процветание
Никаких светящихся нимбов или красных имен над головой. Репутация меняет саму модель персонажа:
*   **Высокая репутация:** Персонаж выглядит здоровым, осанка прямая, кожа чистая, движения уверенные. NPC улыбаются при виде него.
*   **Низкая репутация:** Персонаж начинает сутулиться, кожа бледнеет или покрывается грязью, под глазами появляются тени. Он выглядит как усохший, мерзкий тип, которому не доверяют. На уровне -20 черты лица начинают искажаться, предвещая превращение в Демона.

### 5. Источники Репутации
*   **Положительные:** Убийство ключевых боссов, выполнение гильдейских заданий, получение "Ваучера Продажи" (за убийство босса в группе с персонажем не более чем на 5 уровней ниже босса), положительные оценки от сопартийцев.
*   **Отрицательные:** Убийство игроков (накапливается скрыто), серийные жалобы от сопартийцев (накопительный эффект), кража из кланового сундука (если механика будет внедрена).

*   **Правило Первого Удара (First Strike Rule) и Благородная Защита:**
    *   Система четко отслеживает, кто инициировал враждебные действия вне дуэли. Инициатор (агрессор) всегда несет ответственность, даже если жертва дала сдачу.
    *   **Наказание Агрессора:** Если ты напал первым (даже из засады), ты получаешь штраф за ПК (-1 и запуск 5-минутного окна эскалации), независимо от того, как развивался бой.
    *   **Награда Защитника:** Если жертва (которая не атаковала первой) дает отпор и убивает агрессора, она **НЕ получает штрафа**. Более того, она получает **+1 к репутации** за "Благородную защиту" (Noble Defense). Система поощряет тех, кто восстанавливает порядок и наказывает зло, а не тех, кто его сеет.
    *   **Защита от "подстав":** Это полностью исключает тактику, когда грифер слегка задевает сильного игрока, чтобы тот его убил, а затем друзья грифера убивают этого игрока "в отместку". Инициатором боя и носителем флага агрессии остается тот, кто нанес первый урон.
	
---

## English

### Philosophy: Reputation is Not a Number, It's Your Essence
In this world, reputation doesn't reset with a click. It is a gradual loss or gain of humanity. High reputation makes the character visually healthy and respected, while low reputation turns them into an outcast, and in extreme cases, a monster.

### 1. Reputation Scale (Range: +50 to -20)
*   **Righteous (+30 to +50):** Achieved by completing difficult quests, killing key bosses, and positive socialization. Unlocks exclusive dialogues, better prices, and NPC respect.
*   **Citizen (0 to +29):** Standard state. Neutral attitude from the world.
*   **Outcast (-1 to -19):** Suspicious figure. City guards will not let you into capitals (must use slums or backroads). Vendor prices are 10-15% higher. Clan blacksmiths and traders are reluctant to deal with you, offering worse terms.
*   **Distorted (-20):** The final step before the abyss.

### 1.1. Guard Check Priority at the City Entrance ("Clothes Before Reputation")
A unified check sequence at the city entrance:
1.  **Slums Mode (closed hub/dungeon for the poor):** While the character wears the Slums' rags and has no money, the guards within the entrance radius turn them back into the closed Slums zone, until they earn enough for proper clothing (the Vargus cycle for 3 gold).
2.  **Outer World:** Once the character is dressed and has entered the main world, the **reputation check** works at the city gates (Outcasts `-1..-19` are not let into the capitals).

### 1.2. The -20 Mechanic: Curse of Distortion / Demon Form
When reputation falls to **-20**, the character turns into a **Demon** under direct player control (a deliberate option for desperate PK players, not an automatic "game over"):
- **Stats:** damage doubles (`Base_Damage × 2`), but **armor drops to 0** (all percentage cuts and flat defense are disabled).
- **Interface:** the world map and minimap are turned off. Everything around — both mobs and players — is shown as **red hostile targets**. Karma cannot be washed on mobs: the reputation counter is frozen at -20 for the whole duration of the form.
- **Hard Isolation (anti-abuse of the "pocket Demon"):** upon entering Demon Form the character is automatically removed from the party/raid, cannot join groups, receives no healing or buffs from other players, and city guards attack on sight without warning. This excludes the abuse of a "pocket Demon" kept alive under the heals of a PK squad.
- **Timer:** if the Demon is not killed within **10 minutes**, it begins losing HP (a tick every 2 sec) and dies on its own when the timer expires.
- **Death and Expiation:** on death the Demon drops **100% of equipped weapons** (armor does not drop — it was absorbed by the body at the moment of transformation). After death reputation returns to **-19** (the character stops being a world raid boss), but they receive a permanent **"Expiation"** mark: standard karma washing (mobs/quests/bosses) is closed forever, leaving only the hard path of atonement (see the exception in `06_WORLD/nightmare_dungeons.md`).
- **Exiting the form** is only possible through death (in combat or via the 10-minute timer). Self-cancel is unavailable.

### 2. "Escalation of Aggression" Mechanic (The 5-Minute Rule)
The system distinguishes between "one-time revenge" and "serial griefing", punishing the latter with mathematical cruelty.
*   **First Kill:** Player receives **-1 Reputation**. A 5-minute "Escalation" window opens.
*   **Second Kill (within 5 minutes):** If the player kills a second character who **DID NOT attack them first** (unprovoked kill), the penalty is **-5 Reputation**.
*   **Third Kill (within 5 minutes):** The penalty is **-15 Reputation**.
*   **Total:** Just 3 unprovoked kills in 5 minutes result in **-21 Reputation**. Since the Demon transformation threshold is -20, this guarantees the instant triggering of the **Curse of Distortion**.
*   **Exception (Self-Defense):** If the victim attacked the player first, killing them in return is not considered "unprovoked" and does not trigger the escalating penalties. The aggressor outside a duel always receives **-1 Reputation** and starts the 5-minute escalation window. The defender (the one who did not attack first), upon killing the aggressor, **receives no penalty** and earns **+1 Reputation** for "Noble Defense".
*   **Effect:** A player can "punish a jerk" in civilized society without the world destroying them. However, attempting a massacre in the town square will result in instant character and gear loss. Serial PK becomes mathematical suicide.

### 3. Asymmetric Social System (Voting)
To encourage cooperation while avoiding toxicity, the voting system works asymmetrically:
*   **Thumbs Up (+1):** After a successful dungeon or quest, party members can "like" a player. This gives an instant +1 reputation (max +3 per dungeon). This rewards helpfulness.
*   **Thumbs Down (Cumulative Penalty):** There is no instant minus for a single action (to prevent revenge over loot distribution). However, the system tracks patterns. If a player receives **5 "thumbs down" within 7 days** (e.g., for luring a newbie to a mob and kicking them), they automatically receive **-10 reputation**. This catches serial griefers without punishing one-off conflicts.

### 4. Visual Degradation & Flourishing
No glowing halos or red names over heads. Reputation changes the character model itself:
*   **High Reputation:** The character looks healthy, posture is straight, skin is clear, movements are confident. NPCs smile at them.
*   **Low Reputation:** The character begins to slouch, skin pales or gets dirty, dark circles appear under the eyes. They look like a withered, creepy person who is not to be trusted. At -20, facial features begin to distort, foreshadowing the transformation into a Demon.

### 5. Reputation Sources
*   **Positive:** Killing key bosses, completing guild quests, receiving a "Sale Voucher" (for killing a boss in a party with a character no more than 5 levels below the boss), positive ratings from party members.
*   **Negative:** Killing players (accumulates secretly), serial reports from party members (cumulative effect), stealing from the clan vault (if implemented).

*   **The First Strike Rule & Noble Defense:**
    *   The system strictly tracks who initiated hostile actions outside of a duel. The initiator (aggressor) always bears responsibility, even if the victim fights back.
    *   **Aggressor's Penalty:** If you attack first (even from an ambush), you receive the PK penalty (-1 and triggering the 5-minute escalation window), regardless of how the fight unfolds.
    *   **Defender's Reward:** If the victim (who did not attack first) fights back and kills the aggressor, they receive **NO penalty**. Furthermore, they gain **+1 Reputation** for "Noble Defense". The system rewards those who restore order and punish evil, not those who sow it.
    *   **Anti-Bait Protection:** This completely eliminates the tactic where a griefer slightly damages a high-level player to get killed, allowing the griefer's friends to then kill that player "in retaliation". The initiator of combat and the bearer of the aggression flag remains the one who dealt the first damage.