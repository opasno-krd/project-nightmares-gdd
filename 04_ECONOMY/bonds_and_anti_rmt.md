# Система Уз и Защита Экономики / Bonds System & Anti-RMT

## Русский

### Философия: Доверие зарабатывается временем
Система «Уз» (Bonds) поощряет настоящую социализацию и совместную игру. Лимиты на передачу ресурсов растут пропорционально времени, проведенному вместе, делая RMT (Real Money Trading) и ботоводство экономически невыгодными из-за колоссальных затрат времени.

### 1. Уровни Уз и Прогрессивные Лимиты (Trust Levels & Limits)
Отношения начинаются с 0 уровня. Лимит передачи золота в прямом трейде растет не рывками, а плавно, поощряя долгосрочное сотрудничество.

*   **Уровень 0 (Знакомые):** Добавлены в друзья. 
    *   *Лимит золота:* **0g**. Прямой трейд и посылки запрещены.
*   **Уровень 1 (Соратники):** Достигается после **4 часов** совместной игры в пати + убийство **1 босса**.
    *   *Лимит золота:* Базовые **150g** в сутки.
    *   *Разблокировка:* Открывает прямой трейд.
*   **Уровень 2 (Побратимы):** Достигается после **12 часов** совместной игры в пати + убийство **3 боссов**.
    *   *Лимит золота:* 150g (база) + 250g (бонус за 12 часов) = **400g**. Это **дневной кап на пару игроков (в сутки)**, а не лимит «за одну сделку»: после исчерпания 400g в текущий день новые передачи золота между этой парой блокируются до следующего суточного цикла.
    *   *Разблокировка:* Открывает систему Посылок (Почта). Можно отправить сообщение + вложение (макс. 10 ед. ресурсов/расходников, без брони/оружия/книг). Лимит: 3 непрочитанных сообщения.
*   **Уровень 3 и далее (Ветераны):** За каждые последующие **12 часов** совместного PvE лимит увеличивается еще на **+250g**.
    *   *Пример:* 24 часа = 650g, 36 часов = 900g и так далее.
    *   *Все лимиты Уз — суточные:* каждый указанный порог (150g, 400g, 650g, 900g и далее) действует как **дневной кап на пару игроков**, а не как разовый лимит на одну операцию. Счётчик пары сбрасывается раз в сутки.
    *   *Эффект:* RMT-шник вынужден тратить десятки часов на "прогрев" аккаунта ради копеечной передачи, что убивает рентабельность ботов. Честные игроки получают удобный инструмент для общих нужд гильдии или дуо.

### 2. Правила Прямого Трейда (Direct Trade)
*   **Мгновенная привязка (Hard Bind):** Любой предмет, переданный через прямой P2P-трейд, мгновенно и навсегда получает статус **Account Bound** (привязка к аккаунту, не к персонажу).
    *   *Золото привязано к персонажу:* золото **нельзя положить в Общий сундук аккаунта** и **нельзя выбросить на землю**. Это закрывает два главных канала перелива: «положил на твинка через общий сундук» и «выбросил в укромном месте → релог → поднял другим персонажем». Передача золота возможна только через прямой трейд/почту в пределах суточного капа Уз.
    *   *Общий сундук аккаунта — только для вещей, и все они Account Bound:* любая вещь, положенная в Общий сундук аккаунта, получает статус **Account Bound** — её **нельзя продать** ни на аукционе, ни в P2P-трейде (только носить твинками или разобрать на скрап). Это касается и вещей, купленных на аукционе: попав в Общий сундук, они теряют право на перепродажу.
    *   *Твинки:* Вещь можно свободно передавать на своих твинков через Общий Сундук аккаунта (Shared Vault).
    *   *Дальнейшие сделки:* Полностью невозможны. Единственный выход — **разбор на запчасти (скрап)**.
    *   *Важно:* Никакие Ваучеры продажи не могут снять эту привязку.

### 3. Первые 24 часа (без Ваучера)
Торговля целыми вещами (исключая материалы, расходники, рецепты, скрап и книги) подчиняется правилу 24 часов:

*   **Первые 24 часа после дропа:** Вещь не имеет привязок. Доступен прямой P2P-трейд или выставление на аукцион **без Ваучера**.
*   **Срок лота на аукционе:** **7 суток** (для целых вещей).
*   **По истечении 24 часов:** Вещь получает статус **«Частичная привязка»** (жёлтый замочек в UI). P2P-трейд закрывается. Продажа на аукционе возможна только при использовании **Ваучера продажи**.
*   **Ваучер продажи:** Выдаётся игроку-убийце (уровень самого убийцы не важен), если он убивает босса в группе с персонажем, чей уровень **не более чем на 5 уровней ниже уровня босса**. Ваучер снимает жёлтый замок для выставления старой вещи на аукцион.
    *   *Ваучер Наставника — только за реальную помощь:* соло-игрок, убивший босса в одиночку (без низкоуровневого напарника в группе), **ваучер не получает**. Это осознанный социальный рычаг: награда выдаётся только за помощь новичкам, а не за соло-фарм. Одиночки не остаются без наград за босса вообще (дроп и золото идут как обычно), но именно Ваучер продажи — это плата за социализацию.
*   **Налог:** Аукционный дом забирает **5–15%** от итоговой суммы. Это делает массовый трансфер золота через аукцион математически убыточным.
*   **Защита от Лаундринга (Median Check):** Если цена лота превышает медианную рыночную цену за последние 6 часов на 250% и более, система либо блокирует лот, либо применяет к нему **налог 90%**.
*   **Метка «Коммерческий»:** Предметы, купленные на аукционе, можно перепродавать на аукционе (с повторным налогом), но их **запрещено передавать через прямой трейд**, чтобы разорвать цепочку отмывания золота.

### 4. Клановая казна и анти-RMT (второй экономический контур)
Клановая казна — второй экономический контур, полностью изолированный от прямой выдачи золота на руки игрокам: казна не может выдать золото персонажу напрямую (исключает слив средств на альтов и RMT через казну). Средства казны тратятся исключительно на содержание Родового гнезда (стрелы, расходники, починка оборудования) и на оптовую закупку материалов для крафта из городских пулов — пулы формируются из скрапметалла и сырья, реально сданного городским вендорам новичками и игроками. Закупленная партия доставляется в Родовое гнездо физическим клановым караваном по открытому миру (с риском перехвата в PvP-зоне).

### 4. Clan Treasury & Anti-RMT (Second Economic Contour)
The clan treasury is the second economic contour, fully isolated from direct gold payouts to players: the treasury cannot issue gold to a character directly (this excludes draining funds to alts and RMT through the treasury). Treasury funds are spent exclusively on the upkeep of the Noble House (arrows, consumables, equipment repairs) and on wholesale purchase of crafting materials from city pools — the pools are formed from scrap metal and raw materials actually sold to city vendors by newcomers and players. The purchased batch is delivered to the Noble House by a physical clan caravan across the open world (with the risk of interception in a PvP zone).

---

### Philosophy: Trust is Earned Through Time
The "Bonds" system encourages genuine socialization and co-op play. Resource transfer limits grow proportionally to the time spent together, making RMT (Real Money Trading) and botting economically unviable due to massive time costs.

### 1. Bond Levels & Progressive Limits
Relationships start at Level 0. The gold transfer limit in direct trade grows smoothly, rewarding long-term cooperation.

*   **Level 0 (Acquaintances):** Added as friends.
    *   *Gold Limit:* **0g**. Direct trade and parcels are disabled.
*   **Level 1 (Comrades):** Achieved after **4 hours** of shared party play + killing **1 boss**.
    *   *Gold Limit:* Base **150g** per day.
    *   *Unlocks:* Direct Trade.
*   **Level 2 (Blood Brothers):** Achieved after **12 hours** of shared party play + killing **3 bosses**.
    *   *Gold Limit:* 150g (base) + 250g (12h bonus) = **400g**. This is a **daily cap per player pair (per 24h)**, not a "per transaction" limit: once 400g is exhausted on the current day, further gold transfers between that pair are blocked until the next daily cycle.
    *   *Unlocks:* Parcel System (Mail). Can send a message + attachment (max 10 units of resources/consumables, no armor/weapons/books). Limit: 3 unread messages.
*   **Level 3+ (Veterans):** For every subsequent **12 hours** of co-op PvE, the limit increases by **+250g**.
    *   *Example:* 24 hours = 650g, 36 hours = 900g, and so on.
    *   *All Bonds caps are daily:* every listed threshold (150g, 400g, 650g, 900g and beyond) acts as a **daily cap per player pair**, not a one-operation limit. The pair counter resets once per day.
    *   *Effect:* An RMT operator is forced to spend dozens of hours "warming up" an account for a meager transfer, destroying bot profitability. Honest players get a convenient tool for guild or duo needs.

### 2. Direct Trade Rules
*   **Instant Binding (Hard Bind):** Any item transferred via direct P2P trade instantly and permanently receives the **Account Bound** status (bound to the account, not the character).
    *   *Gold is character-bound:* gold **cannot be placed into the account Shared Vault** and **cannot be dropped on the ground**. This closes the two main laundering channels: "stash on an alt via the shared vault" and "drop in a secluded spot → relog → pick up with another character". Gold transfers are only possible via direct trade/mail within the daily Bonds cap.
    *   *Shared Vault is for items only, and everything there is Account Bound:* any item placed into the account Shared Vault receives the **Account Bound** status — it **cannot be sold** on the auction house or in P2P trade (only worn by alts or dismantled for scrap). This includes auction-bought items: once they enter the Shared Vault, they lose resale rights.
    *   *Alts:* The item can be freely transferred to your alts via the account Shared Vault.
    *   *Further deals:* Fully impossible. The only way out is **dismantling for parts (scrap)**.
    *   *Note:* No Sale Vouchers can remove this bind.

### 3. First 24 Hours (without Voucher)
Trading whole items (excluding materials, consumables, recipes, scrap, and books) follows the 24-hour rule:

*   **First 24 hours after drop:** The item has no binds. Direct P2P trade or auction listing **without a Voucher** is available.
*   **Auction listing duration:** **7 days** (for whole items).
*   **After 24 hours:** The item receives the **"Partial Bind"** status (yellow lock in UI). P2P trade closes. Auction sale is possible only with a **Sale Voucher**.
*   **Sale Voucher:** Granted to the killing player (the killer's own level does not matter) if they kill a boss in a party with a character whose level is **no more than 5 levels below the boss level**. The voucher removes the yellow lock for listing an old item on the auction.
    *   *Mentor Voucher — only for real help:* a solo player who kills a boss alone (without a low-level companion in the party) **does not receive the voucher**. This is a deliberate social lever: the reward is granted only for helping newcomers, not for solo farming. Solo players are not left without boss rewards altogether (drops and gold proceed as usual), but the Sale Voucher specifically is the price of socialization.
*   **Tax:** The Auction House takes a **5–15%** cut. This makes mass gold transfer via auction mathematically unprofitable.
*   **Anti-Laundering Protection (Median Check):** If a listing price exceeds the 6-hour median market price by 250% or more, the system either blocks the listing or applies a **90% tax**.
*   **"Commercial" Tag:** Items bought on the auction house can be resold on the auction house (with the tax applied again), but they **cannot be transferred via direct trade**, breaking the gold laundering chain.
