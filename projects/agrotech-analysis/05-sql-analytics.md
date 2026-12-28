# 05 · SQL-аналитика складских остатков

## Вопросы бизнеса

1. Какие товары и в каком количестве могут испортиться в ближайшие 48 часов?
2. Какова закупочная стоимость запасов под риском списания по категориям?
3. На каких товарах глубокая скидка создаёт наибольший риск продажи ниже себестоимости?

Анализ выполнен на таблице `products_stock` в SQLite; исходная выборка содержит 25 товарных позиций.

## Ключевые результаты

| Показатель | Результат | Интерпретация |
|---|---:|---|
| Позиции в критической зоне | **12 из 25** | Срок годности — от 1 до 2 дней |
| Количество единиц в критической зоне | **318** | Требуют приоритетного внимания |
| Закупочная стоимость под риском | **3 850 000 сум** | 12 товаров в пяти категориях |
| Позиции с наценкой ниже 30% | **9** | Молочная продукция и охлаждённое мясо |
| Диапазон наценки у этих позиций | **20,7–29,4%** | Нужна защита BR-02 от уценки ниже себестоимости |

> [!IMPORTANT]
> Приоритетный сценарий — быстро вывести критические остатки в распродажу, при этом для низкомаржинальных позиций применять BR-02.

> [!WARNING]
> В исходных материалах результаты представлены скриншотами. Ниже приведён иллюстративный SQL-шаблон: названия полей нужно сверить с фактической схемой `products_stock`.

## Запросы для воспроизведения логики

<details>
<summary>Позиции со сроком годности в ближайшие 48 часов</summary>

```sql
SELECT
    product_name,
    category,
    quantity,
    expiry_date,
    CAST(julianday(expiry_date) - julianday('now') AS INTEGER) AS days_to_expiry
FROM products_stock
WHERE date(expiry_date) BETWEEN date('now') AND date('now', '+2 days')
ORDER BY expiry_date, quantity DESC;
```

</details>

<details>
<summary>Оценка закупочной стоимости критических остатков по категориям</summary>

```sql
SELECT
    category,
    SUM(quantity) AS units_at_risk,
    SUM(quantity * purchase_price) AS cost_at_risk
FROM products_stock
WHERE date(expiry_date) BETWEEN date('now') AND date('now', '+2 days')
GROUP BY category
ORDER BY cost_at_risk DESC;
```

</details>

<details>
<summary>Товары с наценкой ниже 30%</summary>

```sql
SELECT
    product_name,
    category,
    purchase_price,
    sale_price,
    ROUND((sale_price - purchase_price) * 100.0 / purchase_price, 1) AS markup_pct
FROM products_stock
WHERE purchase_price > 0
  AND (sale_price - purchase_price) * 100.0 / purchase_price < 30
ORDER BY markup_pct;
```

</details>

> [!WARNING]
> ВСТАВИТЬ СКРИНШОТ: критические товары и остатки в ближайшие 48 часов

> [!WARNING]
> ВСТАВИТЬ СКРИНШОТ: закупочная стоимость остатков под риском по категориям

> [!WARNING]
> ВСТАВИТЬ СКРИНШОТ: позиции с наценкой ниже 30%

---

[⬅️ Предыдущий](04-scope-and-risks.md) | [📋 К оглавлению](README.md) | [Следующий ➡️](06-bpmn-processes.md)
