# **Оптимизация производительности. Профилирование. Мониторинг в MySQL**

> _Разработка проекта_

## Задание:

Анализ и профилирование запроса

## Цель:  

Проанализировать план выполнения запроса и оценить, на чем теряется время.

## Описание:

- взять сложную выборку из предыдущих ДЗ с несколькими `JOIN` и подзапросами
- построить `EXPLAIN` в трех вариантах
- оценить план выполнения запроса и найти самые тяжелые места

Задание со *:  

- оптимизировать запрос с помощью индексов и изменения структуры


## **Выполнено:**

### 1. Исходный запрос

Для анализа был выбран сложный запрос с несколькими соединениями, сортировкой, фильтрацией по JSON и подзапросом:

```
USE otus;

SELECT
    p.purchase_id,
    c.name AS customer_name,
    c.email,
    prd.name AS product_name,
    cat.name AS category_name,
    m.name AS manufacturer_name,
    pr.price,
    p.quantity,
    pr.price * p.quantity AS total_sum,
    p.purchase_date
FROM purchases p
JOIN customers c
    ON p.customer_id = c.customer_id
JOIN products prd
    ON p.product_id = prd.product_id
JOIN categories cat
    ON prd.category_id = cat.category_id
JOIN manufacturers m
    ON prd.manufacturer_id = m.manufacturer_id
JOIN prices pr
    ON p.price_id = pr.price_id
WHERE p.purchase_date BETWEEN '2026-04-01 00:00:00' AND '2026-04-30 23:59:59'
  AND cat.name = 'Ноутбуки'
  AND JSON_UNQUOTE(JSON_EXTRACT(prd.attributes, '$.color')) = 'gray'
  AND pr.price > (
      SELECT AVG(price)
      FROM prices
  )
ORDER BY p.purchase_date DESC;
```

2. Версия MySQL

В ходе проверки версии было установлено, что используется MySQL 8.0.15.
```
SELECT VERSION();
```

Из-за этого команды EXPLAIN ANALYZE и EXPLAIN FORMAT=TREE в данной версии не поддерживаются.

Поэтому анализ выполнялся следующими способами:

1.	обычный EXPLAIN 
2.	EXPLAIN FORMAT=JSON 
3.	фактический запуск запроса 


3. EXPLAIN в трех вариантах

3.1. Обычный EXPLAIN
```
EXPLAIN
SELECT
    p.purchase_id,
    c.name AS customer_name,
    c.email,
    prd.name AS product_name,
    cat.name AS category_name,
    m.name AS manufacturer_name,
    pr.price,
    p.quantity,
    pr.price * p.quantity AS total_sum,
    p.purchase_date
FROM purchases p
JOIN customers c
    ON p.customer_id = c.customer_id
JOIN products prd
    ON p.product_id = prd.product_id
JOIN categories cat
    ON prd.category_id = cat.category_id
JOIN manufacturers m
    ON prd.manufacturer_id = m.manufacturer_id
JOIN prices pr
    ON p.price_id = pr.price_id
WHERE p.purchase_date BETWEEN '2026-04-01 00:00:00' AND '2026-04-30 23:59:59'
  AND cat.name = 'Ноутбуки'
  AND JSON_UNQUOTE(JSON_EXTRACT(prd.attributes, '$.color')) = 'gray'
  AND pr.price > (
      SELECT AVG(price)
      FROM prices
  )
ORDER BY p.purchase_date DESC;
```

3.2. EXPLAIN FORMAT=JSON

EXPLAIN FORMAT=JSON
```
SELECT
    p.purchase_id,
    c.name AS customer_name,
    c.email,
    prd.name AS product_name,
    cat.name AS category_name,
    m.name AS manufacturer_name,
    pr.price,
    p.quantity,
    pr.price * p.quantity AS total_sum,
    p.purchase_date
FROM purchases p
JOIN customers c
    ON p.customer_id = c.customer_id
JOIN products prd
    ON p.product_id = prd.product_id
JOIN categories cat
    ON prd.category_id = cat.category_id
JOIN manufacturers m
    ON prd.manufacturer_id = m.manufacturer_id
JOIN prices pr
    ON p.price_id = pr.price_id
WHERE p.purchase_date BETWEEN '2026-04-01 00:00:00' AND '2026-04-30 23:59:59'
  AND cat.name = 'Ноутбуки'
  AND JSON_UNQUOTE(JSON_EXTRACT(prd.attributes, '$.color')) = 'gray'
  AND pr.price > (
      SELECT AVG(price)
      FROM prices
  )
ORDER BY p.purchase_date DESC;
```

3.3. Фактический запуск запроса
```
SELECT
    p.purchase_id,
    c.name AS customer_name,
    c.email,
    prd.name AS product_name,
    cat.name AS category_name,
    m.name AS manufacturer_name,
    pr.price,
    p.quantity,
    pr.price * p.quantity AS total_sum,
    p.purchase_date
FROM purchases p
JOIN customers c
    ON p.customer_id = c.customer_id
JOIN products prd
    ON p.product_id = prd.product_id
JOIN categories cat
    ON prd.category_id = cat.category_id
JOIN manufacturers m
    ON prd.manufacturer_id = m.manufacturer_id
JOIN prices pr
    ON p.price_id = pr.price_id
WHERE p.purchase_date BETWEEN '2026-04-01 00:00:00' AND '2026-04-30 23:59:59'
  AND cat.name = 'Ноутбуки'
  AND JSON_UNQUOTE(JSON_EXTRACT(prd.attributes, '$.color')) = 'gray'
  AND pr.price > (
      SELECT AVG(price)
      FROM prices
  )
ORDER BY p.purchase_date DESC;
```

4. Анализ тяжелых мест
 
По плану выполнения были выявлены следующие потенциально тяжелые места:

Фильтрация по JSON 
```
JSON_UNQUOTE(JSON_EXTRACT(prd.attributes, '$.color')) = 'gray'
```

Это выражение плохо использует обычные индексы и может приводить к полному просмотру строк.

Сортировка 
```
ORDER BY p.purchase_date DESC
```
Если нет отдельного индекса по purchase_date, MySQL может использовать filesort.

Подзапрос 
```
pr.price > (SELECT AVG(price) FROM prices)
```
Подзапрос требует отдельного вычисления среднего значения.

Несколько JOIN

Запрос использует несколько JOIN, поэтому при отсутствии нужных индексов может расти количество просматриваемых строк и стоимость соединений. 


5. Оптимизация запроса

5.1. Добавлены индексы
```
CREATE INDEX idx_purchases_purchase_date ON purchases(purchase_date);

CREATE INDEX idx_purchases_customer_id ON purchases(customer_id);
CREATE INDEX idx_purchases_product_id ON purchases(product_id);
CREATE INDEX idx_purchases_price_id ON purchases(price_id);

CREATE INDEX idx_products_category_id ON products(category_id);
CREATE INDEX idx_products_manufacturer_id ON products(manufacturer_id);

CREATE INDEX idx_prices_price ON prices(price);
CREATE INDEX idx_categories_name ON categories(name);
```
5.2. Добавлен generated column для цвета товара
```
ALTER TABLE products
ADD COLUMN color_v VARCHAR(50)
GENERATED ALWAYS AS (JSON_UNQUOTE(JSON_EXTRACT(attributes, '$.color'))) STORED;
```

5.3. Добавлен индекс по generated column
```
CREATE INDEX idx_products_color_v ON products(color_v);
```

5.4. Оптимизированный запрос
```
SELECT
    p.purchase_id,
    c.name AS customer_name,
    c.email,
    prd.name AS product_name,
    cat.name AS category_name,
    m.name AS manufacturer_name,
    pr.price,
    p.quantity,
    pr.price * p.quantity AS total_sum,
    p.purchase_date
FROM purchases p
JOIN customers c
    ON p.customer_id = c.customer_id
JOIN products prd
    ON p.product_id = prd.product_id
JOIN categories cat
    ON prd.category_id = cat.category_id
JOIN manufacturers m
    ON prd.manufacturer_id = m.manufacturer_id
JOIN prices pr
    ON p.price_id = pr.price_id
WHERE p.purchase_date BETWEEN '2026-04-01 00:00:00' AND '2026-04-30 23:59:59'
  AND cat.name = 'Ноутбуки'
  AND prd.color_v = 'gray'
  AND pr.price > (
      SELECT AVG(price)
      FROM prices
  )
ORDER BY p.purchase_date DESC;
```

6. EXPLAIN после оптимизации
```
EXPLAIN
SELECT
    p.purchase_id,
    c.name AS customer_name,
    c.email,
    prd.name AS product_name,
    cat.name AS category_name,
    m.name AS manufacturer_name,
    pr.price,
    p.quantity,
    pr.price * p.quantity AS total_sum,
    p.purchase_date
FROM purchases p
JOIN customers c
    ON p.customer_id = c.customer_id
JOIN products prd
    ON p.product_id = prd.product_id
JOIN categories cat
    ON prd.category_id = cat.category_id
JOIN manufacturers m
    ON prd.manufacturer_id = m.manufacturer_id
JOIN prices pr
    ON p.price_id = pr.price_id
WHERE p.purchase_date BETWEEN '2026-04-01 00:00:00' AND '2026-04-30 23:59:59'
  AND cat.name = 'Ноутбуки'
  AND prd.color_v = 'gray'
  AND pr.price > (
      SELECT AVG(price)
      FROM prices
  )
ORDER BY p.purchase_date DESC;
```

EXPLAIN FORMAT=JSON
```
SELECT
    p.purchase_id,
    c.name AS customer_name,
    c.email,
    prd.name AS product_name,
    cat.name AS category_name,
    m.name AS manufacturer_name,
    pr.price,
    p.quantity,
    pr.price * p.quantity AS total_sum,
    p.purchase_date
FROM purchases p
JOIN customers c
    ON p.customer_id = c.customer_id
JOIN products prd
    ON p.product_id = prd.product_id
JOIN categories cat
    ON prd.category_id = cat.category_id
JOIN manufacturers m
    ON prd.manufacturer_id = m.manufacturer_id
JOIN prices pr
    ON p.price_id = pr.price_id
WHERE p.purchase_date BETWEEN '2026-04-01 00:00:00' AND '2026-04-30 23:59:59'
  AND cat.name = 'Ноутбуки'
  AND prd.color_v = 'gray'
  AND pr.price > (
      SELECT AVG(price)
      FROM prices
  )
ORDER BY p.purchase_date DESC;
```

# Итог

В рамках домашнего задания выполнено:
-	выбран сложный запрос с несколькими JOIN и подзапросом 
-	построен EXPLAIN в доступных для MySQL 8.0.15 вариантах 
-	проанализированы тяжелые места плана выполнения 
-	выполнена оптимизация запроса 
-	добавлены индексы 
-	фильтрация по JSON вынесена в generated column с индексом 
-	получен более оптимальный план выполнения 
