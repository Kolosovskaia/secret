---
title: "Secrets Test Task — Plan Spec"
date: 2026-04-19
type: spec
playbook_ref: docs/playbook/2026-04-19-product-discovery-to-mvp-playbook.md
discovery_ref: docs/research/2026-04-19-secrets-market-analysis.md
---

# Spec: тестовое задание Secrets — план решения

## 1. Контекст задания

**Задача (дословно):** изучить secrets-online.ru → гипотеза развития продукта (или создания нового) → схема MVP + тестирование за 24ч и минимальный бюджет. Формат: A4 (оптимально), Miro/Visio допустимо. Важен **контент**: цифры, гипотезы, обоснование. Срок подачи — 36ч (реально работаем 3ч сегодня).

**Важное уточнение формата:** «24ч + минимальный бюджет» — это **свойства предлагаемого эксперимента**, не execution-время. Deliverable = **бумажный PM-артефакт**, демонстрирующий методологию. Ничего реально запускать, закупать, интервьюировать не нужно.

## 2. Связь с плейбуком

Discovery-отчёт покрывает Phases 0–5 плейбука (framing, product, market, competitors, gaps). Сегодняшняя работа = **Phases 6–9**:

| Playbook Phase | В этой задаче |
|---|---|
| **Phase 6** — Hypotheses | Выбрать **одну** гипотезу развития, сформулировать фальсифицируемо |
| **Phase 7** — MVP design | Подобрать тип MVP под riskiest assumption, нарисовать схему |
| **Phase 8** — Experiment | Experiment card: 24ч + бюджет + метрики + success/kill |
| **Phase 9** — Packaging | A4 one-pager + evidence appendix |

## 3. Гипотеза (Phase 6)

**Источник гипотезы:** discovery-отчёт (`docs/research/2026-04-19-secrets-market-analysis.md`) рекомендует **Направление B** — пивот текущего продукта в подписочную модель (аналог Beducated). Берём эту гипотезу как inherited input.

**Riskiest assumption внутри неё:** «русскоязычная аудитория готова платить подписку за секс-образование». Почему это именно riskiest: весь RF edtech (GetCourse, Skillbox, «Нетология») построен на **lifetime / cohort-based** моделях; подписочные продукты приживаются плохо за пределами media/SaaS. Эксперимент тестирует именно это допущение — остальные элементы гипотезы (сегмент, контент, ценник) уже косвенно поддержаны данными discovery, а монетизационная модель — нет.

**Формулировка гипотезы (по шаблону плейбука, Appendix E):**

> Мы верим, что **женщины 28–45 в партнёрских отношениях, ищущие way to reignite intimacy**, готовы платить **подписку 990–1 490 ₽/мес** за доступ к библиотеке коротких (5–15 мин) видеопрактик + еженедельные challenge'ы для пары, потому что **iRecommend-отзывы жалуются на upselling дорогих марафонов, а iframe-контент Secrets уже существует и окупает lifetime-формат**. **Узнаем, что это верно**, если за 24ч лендинг-теста CR в preorder/waitlist ≥ **3%** при CPC ≤ **60 ₽** (benchmark Yandex Direct для edtech женского сегмента — источник в appendix). **Kill-threshold**: CR ≤ 1% — гипотеза ложна, возвращаемся к lifetime-модели.

**Альтернативы, которые отсеиваем (короткий блок на A4):**
- Курс для послеродовых пар (Направление C1) — отсекаем: требует clinical-credibility, нельзя проверить за 24ч лендингом
- Edu-tainment Telegram-канал (Направление C2) — отсекаем: слабая монетизация, долгий payback
- Доработка текущих марафонов (Направление A) — отсекаем: не отвечает на запрос «развитие/новый продукт», incremental

## 4. MVP (Phase 7)

**Тип MVP:** **fake-door landing + paid traffic** (матрица в плейбуке, Appendix A → риск type = «demand/WTP», ресурсы = низкие, speed = 24ч).

**Что делаем, на схеме:**

```
Yandex Direct / VK Ads → Лендинг (Tilda) → CTA "Забронировать за 1 ₽" → 
  → Thank-you + опрос "что ожидаете увидеть" → Email capture
```

**Состав лендинга (что нарисуем на A4 как wireframe):**
1. Hero: оффер «Secrets Club — библиотека 5-мин практик для пары, 990 ₽/мес»
2. Social proof: лицензия Минобразования + Валерия Агинская
3. Что внутри: 3 категории контента (визуальные тайлы)
4. Pricing: 990 ₽/мес или 8 900 ₽/год (anchor на economy)
5. CTA: «Забронировать за 1 ₽ — первые 100 мест»
6. FAQ: анонимность, устройство доступа, отмена

**Что замеряем:**
- Главная метрика: **preorder CR** (visit → email + 1₽ charge)
- Вспомогательные: CTR объявления, bounce rate, scroll depth, проход опроса
- Вторичный сигнал: выбор tier'а (мес vs год) — indication price sensitivity

## 5. Experiment card (Phase 8)

| Поле | Значение |
|---|---|
| **Assumption** | RU-аудитория 28–45 платит подписку за sex-ed |
| **Test** | Fake-door landing + paid ads, 24ч |
| **Metric** | Preorder CR (email + 1₽) |
| **Success** | CR ≥ 3% при CPC ≤ 60 ₽ → идём в спеку полного MVP |
| **Kill** | CR ≤ 1% → возврат к lifetime, пересмотр стратегии |
| **Pivot** | 1% < CR < 3% → меняем оффер/сегмент, повторный тест (тот же бюджет) |
| **Sample** | ≥ 500 уник. визитов (минимум для ±2pp доверит. интервала при CR=3%) |
| **Duration** | 24ч |
| **Budget** | 5 000 ₽ Yandex Direct + 2 000 ₽ VK Ads + 0 ₽ Tilda (free-tier с кастом-поддоменом) = **~7 000 ₽** |
| **Traffic plan** | Yandex Direct: ключи «как вернуть страсть», «курсы для пар», «онлайн секс-школа» (Wordstat-частотность для A4 — указать **to be validated**, источник Wordstat); VK Ads: ретаргет look-alike по аудитории @secrets_agency и smart-targeting по интересам «отношения», «психология пар» |
| **Risks** | (1) false positive из-за brand recognition Secrets — контроль: лендинг под neutral бренд «Club» без Secrets-логотипа; (2) wrong channel — контроль: два канала параллельно; (3) price-anchor bias — контроль: A/B тест двух ценников (990 vs 1 490) если бюджет позволит |

## 6. Deliverables (Phase 9)

**L1 — A4 one-pager (main submission)** — Figma или Miro:
- Блок 1 (верх): «Что есть сейчас» — продукт, цифры трафика, ключевые гэпы (3 bullet'а)
- Блок 2: Гипотеза + почему она riskiest
- Блок 3 (центр): **MVP-схема** (воронка + wireframe лендинга)
- Блок 4: Experiment card (таблица как выше, ужатая)
- Блок 5 (низ): Success/Kill/Pivot rules + отвергнутые альтернативы

**L2 — Evidence appendix** (markdown в репо, ссылка с A4):
- Источники цифр (Similarweb, iRecommend, Mediascope, benchmark RU edtech CPC/CR)
- Расчёт sample size
- Полная матрица отсеянных альтернатив
- Ссылка на discovery-отчёт

**L3 — Speaker notes** (короткий txt): 5-минутный питч A4 для возможного устного разбора на интервью.

## 7. Почасовая раскладка на 3 часа

| Час | Задача | Артефакт |
|---|---|---|
| **0:00–0:30** | Phase 6: финализировать гипотезу + отвергнутые альтернативы | Раздел 3 этого spec → в draft A4 |
| **0:30–1:15** | Phase 7: MVP scheme + wireframe лендинга | Наброски блока 3 A4 |
| **1:15–1:45** | Phase 8: experiment card + sample size + budget table | Раздел 5 → блок 4 A4 |
| **1:45–2:30** | Phase 9: сборка A4 в Figma/Miro | Готовый L1 |
| **2:30–2:50** | Evidence appendix (markdown) | L2 |
| **2:50–3:00** | Speaker notes + self-review | L3 + финальная проверка |

## 8. Assumption log (to flag on A4 или в appendix)

1. CPC benchmark 60 ₽ для edtech-женского сегмента — **confidence B** (опыт отрасли, конкретный источник добавить в appendix или пометить «approx»)
2. CR 3% threshold для fake-door — **confidence B** (индустриальный benchmark для preorder с небольшим friction)
3. Willingness-to-pay 990 ₽/мес — **confidence C** (не валидировано, это именно то, что тест проверит)
4. Brand bias контролируется neutral-брендом — **confidence B** (стандартная практика)

## 9. Что **не** делаем сегодня

- Не запускаем рекламу
- Не покупаем Tilda Pro
- Не пишем копию лендинга дословно (только структуру и hero-оффер)
- Не проводим интервью
- Не сводим TAM/SAM/SOM-таблицу (есть в discovery, ссылкой)

## 10. Success criteria для самого артефакта

A4 должен за 2 минуты дать читателю ответ на:
1. Что сейчас с продуктом?
2. Что предлагаешь?
3. Как проверишь за 24ч и мало денег?
4. Когда поймёшь, что ошиблась?

Если читатель не может ответить — переделываем.

---

## Locked decisions

- **L1 формат:** Miro (frame → PDF export на A4). Обоснование: скорость, нативные PM-элементы, соответствие «дизайн не важен» из задания.
- **Бренд MVP:** neutral «Club» без Secrets-лого на лендинге. Обоснование: контроль brand-bias — иначе false positive из-за узнаваемости Агинской/Secrets исказит сигнал WTP.
- **Hypothesis source:** inherited from discovery (Направление B), эксперимент тестирует riskiest assumption (subscription WTP в RF).
