# Открытые вопросы / Open Questions

Вопросы для плейтестов и вертикального среза (vertical slice). Каждый пункт — гипотеза, которую нужно подтвердить или опровергнуть цифрами, а не мнением.

## Русский

### 1. Калибровка суточных лимитов Уз (Bonds Daily Caps)

- **30-й день сервера:** какой суточный кап на пару игроков (400g / 650g / 900g) душит RMT-сетки, но не ломает честную экономику дуо и гильдий? Порог «боли» для ботоводов — время прогрева аккаунта; порог «боли» для честных игроков — сколько раз в день приходится останавливать передачу.
- **90-й день сервера:** как деградирует ценность золота при накоплении у хай-левелов? Нужно ли поднимать кап на 30% после первого месяца, или оставить жёстким (анти-инфляция)?
- **Измерение:** логировать не только «сколько золота передано», но и «сколько пар упёрлось в кап и не смогло завершить сделку». Если >15% честных пар упираются — кап завышен.

### 2. Оптимизация сетевой репликации кувырков и хитбоксов в масс-PvP 65×65

- **Тикрейт инстансов 30–60 Гц:** какой минимальный тикрейт даёт неотличимые от оффлайна тайминги i-frames при 65 игроках в одной зоне? Проверять на 30 Гц (экономия CPU) против 60 Гц (эталон).
- **Репликация кувырка:** что реплицировать — факт «кувырок начат» (1 бит) + серверный таймер, или полный вектор позиции? Первый вариант дешевле, но ломается при десинхронизации клиента и сервера на 1–2 кадра.
- **Хитбоксы в масс-PvP:** при 65×65 сколько одновременных коллизий выдерживает сервер до просадки кадра? Нужен бюджет: не более N активных хитбоксов на тик, остальное — очередь на следующий тик.
- **Критерий успеха:** на 60 Гц разница между серверным и клиентским i-frame окном ≤ 1 кадра; на 30 Гц ≤ 2 кадров. Больше — не пускать в релиз.

### 3. Кривая времени боя (TTK) на уровнях 40–55

- **Целевой TTK:** какой диапазон «время до смерти» (в секундах) ощущается честным на 40-м, 50-м и 55-м уровне при равных билдах? Гипотеза: 6–8 сек на 40-м, 8–10 сек на 55-м (плато).
- **Плато 55–64:** не ломают ли его клановые баффы (+5%..+10% HP/урона в PvE), если игрок зайдёт в PvP-зону сразу после данжа? Нужен тест: бафф отключается мгновенно или с задержкой (grace period 3 сек)?
- **Кривая, а не ступень:** TTK должен расти плавно, а не прыгать на 55-м уровне. Проверять каждые 5 уровней (40/45/50/55), а не только на границах.

### 4. Точные тайминги для получения целой сабли Капитана Пирата

- **Окно дропа:** целая сабля падает только с Капитана Пирата (босс `06_WORLD/bosses/boss_captain_pirate.md`). Какой тайминг убийства босса даёт 100% шанс дропа целой (не скрап) версии — первые 30 сек боя, фаза 2, или последний удар в «Классике»?
- **Окно P2P:** целая сабля свободна для трейда первые 24 часа. Успевает ли группа из 3 человек (1 убийца + 2 лайкера) продать 3 сабли за 24 часа при суточном капе Уз 400g/пара? Если нет — кап душит не RMT, а честный дроп.
- **Ваучер Наставника:** соло-игрок ваучер не получает (осознанный рычаг). Сколько % плейтестов должны показать, что группа с новичком реально выгоднее соло — иначе рычаг не работает, а просто раздражает.

## English

### 1. Bonds Daily Caps Calibration (Day 30 vs Day 90)

- **Day 30 of the server:** which daily cap per player pair (400g / 650g / 900g) throttles RMT networks without breaking honest duo/guild economy? The "pain" threshold for bot operators is account warm-up time; the pain threshold for honest players is how many times per day they must stop a transfer.
- **Day 90 of the server:** how does gold value degrade as high-levels hoard it? Should the cap be raised by 30% after the first month, or stay hard (anti-inflation)?
- **Measurement:** log not only "how much gold was transferred" but also "how many pairs hit the cap and could not finish a deal". If >15% of honest pairs hit the cap, the cap is too low.

### 2. Netcode Replication of Rolls & Hitboxes (Mass PvP 65×65)

- **Instance tickrate 30–60 Hz:** what minimum tickrate gives offline-indistinguishable i-frame timings with 65 players in one zone? Test 30 Hz (CPU savings) vs 60 Hz (benchmark).
- **Roll replication:** replicate the fact "roll started" (1 bit) + a server timer, or the full position vector? The first is cheaper but breaks on a 1–2 frame client/server desync.
- **Hitboxes in mass PvP:** at 65×65 how many simultaneous collisions does the server sustain before a frame drop? Budget: no more than N active hitboxes per tick, the rest queued to the next tick.
- **Success criterion:** at 60 Hz the server vs client i-frame window difference is ≤ 1 frame; at 30 Hz ≤ 2 frames. Anything higher does not ship.

### 3. TTK (Time-to-Kill) Curve at Levels 40–55

- **Target TTK:** what "time to death" range (in seconds) feels fair at level 40, 50, and 55 with equal builds? Hypothesis: 6–8 sec at 40, 8–10 sec at 55 (plateau).
- **55–64 plateau:** do clan buffs (+5%..+10% HP/damage in PvE) break it if a player walks into a PvP zone right after a dungeon? Test: does the buff turn off instantly or with a 3-sec grace period?
- **Curve, not a step:** TTK must rise smoothly, not jump at level 55. Check every 5 levels (40/45/50/55), not only at the boundaries.

### 4. Exact Timings for the Captain's Saber (Intact Drop)

- **Drop window:** the intact saber drops only from the Captain Pirate boss (`06_WORLD/bosses/boss_captain_pirate.md`). Which boss-kill timing gives a 100% chance of the intact (not scrap) version — first 30 sec of the fight, Phase 2, or the final blow in "Classic"?
- **P2P window:** the intact saber is freely tradable for the first 24 hours. Can a 3-person group (1 killer + 2 likers) sell 3 sabers within 24 h at a 400g/day Bonds cap per pair? If not, the cap throttles honest drops, not RMT.
- **Mentor Voucher:** a solo player does not receive the voucher (a deliberate social lever). What % of playtests must show that a group with a newcomer is actually more profitable than solo — otherwise the lever does not work, it just annoys.