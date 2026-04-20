## Secrets — гипотеза развития продукта

Тестовое задание: изучить [secrets-online.ru](https://secrets-online.ru), сформулировать гипотезу развития, спроектировать MVP и эксперимент, который проверяет её **за 24 часа и минимальный бюджет**.

### → Начать здесь: [one-pager (рендер)](https://kolosovskaia.github.io/secret/) · [HTML-исходник](superpowers/specs/2026-04-19-secrets-l1-onepager.html) · [PDF](superpowers/specs/2026-04-19-secrets-l1-onepager.pdf)

Главный артефакт. A4 landscape, 2 минуты на чтение. Содержит: текущую ситуацию, гипотезу, дизайн эксперимента, бюджет, экономику зелёного сценария и правила решения (🟢/🟡/🔴).

---

## Структура репозитория

| Папка | Что внутри | Когда читать |
|---|---|---|
| [`superpowers/specs/`](superpowers/specs/) | One-pager (HTML/PDF) + план решения тестового | Главный deliverable — начать с него |
| [`research/`](research/) | Discovery: профиль компании, анализ рынка, матрица из 21 гипотезы | Если нужны источники цифр и обоснования из one-pager |
| [`playbook/`](playbook/) | PM/BA-плейбук «Product Discovery → MVP», 10 фаз | Метод, по которому собрано всё остальное |
| [`Raw observation/`](./Raw%20observation/) | Сырой research-контекст (до структурирования) | Только для аудита источников |

## Логика навигации

```
one-pager (что предлагаю и как проверить)
   │
   ├─→ research/2026-04-19-secrets-market-analysis.md   — откуда взялась гипотеза
   ├─→ research/01-company-profile.md                   — что есть у Secrets сейчас
   ├─→ research/02-hypotheses-matrix.md                 — 21 альтернатива и почему отсеяны
   └─→ superpowers/specs/2026-04-19-secrets-test-task-plan.md — полный план решения

playbook/2026-04-19-product-discovery-to-mvp-playbook.md — метод (reusable, не про Secrets)
```

## TL;DR гипотезы

- **Что:** подписка 990 ₽/мес на библиотеку коротких практик для пар (нейтральный бренд «Club»)
- **Riskiest assumption:** RF-аудитория готова платить *подписку*, а не разово за курс
- **Тест:** fake-door лендинг + Я.Директ/VK Ads, ~7 000 ₽, 24ч, ≥500 визитов
- **Решение:** CR ≥ 3% → запуск · 1–3% → итерация · ≤ 1% → запасная гипотеза (когортная программа)
