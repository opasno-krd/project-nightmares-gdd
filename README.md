# Project Nightmares: Game Design Document

## Паспорт проекта / Project Scope

**Жанр и референсы / Genre & References:** Hardcore Isometric MMORPG / Tactical Action-RPG (*Albion Online × No Rest for the Wicked × Lineage 2*).

**Масштаб и сетевая модель / Scale & Network Model:** единый шард открытого мира, городов и экономики (целевой CCU: 2 000–3 000 игроков) + выделенные инстанс-серверы с повышенным тикрейтом (30–60 Гц) для боссов и Разломов кошмаров — гарантия точных таймингов кувырков, i-frames и локализации ударов.

**Платформа и стек / Platform & Stack:** PC (Windows), клиент на Unreal Engine 5 + гибридный бэкенд (C++/Go под мир и экономику + UE5 Dedicated Instances).

**Питч (High Concept) / Pitch:** мрачная изометрическая MMORPG с элементами психологического хоррора, где выбор класса определяется экономикой, боевая математика строится на физике брони и таймингах без «пианино» скиллов, а защита от RMT вшита в саму архитектуру торговли.

---

**Автор:** @overmind_krd (tg) | **Роль:** Systems / Combat / Economy Game Designer  
**Движок:** Unreal Engine 5 (Concept) | **Локация:** Россия (Remote / Relocation)

**Для лидов и продюсеров / For Leads & Producers:** [Системная выжимка на 2 минуты / 2-Minute Executive Summary](EXECUTIVE_SUMMARY.md)

## Русский

### О проекте

Дизайн-документ хардкорной изометрической Action-RPG с элементами психологического хоррора. В основе лежат взаимосвязанные системные механики без «пианино» в управлении, где защита от RMT и токсичности строится через экономическую невыгодность нарушений, а не через костыли и запреты.

### Структура репозитория

- [**01_PHILOSOPHY**](01_PHILOSOPHY/) — базовые принципы дизайна, дефицит ресурсов и баланс.
- [**02_COMBAT**](02_COMBAT/) — физическая и магическая матрица урона, локализация попаданий, алхимия, ИИ мобов.
- [**03_PROGRESSION**](03_PROGRESSION/) — путь Странника от деревни до реликвий (1–65 ур.), книги навыков и респек.
- [**04_ECONOMY**](04_ECONOMY/) — система Уз (анти-RMT), правило 24 часов, ваучеры наставника, клановые караваны.
- [**05_CRAFTING**](05_CRAFTING/) — дроп скрапом, сборка чертежей, региональные кузнецы и перенос свойств.
- [**06_WORLD**](06_WORLD/) — лор, религии, социальный фильтр Трущоб, репутация, логистика и три уникальных босса.
- [**07_UI_UX**](07_UI_UX/) — сеточный инвентарь, анатомическое меню книг (6 слотов + Реликвия) и индикация статусов.
- [**08_TECH**](08_TECH/) — архитектура UE5, серверная логика и оптимизация.
- [**APPENDIX**](APPENDIX/) — нарративный старт Странника, баланс экипировки и эндгейм-реликвии.

Корневые файлы:
- [**EXECUTIVE_SUMMARY.md**](EXECUTIVE_SUMMARY.md) — концентрированная системная выжимка GDD для лидов и продюсеров (2 минуты чтения).
- [**OPEN_QUESTIONS.md**](OPEN_QUESTIONS.md) — открытые вопросы для плейтестов и вертикального среза (кап Уз на 30-й/90-й день, репликация кувырков и хитбоксов, кривая TTK, тайминги сабли Капитана).

### Ключевые механики

- **Экономический выбор пути на старте:** Все начинают одинаково как Странники. В родной деревне герой получает старый ржавый нагрудник деда (даёт +20% к снижению входящего физ. урона, но −20% к собственному физ. урону и −10% к скорости) и сам решает свою судьбу: продать его в сельпо за стартовый капитал на вступление в Гильдию Магов или разобрать на заклёпки и перековать в качественную сталь.
- **Честная анти-RMT экономика:** Лимиты на передачу золота растут от времени совместной игры в пати. Целые вещи свободны для трейда первые 24 часа, после чего получают частичную привязку и выставляются на 7-дневный аукцион только через Ваучер Наставника. Запрещённые книги навыков 30+ уровня не продаются в городах — за ними нужно идти на тракт к странствующим торговцам в открытую PvP-зону.
- **Физическая боевая матрица:** Урон, шанс попадания и пробитие зависят от связки типа оружия и материала брони (ткань, кожа, латы) с локализацией по зонам тела. Дробящее оружие накапливает кинетический перегруз до сбития с ног, яд расходует заряды только при ударах по плоти, а некромантия бьёт честным физическим уроном костей и черепов.
- **Транспорт и логистика:** Внутри городов полёты запрещены — между вокзалами ходят повозки. Личный межгородской транзит — это платный телепорт персонажа от вокзала до вокзала (фиксированная плата), без сброса груза в склад и без ограничений на личный рюкзак; экономическое трение и риски живут во втором (клановом) контуре — оптовые закупки казной клана и клановые караваны по открытому миру. Планерные вышки стоят в дикой природе и высаживают в фарм-зоны со случайным разбросом, но латникам прыжки с них недоступны. Переезд склада между городами требует аренды вьючной лошади и охраны.
- **Репутация и последствия:** Серийные убийцы игроков быстро скатываются в статус Искажённых с потерей экипировки, а честная самооборона поощряется. Неоплата аренды жилья в реальном времени выселяет персонажа в закрытые Трущобы, откуда придётся выкупаться трудом.

### Об авторе

Системный геймдизайнер с фокусом на взаимосвязанных экономических циклах, физической логике боя и социальных механиках без искусственных ограничений. Документ показывает полный цикл проектирования систем от концепта и нарративной подводки до расчётных формул под Unreal Engine 5.

## English

### About the Project

A Game Design Document for a hardcore isometric Action-RPG with psychological horror elements. The project is built around interconnected systemic mechanics without "piano-key" hotbars, where anti-RMT protection and social behavior are driven by economic disincentives rather than artificial restrictions.

### Repository Structure

- [**01_PHILOSOPHY**](01_PHILOSOPHY/) — core design pillars, resource scarcity, and balance philosophy.
- [**02_COMBAT**](02_COMBAT/) — physical and magical damage matrix, hit localization, alchemy, and mob AI.
- [**03_PROGRESSION**](03_PROGRESSION/) — the Wanderer's journey from village to relics (lvl 1–65), skill books, and respec.
- [**04_ECONOMY**](04_ECONOMY/) — the Bonds system (anti-RMT), 24-hour trade rule, mentor vouchers, and clan caravans.
- [**05_CRAFTING**](05_CRAFTING/) — scrap-based drops, blueprint assembly, regional blacksmiths, and property transfer.
- [**06_WORLD**](06_WORLD/) — lore, religions, the Slums social filter, reputation, traversal, and three unique bosses.
- [**07_UI_UX**](07_UI_UX/) — grid inventory, anatomical skill book menu (6 body slots + Relic), and status indicators.
- [**08_TECH**](08_TECH/) — UE5 architecture, authoritative server logic, and optimization.
- [**APPENDIX**](APPENDIX/) — Wanderer narrative intro, equipment balance, and endgame relics.

Root files:
- [**EXECUTIVE_SUMMARY.md**](EXECUTIVE_SUMMARY.md) — condensed system-level GDD digest for leads and producers (2-minute read).
- [**OPEN_QUESTIONS.md**](OPEN_QUESTIONS.md) — open questions for playtests and the vertical slice (Bonds daily caps on day 30/90, roll/hitbox replication, TTK curve, Captain's saber timings).

### Core Mechanics

- **Economic Class Choice at Start:** Everyone begins equally as Wanderers. In their home village, the hero inherits a rusty, incomplete grandfather's chestplate (granting +20% incoming physical damage reduction, but −20% own physical damage and a −10% speed penalty) and chooses their path through the economy: sell it at the village general store for starting capital to join the Mage Guild, or dismantle it for rivets and reforge it into quality steel.
- **Self-Regulating Anti-RMT Economy:** Gold transfer limits scale with shared party playtime. Intact gear is freely tradable for the first 24 hours, after which it becomes partially bound and can only be listed on the 7-day auction using a Mentor Voucher. Forbidden 30+ skill books cannot be sold in cities — players must seek out wandering traders on open-world roads in PvP zones.
- **Physical Combat Matrix:** Damage, hit chance, and penetration depend on the interaction between weapon type and armor material (cloth, leather, plate) with body-part hit localization. Blunt weapons build up kinetic overload leading to a knockdown, weapon poisons consume charges only on flesh hits, and necromancy deals physical bone and skull damage.
- **Transit & Logistics:** Gliding is prohibited inside city walls — wagons provide station-to-station transit between cities. Personal intercity transit is a paid character teleport from station to station (a fixed fee), with no cargo dump into a warehouse and no restrictions on the personal backpack; the economic friction and risks live in the second (clan) contour — the clan treasury's wholesale purchases and clan caravans across the open world. Glider towers stand in the wilderness and drop players into farming zones with random scatter, though plate wearers cannot use them. Relocating storage between cities requires renting a pack horse and hiring an escort.
- **Reputation & Consequences:** Serial player killers rapidly degrade into the Distorted state with gear loss on death, while lawful self-defense is rewarded. Failing to pay housing rent in real time evicts the character into the closed Slums zone, where they must work their way back out.

### About the Author

Systems Game Designer focused on interconnected economic loops, physically grounded combat systems, and emergent social mechanics without artificial guardrails. This document demonstrates full-cycle system design from concept and narrative onboarding to calculation formulas ready for Unreal Engine 5 implementation.
