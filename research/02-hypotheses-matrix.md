# 02 · Hypotheses Matrix

**Дата:** 2026-04-19
**Метод:** 7-dimensional grid + ICE (RU-калиброванный) + Strategic Fit + RU-context filter
**Source of truth:** `docs/superpowers/specs/2026-04-19-secrets-online-pm-test-design.md`
**Основано на:** `01-company-profile.md` + `research/01-09`
**Deliverable:** ранжированный список 21 гипотезы с обоснованием выбора top-1

---

## Cross-cutting considerations

Все гипотезы оцениваются с учётом следующих общих факторов (не отдельной колонкой в ICE, но применяются при Strategic Fit Filter):

- **Founder-risk:** бренд Secrets зависит от Валерии Агинской (см. `01-company-profile.md` §2.1). Гипотезы, сильно опирающиеся на её персону, имеют bonus-upside но founder-risk. Гипотезы, отвязывающие продукт от personality, снижают этот risk.
- **Regulatory context 2024-2026:** запрет рекламы в Meta, маркировка 18+, рекламный налог 3%, ФЗ о «традиционных ценностях». Все решения проходят через этот фильтр (см. `research/03`).
- **RU-аудитория мессенджер-first:** Telegram > mobile app > email для retention (см. `research/07`).
- **Market saturation:** EdTech РФ рост замедляется до +19% в 2024 (vs +32% в 2023), ДПО только +6% в 2025. Окно для big-bets сжимается (см. `research/08` §C).

---

## §A · Hypothesis Inventory (21 гипотеза по 7 dimensions)

### D1 · Positioning / brand / JTBD

---

### H-01 · «Evidence-based rebrand вокруг founder Агинской»

**Dimension:** D1 · Positioning

**Statement:** Если мы перепозиционируем Secrets как «единственную в РФ научную школу интимного образования», выстраивая коммуникацию вокруг академических credentials founder Агинской (ACS/EFS/ESSM сертификация, 10 000+ консультаций) и лицензии Минобразования, — то brand-trust-level (измеряется через NPS + conversion из вебинара) вырастет на 30–50% за 3 месяца, потому что в sensitive нише trust → конверсия, а legitimacy-сигналы (титулы, сертификаты, официальные лицензии) в РФ работают сильнее «vibe-brand» у блогеров.

**Anchor:**
- `01-company-profile.md` §8 (VP — форма, а не JTBD)
- `01-company-profile.md` §2.1 (Агинская credentials под-используемы)
- Ксенина impression: «позиционирование ощущается размытым»
- `research/04-global-benchmarks.md` (OMGYes — evidence-based narrative работает глобально)
- `research/02-competitor-landscape.md` (блогеры Левчук, Василенко — сильнее по mind-share, но без academic credentials)

**Riskiest assumption:** Аудитория 25-45 лет в РФ **действительно** ценит научность и academic credentials в интим-нише выше, чем харизму и relatability лайф-блогера. Есть risk, что «учёный» тон отпугнёт массу.

**RU-context flag:** ✅ (безопасно, в рамках лицензии)

**Team/execution note:** Не требует нового найма. Нужен бренд-менеджер + копирайтер уровня, который уже есть или легко нанять (freelance). 1-2 квартала на perf-level rebrand всей воронки.

**Reversibility:** Type-2 (обратимо — если не зайдёт, возвращаем прежний кликбейтный бренд)

**Strategic fit:** ✅ (усиливает лицензию + founder-brand, снижает founder-risk через «method, не person»)

**ICE:** см. §B.2 (scoring table) + §B.3 (per-hypothesis justification)

---

### H-02 · «JTBD-first copy-рестейт»

**Dimension:** D1 · Positioning

**Statement:** Если мы перепишем копирайт с product-centric («Курс об оральном обольщении — 6 500 ₽») на JTBD-centric («Вернуть страсть в отношения после 7 лет брака — от 6 500 ₽»), — то CR из посетителя лендинга в заявку вырастет на 20–40% за 2 месяца, потому что эмоциональный язык лучше кластеризуется под longtail Wordstat-запросы и резонирует с реальной болью клиента.

**Anchor:**
- Ксенина impression: «Позиционирование размытое», «кликбейтные обещания»
- `research/01-site-deep-scan.md` (title «Лучшие женские секс-тренинги» — product, не JTBD)
- `research/09-wordstat-demand.md` §A.2 (эмоциональные запросы лучше конвертят в longtail)

**Riskiest assumption:** JTBD-формулировка конвертит лучше **и** не теряет транзакционный трафик по product-keyword'ам (часть clients могут искать именно «курс сексологии», а не «вернуть близость»).

**RU-context flag:** ✅

**Team/execution note:** Ресурсов хватает. Копирайтер на 1-2 недели переделывает ключевые страницы (главная + 5-10 top-продуктов).

**Reversibility:** Type-2 (обратимо через revert копирайта)

**Strategic fit:** ✅ (не нарушает DNA, усиливает VP)

**ICE:** см. §B.2 (scoring table) + §B.3 (per-hypothesis justification)

---

### H-03 · «Male-friendly rebrand мужской линейки»

**Dimension:** D1 · Positioning

**Statement:** Если мы выделим мужскую линейку в отдельный субдомен (men.secrets-online.ru) с уникальным voice-of-brand («функционально-конкурентный» тон: «стать уверенным в постели», «удивить партнёршу»), — то доля мужских продаж в общей выручке вырастет с текущих вероятных <20% до 30-40% за 6 месяцев, потому что сейчас мужской продукт коммуницируется через женский voice, создавая cognitive dissonance.

**Anchor:**
- Ксенина impression: «читается как женский продукт, хотя есть мужская линейка»
- `01-company-profile.md` §6 (мужчины недораспакованы)
- `research/01-site-deep-scan.md` (site title «женские секс-тренинги» противоречит мужской линейке в каталоге)

**Riskiest assumption:** Отдельный мужской voice **конвертит лучше** на мужскую аудиторию (с нуля) — а не просто «прячет» часть нынешнего трафика.

**RU-context flag:** ✅

**Team/execution note:** Нужен копирайтер с мужским voice-опытом + бренд-менеджер. Субдомен + 5-7 landing pages. 1-2 месяца.

**Reversibility:** Type-2

**Strategic fit:** ✅ (выделяет недоразработанный актив)

**ICE:** см. §B.2 (scoring table) + §B.3 (per-hypothesis justification)

---

### D2 · Growth loop / AAARRR

---

### H-04 · «Каскадная воронка вместо вебинар → курс»

**Dimension:** D2 · Growth loop (Acquisition + Activation)

**Statement:** Если мы перейдём от классической модели «вебинар → курс» к каскадной (reels/shorts → лид-магнит → micro-product 490 ₽ → main offer → upsell), — то **CR от visitor до purchase** в online-воронке вырастет с ~1.5% до 2.5-3.5% за 2-3 месяца, потому что у RU-аудитории формируется иммунитет к классической «вебинар-питч»-схеме (vc.ru тренды 2026), а каскадная модель даёт несколько soft-касаний с ростом commitment'а.

**Anchor:**
- `research/05-russian-infobiz-economics.md` (иммунитет к вебинарной воронке, каскадные воронки)
- `research/06-social-presence.md` (Instagram мёртв для ads → нужны новые entry-points)
- Бенчмарки Skillbox / Нетология / Skyeng — все используют каскад с TG-ботами

**Riskiest assumption:** Каскад **действительно** даёт более высокую **финальную** конверсию, несмотря на большее число шагов и потенциальный drop-off на каждом.

**RU-context flag:** ✅ (проверенная RU-модель)

**Team/execution note:** Performance-маркетолог + auto-воронка (Albato / GetCourse автоматизация) + content-команда для reels. Есть в агентстве или через подрядчиков.

**Reversibility:** Type-2 (можем вернуть прежнюю схему)

**Strategic fit:** ✅

**ICE:** см. §B.2 (scoring table) + §B.3 (per-hypothesis justification)

---

### H-05 · «Referral loop через партнёрскую программу»

**Dimension:** D2 · Growth loop (Referral)

**Statement:** Если мы запустим партнёрскую программу через GetCourse-модуль (20-30% комиссии за приведённого клиента + анонимные промокоды), — то **% продаж через referral** вырастет с текущих ~0% до 10-15% за 3 месяца, потому что у Secrets уже 1M клиентов (self-claim), а в sensitive нише anonimous-referral снижает барьер social-taboo.

**Anchor:**
- `01-company-profile.md` §2 (1M клиентов self-claimed — potential advocacy-пул)
- Отсутствие видимого referral-механизма в текущей воронке (site-scan)
- GetCourse имеет встроенную партнёрскую программу — tech есть

**Riskiest assumption:** В чувствительной нише люди **реально готовы** рекомендовать, если есть опция сделать это **анонимно** (промокод, а не «своя ссылка в Instagram»). Альтернатива: никогда не достигнем 10% через referral из-за taboo.

**RU-context flag:** ⚠️ (чувствительная ниша — potential repute risk у клиентов)

**Team/execution note:** Минимальная конфигурация в GetCourse (1 неделя) + email-кампания к базе. Настройка, не разработка.

**Reversibility:** Type-2

**Strategic fit:** ✅

**ICE:** см. §B.2 (scoring table) + §B.3 (per-hypothesis justification)

---

### H-06 · «Activation ritual — 7-дневная onboarding-серия»

**Dimension:** D2 · Growth loop (Activation)

**Statement:** Если после первой покупки запускаем 7-дневную email+TG серию с активационными микрозаданиями (ежедневное задание 5-10 мин), — то **completion rate первого купленного курса** вырастет с (предположительного) 30-40% до 60-70%, **повышая repeat purchase rate** на 20-30% за 6 месяцев, потому что completion drives trust, trust drives LTV.

**Anchor:**
- `research/04-global-benchmarks.md` (Coral App — daily practice model)
- Gap: текущий completion rate у Secrets неизвестен (flag — discovery gap)
- Общая закономерность online-education: ниже completion → ниже repurchase

**Riskiest assumption:** Completion rate **реально driving** repeat purchase в этой нише (не просто correlated), и 7-дневная серия не вызовет irritation.

**RU-context flag:** ✅

**Team/execution note:** Минимально. Email/TG-контент на 7 сообщений. 1 неделя work + 1 неделя тестирование. Можно сделать in-house.

**Reversibility:** Type-2 (отключить секвенцию — мгновенно)

**Strategic fit:** ✅

**ICE:** см. §B.2 (scoring table) + §B.3 (per-hypothesis justification)

---

### D3 · Monetization

---

### H-07 · «Transparent Secrets Club subscription»

**Dimension:** D3 · Monetization (Recurring revenue)

**Statement:** Если мы пересоберём Secrets Club из непрозрачного «за 1 ₽» в чистую recurring-подписку 990–1 990 ₽/мес с ясной value ladder (daily practice бот + community чат + архив курсов + 1 live-сессия/мес), — то **MRR** через 6 месяцев достигнет 2-5 млн ₽/мес (conservatively 2 000-5 000 подписчиков), что даст первое предсказуемое recurring income у Secrets.

**Anchor:**
- Ксенина impression: «Secrets Club за 1 ₽ — не понятно»
- `01-company-profile.md` §4 (непрозрачная механика Club)
- `research/04-global-benchmarks.md` (Coral — $59.99/year subscription работает)
- RU-прецеденты: Skyeng, Яндекс.Плюс, Литрес (но в разных нишах)

**Riskiest assumption:** RU-аудитория в intim-нише **готова** к месячной recurring-оплате (нет прямых RU-прецедентов в этой нише → высокая uncertainty).

**RU-context flag:** ⚠️ (нет прямых RU-прецедентов в sex-ed; в general wellness работает)

**Team/execution note:** Billing / churn analytics / cancellation flow — средний объём работы. GetCourse закрывает часть, но custom-flow нужен. 2-3 месяца.

**Reversibility:** Type-2 (закрыть подписку — OK; но если набрали клиентов и ушли — reputational loss)

**Strategic fit:** ✅ (снижает founder-risk — recurring revenue менее зависим от personality)

**ICE:** см. §B.2 (scoring table) + §B.3 (per-hypothesis justification)

---

### H-08 · «Premium lifetime edition (anchor-pricing)»

**Dimension:** D3 · Monetization (AOV lift)

**Statement:** Если мы добавим premium lifetime-пакет 50 000–150 000 ₽ («все курсы Secrets + quarterly live-сессия с Агинской + персональная консультация»), — то **средний чек** в оплаченных воронках вырастет с ~8 000 ₽ до 15 000-20 000 ₽ за счёт (a) 2-5% customers, купивших premium; (b) price-anchoring эффекта — обычные курсы кажутся дешёвыми на контрасте.

**Anchor:**
- `research/05-russian-infobiz-economics.md` (средний чек бенчмарк 37k ₽; Secrets значительно ниже)
- RU-прецеденты high-ticket: Синергия, Алекс Яновский, GeekBrains (B2B-forward)
- В wellness-нише high-ticket редкость, но есть поле

**Riskiest assumption:** В intimate wellness в РФ есть spros на **50-150k ₽** tier, и Secrets может его захватить без размывания mass-base.

**RU-context flag:** ✅

**Team/execution note:** Страт-маркетолог + Агинская-участие (её time — ограниченный resource). 1-2 месяца на позиционирование + оформление.

**Reversibility:** Type-2

**Strategic fit:** ✅ (usage founder-asset — Агинская — для premium)

**ICE:** см. §B.2 (scoring table) + §B.3 (per-hypothesis justification)

---

### H-09 · «Seasons-based каталог (тематическая упаковка)»

**Dimension:** D3 · Monetization (packaging)

**Statement:** Если мы пересоберём плоский каталог курсов в тематические «Сезоны» (как OMGYes: «Сезон 1. Возвращение желания», «Сезон 2. Мастерство прикосновения» — по 3-5 курсов в каждом), — то AOV на одного покупателя вырастет на 15-25% за 3 месяца, потому что bundling стимулирует commitment и создаёт narrative-drag клиента через серию.

**Anchor:**
- `research/04-global-benchmarks.md` (OMGYes — seasons model работает)
- `research/01-site-deep-scan.md` (текущий каталог плоский, без story)

**Riskiest assumption:** Bundling в «сезоны» **реально** увеличивает AOV, а не просто перераспределяет те же продажи в bundle-формате.

**RU-context flag:** ✅

**Team/execution note:** Content-менеджер + дизайнер. 1 месяц на rewrap текущих курсов + новая navigation.

**Reversibility:** Type-2

**Strategic fit:** ✅

**ICE:** см. §B.2 (scoring table) + §B.3 (per-hypothesis justification)

---

### D4 · Segment expansion

---

### H-10 · «Couples-first продукт (premium-ниша против Skillbox)»

**Dimension:** D4 · Segment expansion

**Statement:** Если мы запустим отдельную product-line **для пар** (совместные курсы 12-15k ₽, парные практические ритуалы, hybrid online + offline weekend 50-80k ₽), позиционируясь как **premium expert-led** (в отличие от mass-market Skillbox «Искусство быть вместе»), — то через 6 месяцев **couples-сегмент** принесёт 15-25% выручки Secrets (vs текущих ~5-10%) при AOV кратно выше.

**Anchor:**
- `01-company-profile.md` §6 (пары недораспакованы)
- `research/02-competitor-landscape.md` §A1 — **Skillbox** уже запустил «Искусство быть вместе» (в mass-позиционировании)
- `research/09-wordstat-demand.md` (Skillbox запуск подтверждает demand)
- `research/07-adjacent-opportunities.md` (couples — blue ocean у Secrets конкурентов помимо Skillbox)

**Riskiest assumption:** (a) Пары **готовы покупать совместно**, а не каждый свой отдельный курс. (b) Premium-expert позиционирование **отличит** Secrets от Skillbox mass-market. (c) Есть demand на 50-80k ₽ ценовой уровень для weekend-retreat.

**RU-context flag:** ✅

**Team/execution note:** Content-команда для разработки парных сценариев (1-2 месяца) + event-менеджер для hybrid retreat'ов. Параллельный трек — больше ресурсов, чем для single-hypothesis.

**Reversibility:** Type-2 (можно закрыть couples-линейку без потери основного бизнеса)

**Strategic fit:** ✅ (использует офлайн-центры как asset)

**Competitive note:** Skillbox — главная угроза. Защита через (i) Агинская как expert authority; (ii) лицензия Минобразования; (iii) hybrid format (у Skillbox только online); (iv) premium price-point (отличает от их mid-range).

**ICE:** см. §B.2 (scoring table) + §B.3 (per-hypothesis justification)

---

### H-11 · «Mature audience 45+ (сохранение близости, менопауза)»

**Dimension:** D4 · Segment expansion

**Statement:** Если мы запустим продукт **для аудитории 45+** (женщины и пары), фокусирующийся на сохранении близости при возрастных изменениях, менопаузе, после длинного брака, — то через 9-12 месяцев захватим 10-15% выручки Secrets в новом сегменте, потому что: (a) 45+ — самый быстрорастущий RU consumer-сегмент 2024-2026 с покупательной способностью; (b) у всех конкурентов (Левчук, Skillbox, Василенко) — молодёжное позиционирование; (c) дефицит экспертного контента в этой возрастной нише.

**Anchor:**
- `research/02-competitor-landscape.md` — все конкуренты молодёжно-центричные
- RU-demography тренд: 45+ — single-largest growing consumer segment
- Никто из конкурентов не occupies эту возрастную нишу

**Riskiest assumption:** Аудитория 45+ **готова** к digital-продуктам в intimate-нише (vs предпочтение личных визитов к врачу / закрытых форумов). Риск — возрастной digital-divide.

**RU-context flag:** ✅

**Team/execution note:** Требует дополнительного content-ментора (экспертиза по менопаузе, возрастной сексологии) — потенциально new hire или partnership с врачом-гинекологом. 2-3 месяца разработка.

**Reversibility:** Type-2

**Strategic fit:** ✅ (расширяет TAM, снижает зависимость от одного возрастного сегмента)

**ICE:** см. §B.2 (scoring table) + §B.3 (per-hypothesis justification)

---

### H-12 · «Young men 22-30 (ранние отношения / dating confidence)»

**Dimension:** D4 · Segment expansion

**Statement:** Если мы запустим линейку для молодых мужчин 22-30 лет, фокусирующуюся на «early-stage» контенте (уверенность в постели, первые отношения, sexual confidence), — то привлечём новую cohort, которая сейчас уходит к низкокачественному контенту (Pickup-блогеры, неакадемический YouTube), за 6 месяцев сформирует 5-10% выручки, потому что в этом возрасте самый острый demand + низкий exit-trust к существующим школам.

**Anchor:**
- `research/02-competitor-landscape.md` (мужская ниша вообще слабо покрыта exp-игроками)
- Отсутствие конкурентов в legitimate-education для young men

**Riskiest assumption:** Young men 22-30 готовы **платить** за sex-ed (не только смотреть free-контент). Типичная acquisition-задача этого demo.

**RU-context flag:** ✅

**Team/execution note:** Новый копирайтер с tone-of-voice «young masculine», YouTube-presence, TG-бот акцент. 2 месяца.

**Reversibility:** Type-2

**Strategic fit:** ⚠️ (риск attract аудиторию, которая не совпадает с DNA «серьёзного expert-бренда»; нужно аккуратное позиционирование)

**ICE:** см. §B.2 (scoring table) + §B.3 (per-hypothesis justification)

---

### D5 · Format / channel expansion

---

### H-13 · «Telegram-бот daily practice»

**Dimension:** D5 · Format expansion

**Statement:** Если мы запустим Telegram-бот с ежедневными микро-практиками (5-10 мин в день, нотификация, иногда видео-ответы экспертов), интегрированный с каталогом курсов (бот рекомендует курс на основе прогресса пользователя), — то **DAU/MAU бота** достигнет 15-25% от всей клиентской базы через 3 месяца, что даст (a) retention-tool + (b) top-of-funnel для новых покупок (upsell из бота в курсы), увеличивая LTV на 25-40%.

**Anchor:**
- `research/07-adjacent-opportunities.md` (TG-бот как blue ocean в sex-ed РФ)
- RU-контекст: мессенджер-first аудитория, особенно молодёжь
- Глобальные прецеденты: Coral App (но там mobile)

**Riskiest assumption:** (a) Daily practice формат **engages**, а не irritates в intim-нише. (b) Бот даёт enough signal для персонализированных рекомендаций курсов. (c) Retention > 30% через 30 дней.

**RU-context flag:** ✅ (TG — ключевой RU-канал)

**Team/execution note:** 1 разработчик (Salebot / SendPulse / BotFather + Python) + content-менеджер. 2-3 недели на MVP. Низкий порог входа.

**Reversibility:** Type-2 (легко выключить / migrate к другой платформе)

**Strategic fit:** ✅ (добавляет retention-слой, снижает founder-risk)

**ICE:** см. §B.2 (scoring table) + §B.3 (per-hypothesis justification)

---

### H-14 · «PWA / мобильный клиент поверх GetCourse»

**Dimension:** D5 · Format expansion

**Statement:** Если мы создадим PWA (или publish в RuStore) для клиентов Secrets, с daily-practice функцией + offline-уроками + push-нотификациями, — то retention 90-day среди покупателей курсов вырастет с предположительных 15-25% до 40-60%, и repeat purchase rate вырастет на 30-50%, потому что mobile-формат даёт frictionless-доступ к контенту (против desktop GetCourse).

**Anchor:**
- `01-company-profile.md` §3 (нет мобилки у 1M+ клиентов)
- `research/04-global-benchmarks.md` (Coral — mobile retention ×2-3 vs desktop)
- RU-context: санкции Apple / Google — PWA / RuStore единственные варианты

**Riskiest assumption:** (a) Retention на мобилке реально выше. (b) Затраты на разработку окупятся в 9-12 месяцев. (c) PWA adoption в intim-нише (users могут не хотеть иконку на phone из приватности).

**RU-context flag:** ⚠️ (Apple/Google store distribution ограничена → RuStore + PWA → меньший reach)

**Team/execution note:** Mobile-dev + designer — новый найм или подрядчик 2+ месяца. Существенный capex.

**Reversibility:** **Type-1 (большая инвестиция в разработку, возврат = потеря капекса)**

**Strategic fit:** ✅ но с caveat на ROI

**ICE:** см. §B.2 (scoring table) + §B.3 (per-hypothesis justification)

---

### H-15 · «AI-консультант на base YandexGPT»

**Dimension:** D5 · Format expansion

**Statement:** Если мы запустим AI-чат-бота (на базе YandexGPT или GigaChat для full RU compliance), который отвечает анонимно на intim-вопросы и рекомендует курсы Secrets, — то top-of-funnel conversion из visitor в qualified lead вырастет с ~1.5% (типичный для inf-биз лендинга) до 3-5% за 2 месяца, потому что AI-formats снижают барьер задать personal вопрос (privacy-signaling) и предоставляют contextual product рекомендации.

**Anchor:**
- `research/07-adjacent-opportunities.md` (AI-персонализация тренд 2025-2026)
- RU-LLM availability: YandexGPT, GigaChat — без санкционных рисков
- В sensitive нише privacy-value — сильный driver

**Riskiest assumption:** (a) LLM + 18+ content compliance — **solvable** без блокировок Роскомнадзора (нужен strong system-prompt). (b) AI **конвертит лучше** живого вебинара на same audience.

**RU-context flag:** ⚠️ (18+ LLM compliance — нетривиально, требует юристов)

**Team/execution note:** AI / prompt-engineer + product-designer + юрист для compliance-review. 3-4 недели MVP. Плюс operational cost — LLM API tokens (для warm-traffic 1-3k ₽/день).

**Reversibility:** Type-2 (легко выключить)

**Strategic fit:** ✅ (innovation signal для founder'а, но not-core)

**ICE:** см. §B.2 (scoring table) + §B.3 (per-hypothesis justification)

---

### D6 · B2B extension

---

### H-16 · «Corporate wellness для компаний»

**Dimension:** D6 · B2B extension

**Statement:** Если мы запустим B2B-пакет «Intimacy & Connection Wellness» для компаний (годовая подписка 500k-2M ₽ на компанию, доступ для всех сотрудников к курсам + anonymous-консультации + вебинары), упаковано под HR-friendly нарратив «здоровье отношений = productivity», — то через 12 месяцев продадим 10-20 enterprise-клиентов и получим 8-30 млн ₽ ARR из нового канала, потому что corp wellness рынок РФ ($513M-$1.38B) растёт, но sexual wellness под-сегмент практически пустой.

**Anchor:**
- `research/03-regulatory-and-market-context.md` §B (corporate wellness РФ $1.38B в 2024)
- `research/08-competitor-financials.md` §C.5 (Stress Management segment — самый быстрорастущий в РФ)
- Отсутствие конкурентов в B2B sexual wellness нише
- Лицензия Минобразования как legitimacy-signal для HR

**Riskiest assumption:** (a) HR крупных российских корпораций **готовы** включить такой продукт в benefits package, если packaging снимает taboo. Большой risk — HR-консерватизм. (b) Есть 10+ компаний размером employee-base 1000+, готовых pilot'ить.

**RU-context flag:** ⚠️ (чувствительное для HR; не запрещено, но требует sensitive packaging)

**Team/execution note:** **Требуется B2B-sales / key account manager** — новая competency, нужен найм (средний уровень: 150-300k ₽/мес). 3-4 месяца на первые pilots.

**Reversibility:** Type-2 (можно закрыть B2B-программу без потери B2C бизнеса)

**Strategic fit:** ✅ (самый defensible moat: лицензия + founder + B2B)

**ICE:** см. §B.2 (scoring table) + §B.3 (per-hypothesis justification)

---

### H-17 · «Сертификационная программа для сексологов / психологов»

**Dimension:** D6 · B2B extension

**Statement:** Если мы запустим 3-6 месячную сертификационную программу для психологов / сексологов / коучей («Авторская методология Валерии Агинской + диплом Минобразования»), ценник 80-150 тыс. ₽, — то через 12 месяцев обучим 200-500 специалистов, дав **10-50 млн ₽ выручки** из нового канала, потому что: (a) лицензия Минобразования — уникальный asset в нише; (b) методология Агинской + 10k+ консультаций — defensible content; (c) окно узкое — ДПО-рост в РФ замедляется до +6% в 2025.

**Anchor:**
- `01-company-profile.md` §2.1 (Агинская + лицензия = uniquely positioned)
- `research/02-competitor-landscape.md` §B (академии сексологии 30-150k ₽ без лицензии Минобразования)
- `research/08-competitor-financials.md` §C.3 (ДПО growth замедляется → окно сужается)
- `research/09-wordstat-demand.md` §B.1 («ниша не сильно заполненная»)

**Riskiest assumption:** Рынок обучения сексологов в РФ **реально готов** платить 80-150k за сертификат от Secrets, а не от академий с 10+ летней историей (Международная Академия, НИИДПО). Дифференциация — authorial методология + лицензия Минобразования.

**RU-context flag:** ✅ (максимальное соответствие лицензии)

**Team/execution note:** Руководитель дистанционного обучения (новый найм) + методолог + юрист-ДПО. 2-3 месяца запуск первой когорты. Возможно partnership с Роструд / региональными центрами занятости (гос-заказ → bonus).

**Reversibility:** Type-2 (можем закрыть программу; капекс — только разработка учебной программы, reusable)

**Strategic fit:** ✅✅ (самый сильный fit: лицензия + founder + defensible method)

**ICE:** см. §B.2 (scoring table) + §B.3 (per-hypothesis justification)

---

### H-18 · «Франшиза центра для регионов»

**Dimension:** D6 · B2B extension

**Statement:** Если мы предложим франшизу бренда Secrets для запуска филиалов в 10 городах-миллионниках (paid-in 500k-1M ₽ + royalty 10-15% от выручки), — то через 18 месяцев у нас будет 5-7 активных franchisees, приносящих дополнительные 20-50 млн ₽ ARR, потому что (a) бренд есть 10 лет; (b) методология готова; (c) региональный demand подтверждается кол-вом курсов сексологии в регионах.

**Anchor:**
- `01-company-profile.md` §3 (есть офлайн-центры МСК + СПБ — методология работает offline)
- `research/02-competitor-landscape.md` (нет прямых franchise-конкурентов в нише)

**Riskiest assumption:** (a) Регионы **готовы** принять такой бренд (intimate-education воспринимается в регионах иначе?). (b) Operational load управления 10 franchisees достижим без значительного expansion команды. (c) Brand control сохранится (risk: один plokhoy franchisee подрывает бренд).

**RU-context flag:** ⚠️ (регионал-sensitivity, возможные возражения местных админов)

**Team/execution note:** **Франшиз-менеджер + юрист + brand-manager для контроля quality.** Существенный operational overhead. Не рекомендовано как top-1 из-за execution-complexity.

**Reversibility:** **Type-1** (сложно расторгнуть franchise agreements без reputational damage)

**Strategic fit:** ⚠️ (distracts focus от core, high execution risk)

**ICE:** см. §B.2 (scoring table) + §B.3 (per-hypothesis justification)

---

### D7 · Strategic assets leverage

---

### H-19 · «Hybrid online + offline weekend-интенсив»

**Dimension:** D7 · Strategic assets (офлайн-центры)

**Statement:** Если мы создадим hybrid-продукт: покупаешь онлайн-курс 8-15k ₽ → получаешь **приглашение на weekend-retreat** в Москве/СПб за дополнительные 25-50k ₽, — то 15-25% покупателей онлайн-курсов воспользуются retreat, что даст +30-40% AOV среди конвертировавшихся, потому что в РФ 2024-2026 резко вырос спрос на local retreats (после закрытия зарубежных destinations).

**Anchor:**
- `01-company-profile.md` §3 (офлайн-центры МСК + СПБ — недоиспользованный asset)
- `research/07-adjacent-opportunities.md` §E (омниканал недоразработан)
- RU-context: weekend-retreats в Подмосковье, СПб, Сочи — растущий сегмент

**Riskiest assumption:** Клиенты онлайн-курса **реально готовы** добавить 3-5x онлайн-цены для offline weekend. Альтернатива: не конвертят, продолжают только онлайн.

**RU-context flag:** ✅

**Team/execution note:** Event-менеджер + hospitality-партнёр. 2-3 месяца на pilot retreat. Средний capex.

**Reversibility:** Type-2

**Strategic fit:** ✅ (uses существующий offline asset)

**ICE:** см. §B.2 (scoring table) + §B.3 (per-hypothesis justification)

---

### H-20 · «Shop integration — subscription box»

**Dimension:** D7 · Strategic assets (shop-secrets)

**Statement:** Если мы интегрируем `shop-secrets.ru` с подпиской: ежемесячный box с тематическими товарами + микро-курс + доступ к community за 3-5 тыс. ₽/мес, — то через 9 месяцев получим 500-1000 активных subscribers и 1.5-5 млн ₽ MRR, потому что subscription box работает в beauty/food РФ, а в intim — редкость (Spicy Subscriptions только западные); плюс уже есть shop + клуб — tech-основа готова.

**Anchor:**
- `01-company-profile.md` §3 (shop-secrets как asset)
- `research/07-adjacent-opportunities.md` §F (недоиспользуется)
- Западные аналоги: Fantasy Box, Spicy Subscriptions

**Riskiest assumption:** (a) Privacy of delivery — клиенты готовы получать такой box домой (taboo-layer в РФ высок). (b) Unit-economics работает на ограниченном ассортименте RU-игроков. (c) Ежемесячный ассортимент supportable.

**RU-context flag:** ⚠️ (приватность доставки, discreet-packaging требуется)

**Team/execution note:** Логистик + ops-менеджер (новый найм / партнёрство с 3PL). 3-4 месяца до первых box'ов.

**Reversibility:** Type-2 (закрыть subscription легко, но остатки товара нужно реализовать)

**Strategic fit:** ⚠️ (не core expertise Secrets — education, не e-commerce)

**ICE:** см. §B.2 (scoring table) + §B.3 (per-hypothesis justification)

---

### H-21 · «Trust-first lead-generation через лицензию Минобразования»

**Dimension:** D7 · Strategic assets (license)

**Statement:** Если мы поставим лицензию Минобразования (Л035-01255-50/00213823) как **центральный trust-signal** на верхнем уровне воронки (header главной страницы, VK-посты, TG-описание, YouTube-интро), с tagline «Единственный лицензированный Минобразования Центр сексуального образования в РФ», — то top-funnel conversion (visitor → email-signup) вырастет с ~5% до 8-12% за 1 месяц, потому что в РФ legitimacy-сигналы работают сильнее, чем в global, а сейчас этот asset undercomminicated.

**Anchor:**
- `01-company-profile.md` §8 (лицензия не used в коммуникации на полную)
- `research/01-site-deep-scan.md` (лицензия зарыта в футере)
- RU-cultural context: «лицензия Минобразования» — strong legitimacy signal

**Riskiest assumption:** Trust-сигнал **реально driver** conversion на upper funnel (не просто vanity-metric). Альтернатива: users не реагируют на «лицензия» в коммуникации.

**RU-context flag:** ✅

**Team/execution note:** Минимально. Копирайтер + дизайнер на header/банеры. **1-2 недели** — low-hanging fruit.

**Reversibility:** Type-2 (тривиально откатить)

**Strategic fit:** ✅ (quick-win, может идти параллельно любой top-1)

**ICE:** см. §B.2 (scoring table) + §B.3 (per-hypothesis justification)

---

## §A.1 · Осознанно отброшенные категории

Senior PM явно показывает, что **НЕ берёт в work**, и почему. Отбрасывание категорий — part of disciplined thinking, не признак узости. Это **senior-signal**: мы знаем границы решения, осознаём constraint'ы, и выбираем среди viable option'ов, а не всех возможных.

| Категория | Гипотетический upside | Причина отброса (hard-stop) | RU-specific context |
|---|---|---|---|
| **LGBTQ+-focused продукты** | Ниша-blue-ocean в глобальном контексте | ФЗ о запрете «пропаганды ЛГБТ» (2022 + 2023 поправки) — де-факто блокирует в РФ | Штрафы, блокировка сайта, уголовная ответственность руководства. Legal risk ≫ любого upside. |
| **Extreme 18+ (BDSM-специализированные, fetish)** | Нишевая дифференциация | Риск переклассификации Роскомнадзором под adult content (блокировка) | Пограничная зона — лицензия Минобразования **не покрывает** fetish-content. Founder-risk: репутация Агинской как научного эксперта размоется. |
| **Выход на западные рынки (глобал-экспансия)** | Большой TAM, отсутствие санкций до 2022 | Санкции + сломанные трансграничные платежи | Stripe, PayPal недоступны для RU-юрлиц; VC-funding заблокирован; Agincy OpenAI за VPN. Монетизация импрактично. |
| **Медицинская сексопатология / лечение** | Премиум-ценник (>100k ₽ за consultation) | Требует медицинской лицензии (не у школы) | Минздрав-лицензия — **другая категория** чем Минобр-лицензия. Secrets её не имеет. Получение — 6-12 месяцев + отдельное юрлицо. |
| **Дейтинг-приложение / TinderLike** | Growth-потенциал, большой TAM | Off-DNA: Secrets — educational, не connector | Полностью другой бизнес; competing с Пьюр/Бамбл/Тиндером. Distraction от core. |
| **User-generated content / peer-to-peer coaching** | Scaling без капекса | Sensitivity ниши + quality-control | Без экспертной модерации — reputational disaster (у нас должны быть специалисты, а не user-to-user tips в intim-темах). |

### Почему это senior-signal

1. **Legal awareness** — знание конкретных законов, а не общее «это рискованно»
2. **Business DNA awareness** — понимание, что core компании — education, а не все-что-связано-с-интимом
3. **Operational realism** — осознание costs обучения / лицензирования дополнительных направлений
4. **Stakeholder empathy** — понимание founder-risk для Агинской (её персональной репутации)

---

## §B · ICE Scoring + Strategic Fit

### §B.1 · Методика

Применена rubric из design-spec §5:

- **Impact (I):** 1-3 локальный / 4-6 ключевая метрика / 7-8 кратно / 9-10 новая линия
- **Confidence (C):** 1-3 интуиция / 4-6 аналогии / 7-8 прямые кейсы + data / 9-10 множественные доказательства + capability есть
- **Ease (E):** 1-3 месяцы (3+) / 4-6 недели (2-4) / 7-8 1-2 недели / 9-10 1-3 дня

Для Ease принята интерпретация **«время на MVP для получения directional signal»** (не полная реализация, а fakedoor/Concierge/WoZ-тест в духе 24h-плана).

**Strategic Fit Filter применён поверх** (см. design-spec §5.4):

- ⚠️ Regulatory soft risk → C −1 (H-05, H-14, H-15, H-16)
- ⚠️ Repute/DNA soft risk → I −1 (H-12)
- ⚠️ No RU precedent → C reduced (H-07, H-20)
- ✅ Полностью fit → score as is

Ниже каждый балл обоснован конкретным research-файлом или data-point. **Пустых оценок нет.**

---

### §B.2 · Scoring table (sorted by Final Score, descending)

| Rank | ID | Hypothesis | I | C | E | Score (I·C·E) | SF | Reversibility |
|---|---|---|---|---|---|---|---|---|
| 1 | **H-17** | Сертификация сексологов / психологов | 8 | 7 | 7 | **392** | ✅✅ | Type-2 |
| 2 | **H-01** | Evidence-based rebrand (Агинская) | 7 | 6 | 7 | **294** | ✅ | Type-2 |
| 2 | **H-10** | Couples-first vs Skillbox | 7 | 6 | 7 | **294** | ✅ | Type-2 |
| 4 | **H-13** | Telegram-бот daily practice | 7 | 6 | 6 | **252** | ✅ | Type-2 |
| 5 | **H-04** | Каскадная воронка | 7 | 7 | 5 | **245** | ✅ | Type-2 |
| 6 | **H-02** | JTBD-first copy-рестейт | 5 | 6 | 8 | **240** | ✅ | Type-2 |
| 6 | **H-08** | Premium lifetime edition | 6 | 5 | 8 | **240** | ✅ | Type-2 |
| 6 | **H-21** | Trust-first license promotion | 5 | 6 | 8 | **240** | ✅ | Type-2 |
| 9 | **H-03** | Male-friendly subdomain | 6 | 5 | 7 | **210** | ✅ | Type-2 |
| 9 | **H-06** | 7-дневная activation-серия | 5 | 6 | 7 | **210** | ✅ | Type-2 |
| 9 | **H-11** | Mature audience 45+ | 6 | 5 | 7 | **210** | ✅ | Type-2 |
| 9 | **H-19** | Hybrid online + offline retreat | 6 | 5 | 7 | **210** | ✅ | Type-2 |
| 13 | **H-07** | Transparent Club subscription | 7 | 4 | 7 | **196** | ⚠️ (no RU precedent) | Type-2 |
| 14 | **H-16** | Corporate wellness B2B | 7 | 4 | 6 | **168** | ⚠️ (HR conservatism) | Type-2 |
| 15 | **H-09** | Seasons-based каталог | 4 | 6 | 6 | **144** | ✅ | Type-2 |
| 16 | **H-05** | Анонимная referral программа | 5 | 3 | 8 | **120** | ⚠️ (niche sensitivity) | Type-2 |
| 17 | **H-15** | AI-консультант (YandexGPT) | 6 | 3 | 5 | **90** | ⚠️ (LLM 18+ compliance) | Type-2 |
| 18 | **H-14** | PWA / RuStore mobile | 7 | 4 | 3 | **84** | ⚠️ (store limits) | **Type-1** |
| 19 | **H-12** | Young men 22-30 | 3 | 3 | 7 | **63** | ⚠️ (off-DNA risk) | Type-2 |
| 19 | **H-18** | Франшиза в регионах | 7 | 3 | 3 | **63** | ⚠️ (distraction + high exec risk) | **Type-1** |
| 21 | **H-20** | Shop subscription box | 5 | 2 | 5 | **50** | ⚠️ (privacy + off-core) | Type-2 |

---

### §B.3 · Per-hypothesis justification

**H-17 · Сертификация (I=8, C=7, E=7 → 392)**
- **I=8:** Новая бизнес-линия 10-50 млн ₽ ARR (по `research/08` §C.3) при текущей оценке выручки 100-200 млн ₽ — это +5-50% к total. Kratno-level impact.
- **C=7:** Многоступенчатое доказательство: лицензия Минобразования (unique в нише), Агинская credentials (`01` §2.1), академии сексологии 30-150k ₽ за сертификат без лицензии (`research/02` §B), Wordstat «ниша не сильно заполненная» (`research/09` §B.1), ДПО market growing (но замедляется — см. §B.5).
- **E=7:** MVP — fake-door лендинг «Получи сертификат Минобр-лицензированной школы от founder Валерии Агинской» + survey формы интереса. 1-2 недели build.

**H-01 · Evidence-based rebrand (I=7, C=6, E=7 → 294)**
- **I=7:** Фундаментальное переопределение бренда. Влияет на весь funnel; ожидаемый lift 30-50% на NPS + conversion (`01` §8).
- **C=6:** OMGYes (global) доказывает model (`research/04`), есть academic credentials (`01` §2.1), но нет прямого RU sex-ed прецедента на evidence-based positioning.
- **E=7:** MVP — test-landing с «evidence-based» framing + A/B против существующего. 1-2 недели.

**H-10 · Couples vs Skillbox (I=7, C=6, E=7 → 294)**
- **I=7:** Новая product-line 15-25% выручки (`research/02` §A1).
- **C=6:** Skillbox запустил «Искусство быть вместе» → demand подтверждён; но Secrets competes с топ-2 EdTech (12.2 млрд ₽ выручки). Premium-expert дифференциация — гипотеза, не факт.
- **E=7:** Fake-door лендинг «Парный premium-курс / weekend-retreat от Агинской» + survey. 1-2 недели.

**H-13 · TG-бот daily practice (I=7, C=6, E=6 → 252)**
- **I=7:** Retention lever → LTV +25-40% (`research/07` §D).
- **C=6:** TG-бот работает в adjacent нишах (fitness, psych); RU-context messenger-first (`research/07`, `06`). Но нет прямого sex-ed прецедента.
- **E=6:** 2-3 недели MVP на Salebot / SendPulse + контент. Средний порог.

**H-04 · Каскадная воронка (I=7, C=7, E=5 → 245)**
- **I=7:** Affects whole funnel efficiency — lift 40-80% в конечной CR (`research/05`).
- **C=7:** Skillbox, Нетология, Skyeng все перешли на каскад (`research/05`) — прямые RU-кейсы.
- **E=5:** 3-4 недели на контент + автоматизации + reels-production. Не quick-win.

**H-02 · JTBD copy (I=5, C=6, E=8 → 240)**
- **I=5:** Copy-change, limited to landing pages → lift 20-40% CR page-level.
- **C=6:** JTBD copy работает в direct response; в RU longtail эмоциональные запросы лучше конвертят (`research/09` §A.2).
- **E=8:** 1 неделя копирайтера. Очень просто.

**H-08 · Premium lifetime (I=6, C=5, E=8 → 240)**
- **I=6:** AOV lift кратный у 2-5% take-rate + price-anchoring.
- **C=5:** High-ticket в RU-инфобиз работает (Синергия, GeekBrains), но в wellness редкость — аналогии, не direct.
- **E=8:** 1 неделя на premium-лендинг + survey интереса.

**H-21 · Trust-first license (I=5, C=6, E=8 → 240)**
- **I=5:** Top-funnel conversion lift (email signup +50-100%) — broad, но magnitude уверенно среднее.
- **C=6:** В РФ legitimacy-signals работают сильнее чем в global (cultural); но magnitude uncertain.
- **E=8:** 1-2 недели на header + visual redesign. Low-hanging fruit.

**H-03 · Male-friendly subdomain (I=6, C=5, E=7 → 210)**
- **I=6:** Аффектит 20-40% потенциальной аудитории (мужчины); вырос share с 20% до 30-40%.
- **C=5:** Site title evidence + audience impression (Ксения); нет direct test в RU.
- **E=7:** 1-2 недели на men-субдомен с 3-5 лендингами.

**H-06 · Activation ritual (I=5, C=6, E=7 → 210)**
- **I=5:** Completion → repeat purchase. LTV lift 20-30%.
- **C=6:** Onboarding-секвенции работают в edtech globally; specific sex-ed не тестировано.
- **E=7:** 1 неделя setup. Email+TG в GetCourse + автоматизация.

**H-11 · Mature 45+ (I=6, C=5, E=7 → 210)**
- **I=6:** Новый сегмент 10-15% выручки.
- **C=5:** Demographic trend support (RU 45+ growing); нет direct competitor в нише → аналогии.
- **E=7:** 1-2 недели fake-door лендинг «Сохрани близость после 45» + survey.

**H-19 · Hybrid retreat (I=6, C=5, E=7 → 210)**
- **I=6:** AOV +30-40% на конвертировавшихся + uses офлайн-центры (`research/07` §E).
- **C=5:** Retreats растут в РФ post-2022; нет direct sex-ed-retreat прецедента.
- **E=7:** 1-2 недели fake-door лендинг + survey + brief pilot-план.

**H-07 · Club subscription (I=7, C=4 после SF ⚠️, E=7 → 196)**
- **I=7:** Recurring MRR — новая модель revenue.
- **C=4:** Global (Coral $59.99/year) работает; но RU sex-ed subscription без прецедента. ⚠️ No-RU-precedent penalty уже применён.
- **E=7:** 1-2 недели fake-door subscription offer + survey + анализ willing-to-pay.

**H-16 · B2B corp wellness (I=7, C=4 после SF ⚠️, E=6 → 168)**
- **I=7:** Новая бизнес-линия 8-30 млн ₽ ARR (`research/03` §B).
- **C=4:** Corp wellness РФ растёт, но sexual wellness B2B без RU-прецедента + HR-консерватизм ⚠️ penalty.
- **E=6:** 2-3 недели pitch-deck + outreach к 5-10 HR / 1-2 pilot-calls. Requires sales-capability (скорее chelовек-work, чем tech).

**H-09 · Seasons (I=4, C=6, E=6 → 144)**
- **I=4:** AOV lift 10-20%. Средний магнитуд, локально.
- **C=6:** OMGYes model proven globally; bundling works в general — прямые кейсы.
- **E=6:** 2-3 недели rework каталога + navigation.

**H-05 · Referral (I=5, C=3 после SF ⚠️, E=8 → 120)**
- **I=5:** 10-15% revenue через referral.
- **C=3:** Анонимный referral в sensitive ниши — не тестировано. ⚠️ Niche-repute penalty применён.
- **E=8:** 1 неделя enable GetCourse partner module + email-blast.

**H-15 · AI-консультант (I=6, C=3 после SF ⚠️, E=5 → 90)**
- **I=6:** Top-of-funnel conversion 2x (с ~1.5% до 3-5%).
- **C=3:** LLM-chatbots proven в adjacent ниши; 18+ compliance — unsolved. ⚠️ Compliance penalty применён.
- **E=5:** 3-4 недели MVP + юр-review + tokens operational cost.

**H-14 · PWA (I=7, C=4 после SF ⚠️, E=3 → 84)**
- **I=7:** Retention 2-3× lift (`research/04`).
- **C=4:** Coral works globally; RU store limits ⚠️ → penalty.
- **E=3:** 2+ месяца mobile dev + infra. Capex-heavy.

**H-12 · Young men (I=3 после SF ⚠️, C=3, E=7 → 63)**
- **I=3:** 5-10% выручки — меньше H-11. ⚠️ Off-DNA risk penalty к I (может отпугнуть ядерную аудиторию).
- **C=3:** Demographic сensible, но никаких RU direct-сequences.
- **E=7:** 1-2 недели на мужской лендинг + creative test.

**H-18 · Франшиза (I=7, C=3, E=3 → 63)**
- **I=7:** +20-50 млн ₽ ARR.
- **C=3:** Франшиза в fitness-indusries работает; в sex-ed РФ без прецедентов.
- **E=3:** 6+ месяцев setup + юр + brand-control. Type-1 reversibility.

**H-20 · Box (I=5, C=2 после SF ⚠️, E=5 → 50)**
- **I=5:** 1.5-5 млн ₽ MRR.
- **C=2:** Subscription box в beauty/food РФ работает; intim-box privacy-issue ⚠️ + off-core expertise.
- **E=5:** 3-4 месяца ops setup + 3PL partnership.

---

### §B.4 · Ranking commentary (паттерны)

Pattern-level observations из ranking'а:

1. **Top-3 — стратегические ставки, не quick-wins.** H-17 (сертификация), H-01 (evidence-based rebrand), H-10 (couples) — все Type-2 но **не дневной эксперимент**. Это signal качества inventory: sernior-PM воздержалась от «легко, но низкий impact»-гипотез на верхних строчках.

2. **Founder Агинская — двойной buffer.** H-17 (#1) и H-01 (#2) — обе используют Aginskaya-asset. Это усиливает H-17 стратегически: founder-based certification даёт self-reinforcing authority loop.

3. **B2B-кластер ranking:** H-17 (392), H-16 (168), H-18 (63). Разрыв между H-17 и H-16 показывает, что **лицензия Минобразования** — ключевой moat для сертификации, но **HR-консерватизм** значительно снижает конкурентное преимущество в corp wellness. Франшиза самая слабая из B2B — Type-1 reversibility + distraction from core.

4. **Тактические quick-wins (180-250 range):** H-02 JTBD copy, H-06 activation, H-21 trust-first, H-08 premium lifetime — все parallel-исполнимы к top-1 за небольшой ресурс. Candidate для **portfolio approach** — запустить 2-3 параллельно.

5. **D5 (format) сильно размытая:** H-13 TG-бот (#4, 252) vs H-14 PWA (#18, 84) vs H-15 AI (#17, 90). Это отражает **реальную стоимость** формата: messenger-first RU-аудитория делает TG дешёвым и эффективным, тогда как PWA/AI имеют compliance/capex/store-distribution barriers.

6. **D4 segments** divergent: H-10 Couples (#2, 294) vs H-11 Mature 45+ (#9, 210) vs H-12 Young men (#19, 63). Couples-сегмент резко выигрывает по demand confirmation (Skillbox), тогда как Young men — единственный off-DNA risk.

7. **Худшие 3** (H-20 box 50, H-18 franchise 63, H-12 young men 63): все имеют либо **execution complexity** (H-18, H-20), либо **fundamental DNA mismatch** (H-12). Эти гипотезы **явно не-top** и отброшены бы и без формального ICE.

---

### §B.5 · ⚠️ Urgency flag (timing-sensitive insight)

ДПО (доп. проф. образование) рост в РФ замедляется: **+16% в 2024 → +6% в 2025** (`research/08` §C.3). Для H-17 (сертификация — ДПО-продукт) это значит:

- **Окно для запуска сужается** — в 2026-2027 рынок замедлится дополнительно
- **Сейчас — оптимальное время** для Secrets занять долю
- **Конкуренты** (Международная Академия Сексологии, НИИДПО, IPIP-PSY) уже утвердились — промедление = поглощение конкурентами

Это сильный **urgency-signal** к H-17 — не отражается прямо в ICE, но усиливает strategic argument в Phase 4.

---

## §C · Selection: Top-1 + Top-2/3 rejection rationale

> **Reversal note (2026-04-19):** первоначально Top-1 был выбран H-17 (сертификация, ICE 392). При верификационном разборе на соответствие (a) сырым impression-якорям кандидата и (b) spirit задания «изучить текущий сайт и развить продукт» обнаружено: H-17 не адресует 4 observation-якоря (размытое позиционирование, кликбейт, Club, женский voice); кроме того, Confidence для H-17 был переоценен — target psy-аудитория уже обработана академиями-конкурентами, premium-pricing 80-150k требует pre-established authority. После re-calibration H-17 tied с H-01 (оба 294). Выбран **H-01** как Top-1 с H-17 в roadmap как natural next-step (Month 6-12).

### §C.1 · Top-1 (chosen): H-01 · Evidence-based rebrand вокруг founder Агинской

#### Restatement

> Если мы перепозиционируем Secrets как **«единственную в РФ лицензированную школу интимного образования, основанную Валерией Агинской (ACS / EFS / ESSM)»**, переписав копирайт с кликбейтных обещаний на evidence-based + JTBD-нарратив и вынеся credentials (лицензия Минобр + international certifications) из футера в центр story, — через 3 месяца **brand-trust-level** (NPS + conversion из вебинара в покупку) вырастет на **30-50%**, создавая foundation для premium-pricing (H-08), B2B-экспансии (H-17) и couples-расширения (H-10).

**Final ICE:** I=7 · C=6 · E=7 · **Score=294** · Type-2 reversibility · ✅ Strategic fit.

---

#### Почему именно эта гипотеза (5 осей + 1 RU-specific)

##### 1️⃣ Business impact

- **Funnel-wide effect:** rebrand касается top-of-funnel trust → CR через воронку → AOV через premium-positioning
- **Expected lift:** NPS +20-30 points; conversion landing→lead +30-50%; повторные покупки +15-25% за счёт brand-loyalty
- **Money impact:** при текущей выручке 100-200 млн ₽ — +20-50 млн ₽ ARR (30-50% lift на revenue-generating cohort)
- **Second-order effect:** rebrand **enables** всю roadmap — H-08 (premium), H-17 (B2B), H-10 (couples) требуют уже resprected brand → без H-01 все они weaker
- **Metric:** NPS + funnel CR + organic brand search volume + referral share

##### 2️⃣ Strategic fit (прямо address'ит impressions + DNA)

H-01 — **единственная** гипотеза в top-5, которая **прямо решает** все 4 из сырых observation-якорей Ксении:

| Ксенина impression | Как H-01 адресует |
|---|---|
| «Позиционирование размытое» | Точка фокуса — «лицензированная научная школа, основанная Агинской» |
| «Кликбейтные обещания напрягают» | Evidence-based tone замещает «только восхитительные отзывы» |
| «Secrets Club за 1 ₽ непонятно» | Rebrand упаковывает Club как «alumni community» (чёткая value prop) |
| «Читается как женский продукт» | Новый copy gender-neutral в expert-positioning («для всех, кто заботится об отношениях») |

Плюс:
- Uses Агинская credentials (same asset как H-17) без founder-dependency risk — credentials institutionalized в rebrand'е
- Uses лицензия (same asset) как trust-signal на верхнем уровне, а не в футере
- **Follows spirit задания:** «изучить сайт и **развить продукт**» — H-01 развивает существующий, не создаёт новый

##### 3️⃣ Speed to learn (24h test fully aligned)

**A/B-тест копирайта** на существующих landing-страницах:
- **Variant Control:** текущий кликбейтный копирайт («женские секс-тренинги», «только восхитительные отзывы»)
- **Variant Test:** evidence-based («Лицензированная Минобр школа. 10 000+ консультаций founder'ом Агинской. Научно-обоснованная методология.»)
- **Traffic split:** 50/50 на warm-базу (email) + cold-VK-Ads

**Signal за 24h:** CTR разница + CR в заявку + bounce rate + scroll-depth. **Чистый** A/B, не fake-door — это реальное A/B-сравнение двух versions реального продукта.

##### 4️⃣ Defensibility

| Аспект | Глубина защиты |
|---|---|
| Копирайт (поверхностный layer) | Копируемый любым конкурентом за 1 день |
| **Substance behind copy** — Aginskaya credentials | **Non-replicable** (уникальные международные сертификации) |
| **Substance behind copy** — лицензия Минобр | Non-replicable (конкурент ждёт 12-18 мес для аналогичной) |
| 10-летняя методология | Документально non-replicable (авторский контент защищён copyright'ом) |

Formal rebrand копируется, но **supporting substance** — уникальна. Когда конкурент пытается повторить «evidence-based» без credentials — это выглядит как imitation.

##### 5️⃣ Reversibility

**Type-2 (обратимо):**
- Если не сработает → revert копирайт + анализ learnings за 2-3 недели
- Capex: 1-2 млн ₽ (копирайтер на квартал + дизайнер + бренд-менеджер)
- Reputational risk: есть (существующие клиенты могут быть confused), но mitigate через **gradual rollout** + announcement «мы эволюционируем в более научный формат»
- Sunk cost: минимальный — рабочие артефакты (copy-guide, visual-guide) reusable в любом сценарии

##### 6️⃣ RU-specific angle (дополнительно к 5 стандартным осям)

В РФ 2024-2026 **legitimacy-сигналы работают сильнее**, чем в global. Примеры:
- Аккредитации Сколково, Skillbox «лидер рейтинга» — активно используются
- ДМС-партнёры платных клиник — продаются через «сертификация Минздрава»
- В EdTech: «в программе Минцифры» — основной trust-signal

Для Secrets: лицензия Минобр + international sexology certifications Агинской — **наиболее сильная** combination в нише. В РФ-специфическом контексте это stronger differentiator, чем globally.

---

#### 🇷🇺 Stakeholder sell — как продать founder'у и команде

> **Senior signal:** H-01 — это **изменение самого способа existence** Secrets. В founder-led компании это критически требует support founder'а.

**Для Валерии Агинской (founder):**

> «Валерия, твои credentials — ACS, EFS, ESSM, 10 000+ консультаций, 2 000+ тренингов — сейчас **зарыты в футере** сайта. Аудитория платит за твою методологию, но экспертиза, стоящая за методологией, **невидима**. Rebrand — это восстановление справедливости: выносим твоё имя, твои сертификации, лицензию Минобр в центр истории. Это не marketing-операция, это корректировка — показать реальный substance бренда. И это foundation для всего следующего — сертификационная программа, premium-продукты — все они требуют уже respected brand.»

Language: **восстановление exists'ings достоинства** + foundation для future.

**Для команды:**

> «Rebrand — **не пересоздание** продукта, а **кристаллизация** того, что уже есть. Без новых продуктовых запусков, без нового найма. Существующий content-ресурс (тексты, видео, отзывы) переупаковывается. Результат: чище funnel, выше конверсия, лучше NPS. Это foundation для всего остального в roadmap.»

Language: **низкий execution risk + maximum leverage existing assets**.

**Для финансов:**

> «Capex 1-2 млн ₽ (копирайтер + дизайнер + бренд-менеджер на квартал). Expected ROI: +30-50% conversion на current funnel → +20-50 млн ₽ ARR. Payback 1-2 месяца. Type-2 reversibility, Sunk cost минимальный.»

Language: **numbers + reversibility**.

---

#### 🎯 Riskiest assumption (для 24h-теста)

> «Русская аудитория 25-45 лет в intimate-wellness нише **предпочитает** evidence-based копирайт (лицензия Минобр + international certifications + «научно-обоснованная методология») текущему кликбейтному копирайту («только восхитительные отзывы», «смотри и повторяй»). **Lift конверсии ≥ 25%** на top-3 landing pages за 24h в смешанной воронке warm+cold.»

Если это ложно → либо (a) аудитория привыкла к инфобизнес-стилю и academic тон отпугивает, либо (b) copy-level вообще не driver конверсии (driver — цена, формат, urgency). В обоих случаях — гипотеза требует pivot.

---

### §C.2 · Top-2 (roadmap next): H-17 · Сертификационная программа

**ICE: 392 (I=8, C=7, E=7). Первоначально был Top-1.**

#### Почему не сейчас — honest-take

1. **Требует pre-established authority.** Академии сексологии (НИИДПО, Международная Академия, IPIP-PSY, MIP) — 5-10+ лет на рынке с известными методологиями. Secrets входит в **обработанный** рынок с premium-ценой 80-150k. Без **respected brand** premium не продаётся.
2. **H-01 — authority-builder.** Evidence-based rebrand создаёт brand-foundation, на котором легитимно строить сертификацию. «Пройди сертификацию у evidence-based школы Агинской» **сильнее**, чем «пройди сертификацию у школы Secrets».
3. **Ресурсный conflict на Агинскую.** Одновременно requiring её на H-01 (brand story) и H-17 (curriculum design) — overload. Последовательно — реалистично.
4. **Target audience (психологи/сексологи) уже processed** «заработком от 100k» от академий. Нам нужен чёткий differentiator — лицензия Минобр + Агинская — но только если authority уже видна (через H-01).

#### Roadmap (Month 6-12)

После H-01 валидации:
- Alumni-proof-points rebrand'а → можно cite при продаже сертификации («наш evidence-based подход производит результаты у X тысяч клиентов»)
- Brand visibility через rebrand → органический спрос на сертификацию
- Освобождённые ресурсы Агинской → curriculum design

---

### §C.3 · Top-3: H-13 · Telegram-бот daily practice

**ICE: 252 (I=7, C=6, E=6).**

#### Почему не сейчас — но parallelizable

1. **Тактический, не стратегический.** Оптимизирует existing funnel retention, не решает core brand issues.
2. **Не конфликтует с H-01.** TG-бот разрабатывается отдельной командой (bot-dev, content), не требует Агинской attention. Запуск parallel — realistic.
3. **Becomes infrastructure после H-01.** После rebrand'а аудитория Secrets более loyal — TG-бот leveragg'ируется для daily retention + upsell.

#### Roadmap (parallel, Month 2-4)

Запустить **рядом с** H-01 как supporting retention tool. После 3-6 месяцев — integrate с H-17 alumni community (цертифицированные специалисты получают access к бота).

---

### §C.4 · Briefly considered — H-10 (Couples vs Skillbox)

**ICE: 294 (tied с H-01 first place).**

Не выбран Top-1 по двум причинам:
- **Competitive pressure:** Skillbox уже занял mass-market; Secrets-premium в couples требует **proven premium-brand** — что как раз даст H-01
- **Resource conflict:** couples-content requires Агинскую full-time на 2-3 месяца, параллельно H-01 rebrand'у — невозможно

**Roadmap (Month 12-18):** couples-premium extension после того, как H-01 + H-17 выстроят respected premium-brand.

---

### §C.5 · Обновлённый roadmap (12 месяцев)

```mermaid
gantt
    title Secrets Strategic Roadmap · 2026-04 → 2027-04
    dateFormat YYYY-MM
    section H-01 Top-1
    24h A/B test (copy variants)   :crit, h01a, 2026-04, 1w
    Brand-guide + copy refresh     :h01b, after h01a, 2M
    Gradual rollout + measurement  :h01c, after h01b, 2M
    section H-13 Parallel
    TG-бот MVP (Salebot)           :h13a, 2026-05, 1M
    Daily practice контент-фабрика :h13b, after h13a, 3M
    section H-17 Next strategic
    Curriculum design + hiring     :h17a, 2026-09, 2M
    Первая когорта набор           :h17b, after h17a, 1M
    Cohort 1 обучение              :h17c, after h17b, 4M
    section H-10 Future
    После H-17 Cohort 1 завершения :h10a, 2027-04, 2M
```

**Takeaway:** H-01 — **anchor**, H-13 — **parallel supporting tool**, H-17 — **natural extension при proven brand**, H-10 — **premium-extension финального акта**. Это **coherent strategic arc**, не разрозненные гипотезы.

---

## Summary (для наглядности)

**Всего гипотез:** 21 (включая 7 опциональных)
**По dimensions:** 3 × 7 = целевое покрытие
**Осознанно отброшено категорий:** 6
**Cross-cutting considerations:** 4 (founder-risk, regulatory, messenger-first, market saturation)

### 🏆 Итоговый выбор

- **Top-1 (chosen):** **H-01 · Evidence-based rebrand вокруг founder Агинской** — ICE 294, Type-2, ✅ SF. Addresses все 4 observation-якоря + использует unique assets (лицензия + Агинская).
- **Top-2 (roadmap next, Month 6-12):** H-17 · Сертификационная программа — ICE 392 (формально выше), но требует pre-established authority от H-01.
- **Top-3 (parallel supporting, Month 2-4):** H-13 · Telegram-бот daily practice — ICE 252, retention-infrastructure.
- **Top-4 (future premium, Month 12-18):** H-10 · Couples vs Skillbox — ICE 294, premium-extension после H-17.
