# Ukraine tax & payroll data 2026–2027 (ФОП, ЄСВ, мінімальна зарплата, робочі дні)

Відкритий датасет податкових показників України у JSON і CSV: мінімальна зарплата, прожитковий мінімум, ЄСВ, єдиний податок
і військовий збір для ФОП 1–3 групи, ліміти доходу, податковий календар ФОП на 2027 рік і виробничий календар 2027
(робочі дні й норма годин). Для бухгалтерських, HR- і payroll-програм, ботів і таблиць.

Open dataset of Ukrainian tax figures for 2026–2027 (minimum wage, social contribution ЄСВ, single tax for sole proprietors
groups 1–3, income limits, 2027 tax deadlines, 2027 working days). JSON + CSV, UTF-8.

Дані звірено з [podatkyua.com](https://podatkyua.com/) — там же калькулятори й пояснення з посиланнями на закони.
Показники 2025–2027 з JS-функціями (npm-стиль) — у сусідньому репозиторії [ukraine-tax-indicators](https://github.com/kraiwen23/ukraine-tax-indicators); тут — ще й календар ФОП, робочі дні та свята 2027.
Оновлено: 31.12.2026. Ставки 2027 — Закон про Держбюджет-2027 №5119-IX.

## Головне на 2027 рік

| Показник | 2027 | Детально |
|---|---|---|
| Мінімальна зарплата | 9 546 грн | [https://podatkyua.com/minimalna-zarplata-2027/](https://podatkyua.com/minimalna-zarplata-2027/) |
| Прожитковий мінімум (працездатні) | 3 691 грн | [https://podatkyua.com/prozhytkovyi-minimum-2027/](https://podatkyua.com/prozhytkovyi-minimum-2027/) |
| Мінімальний ЄСВ на місяць | 2 100,12 грн | [https://podatkyua.com/esv-2027/](https://podatkyua.com/esv-2027/) |
| Єдиний податок 1 група | 369,10 грн/міс | [https://podatkyua.com/yedynyi-podatok-2027/](https://podatkyua.com/yedynyi-podatok-2027/) |
| Єдиний податок 2 група | 1 909,20 грн/міс | [https://podatkyua.com/fop/2-hrupa/](https://podatkyua.com/fop/2-hrupa/) |
| Єдиний податок 3 група | 5% (3% + ПДВ) | [https://podatkyua.com/fop/3-hrupa/](https://podatkyua.com/fop/3-hrupa/) |
| Військовий збір ФОП 1–2 групи | 954,60 грн/міс | [https://podatkyua.com/viiskovyi-zbir-2027/](https://podatkyua.com/viiskovyi-zbir-2027/) |
| Ліміт доходу 1 / 2 / 3 група | 1 594 182 / 7 961 364 / 11 140 182 грн | [https://podatkyua.com/fop/limity-2027/](https://podatkyua.com/fop/limity-2027/) |
| Базова величина для окладів педагогів | 31 500 грн (постанова КМУ №1683 від 30.12.2026) | [https://podatkyua.com/zarplata-vchytelia/](https://podatkyua.com/zarplata-vchytelia/) |
| Робочих днів у 2027 році | 261 (норма 2 088 год) | [https://podatkyua.com/robochi-dni-2027/](https://podatkyua.com/robochi-dni-2027/) |

## Файли

- `data/indicators.json|csv` — показники 2026 і 2027 (поле `status`: `law` — затверджено законом, `draft` — проєкт).
- `data/fop-tax-calendar-2027.json|csv` — строки сплати й звітності ФОП 1–3 групи на 2027 рік: дата, група, `payment`/`report`, опис.
  Те саме як підписний календар (.ics) для Google/Apple: [https://podatkyua.com/podatkovyi-kalendar-fop-2027/](https://podatkyua.com/podatkovyi-kalendar-fop-2027/).
- `data/working-days-2027.json|csv` — робочі дні й норма годин (40-год. тиждень) по місяцях 2027.
- `data/holidays-2027.json|csv` — святкові дні 2027. Під час воєнного стану вони робочі (Закон №2136-IX, ст. 73 КЗпП не застосовується),
  тому в `working-days-2027` враховано лише суботи й неділі.

## Приклад

```python
import json, urllib.request
u = "https://raw.githubusercontent.com/kraiwen23/ukraine-tax-data-2027/main/data/indicators.json"
d = {x["year"]: x for x in json.load(urllib.request.urlopen(u))}
print(d[2027]["esv_min_month_uah"])  # 2100.12
```

## Застереження

Довідкові дані, не податкова консультація. Перед сплатою звіряйте з податковою (tax.gov.ua) або бухгалтером.
Помилку чи зміну в законі можна повідомити через Issues.

## Ліцензія

CC BY 4.0 — можна використовувати будь-де, зокрема комерційно, з посиланням на джерело:
«Дані: podatkyua.com» (https://podatkyua.com/).
