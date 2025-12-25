# Домашнее задание к занятию «Индексы»

### Желонкин Дмитрий
Желаем успехов в выполнении домашнего задания.

### Задание 1

Напишите запрос к учебной базе данных, который вернёт процентное отношение общего размера всех индексов к общему размеру всех таблиц.

```sql
SELECT ROUND(SUM(index_length) * 100.0 / NULLIF(SUM(data_length + index_length), 0), 2) AS index_ratio_percent
FROM information_schema.tables
WHERE table_schema = 'sakila' AND table_type = 'BASE TABLE';
```

![Задание 1](https://github.com/deadwhitepunk/db-hw-05/blob/main/img/image_exrc1.png)

### Задание 2

Выполните explain analyze следующего запроса:
```sql
select distinct concat(c.last_name, ' ', c.first_name), sum(p.amount) over (partition by c.customer_id, f.title)
from payment p, rental r, customer c, inventory i, film f
where date(p.payment_date) = '2005-07-30' and p.payment_date = r.rental_date and r.customer_id = c.customer_id and i.inventory_id = r.inventory_id
```
- перечислите узкие места;
- оптимизируйте запрос: внесите корректировки по использованию операторов, при необходимости добавьте индексы.

До 
```sql
-> Table scan on <temporary>  (cost=2.5..2.5 rows=0) (actual time=12659..12659 rows=391 loops=1)
    -> Temporary table with deduplication  (cost=0..0 rows=0) (actual time=12659..12659 rows=391 loops=1)
        -> Window aggregate with buffering: sum(p.amount) OVER (PARTITION BY c.customer_id,f.title )   (actual time=8222..12357 rows=642000 loops=1)
            -> Sort: c.customer_id, f.title  (actual time=8222..8331 rows=642000 loops=1)
                -> Stream results  (cost=11.1e+6 rows=17.1e+6) (actual time=1.87..3529 rows=642000 loops=1)
                    -> Nested loop inner join  (cost=11.1e+6 rows=17.1e+6) (actual time=1.84..3190 rows=642000 loops=1)
                        -> Nested loop inner join  (cost=9.36e+6 rows=17.1e+6) (actual time=1.81..2936 rows=642000 loops=1)
                            -> Nested loop inner join  (cost=7.65e+6 rows=17.1e+6) (actual time=1.79..2650 rows=642000 loops=1)
                                -> Inner hash join (no condition)  (cost=1.65e+6 rows=16.5e+6) (actual time=1.64..68.3 rows=634000 loops=1)
                                    -> Filter: (cast(p.payment_date as date) = '2005-07-30')  (cost=1.72 rows=16500) (actual time=0.369..10.7 rows=634 loops=1)
                                        -> Table scan on p  (cost=1.72 rows=16500) (actual time=0.334..6.42 rows=16044 loops=1)
                                    -> Hash
                                        -> Covering index scan on f using idx_title  (cost=103 rows=1000) (actual time=0.936..1.16 rows=1000 loops=1)
                                -> Index lookup on r using idx_rental_date_customer (rental_date = p.payment_date)  (cost=0.26 rows=1.04) (actual time=0.00334..0.0039 rows=1.01 loops=634000)
                            -> Single-row index lookup on c using PRIMARY (customer_id = r.customer_id)  (cost=250e-6 rows=1) (actual time=252e-6..277e-6 rows=1 loops=642000)
                        -> Single-row covering index lookup on i using PRIMARY (inventory_id = r.inventory_id)  (cost=250e-6 rows=1) (actual time=199e-6..223e-6 rows=1 loops=642000)

```
Узкие места:

- Временная таблица
- Функция date(p.payment_date) не использует индекс по payment_date
- Сортировка для Partition by 642 тысячи строк

Оптимизированный запрос:
```sql
SELECT CONCAT(c.last_name, ' ', c.first_name) AS customer_name, SUM(p.amount) 
FROM payment p
INNER JOIN rental r ON p.payment_date = r.rental_date 
INNER JOIN customer c ON r.customer_id = c.customer_id
INNER JOIN inventory i ON r.inventory_id = i.inventory_id
INNER JOIN film f ON i.film_id = f.film_id
WHERE p.payment_date >= '2005-07-30' AND p.payment_date < '2005-07-31'
GROUP BY c.customer_id, c.last_name, c.first_name, f.title;
```

Создаем INDEXы:
```sql
CREATE INDEX idx_payment_date ON payment(payment_date);  
CREATE INDEX idx_rental_date_customer ON rental(rental_date, customer_id);
CREATE INDEX idx_inventory_film_id ON inventory(film_id);
```

Вывод EXPLAIN ANALYZE после оптимизации:
```sql
-> Table scan on <temporary>  (actual time=9.88..9.96 rows=634 loops=1)
    -> Aggregate using temporary table  (actual time=9.87..9.87 rows=634 loops=1)
        -> Nested loop inner join  (cost=1032 rows=661) (actual time=0.426..8.15 rows=642 loops=1)
            -> Nested loop inner join  (cost=807 rows=661) (actual time=0.338..6.46 rows=642 loops=1)
                -> Nested loop inner join  (cost=582 rows=661) (actual time=0.285..5.03 rows=642 loops=1)
                    -> Nested loop inner join  (cost=351 rows=634) (actual time=0.235..1.95 rows=634 loops=1)
                        -> Filter: ((r.rental_date >= TIMESTAMP'2005-07-30 00:00:00') and (r.rental_date < TIMESTAMP'2005-07-31 00:00:00'))  (cost=129 rows=634) (actual time=0.209..0.577 rows=634 loops=1)
                            -> Covering index range scan on r using rental_date over ('2005-07-30 00:00:00' <= rental_date < '2005-07-31 00:00:00')  (cost=129 rows=634) (actual time=0.178..0.383 rows=634 loops=1)
                        -> Single-row index lookup on c using PRIMARY (customer_id = r.customer_id)  (cost=0.25 rows=1) (actual time=0.00195..0.00197 rows=1 loops=634)
                    -> Index lookup on p using idx_payment_date (payment_date = r.rental_date)  (cost=0.261 rows=1.04) (actual time=0.00411..0.00466 rows=1.01 loops=634)
                -> Single-row index lookup on i using PRIMARY (inventory_id = r.inventory_id)  (cost=0.24 rows=1) (actual time=0.00204..0.00206 rows=1 loops=642)
            -> Single-row index lookup on f using PRIMARY (film_id = i.film_id)  (cost=0.24 rows=1) (actual time=0.00241..0.00244 rows=1 loops=642)
```
Запрос ускорился с 11s до 42ms. Теперь используется index range scan на rental_date (634 строки), все JOIN'ы по PRIMARY ключам

## Дополнительные задания (со звёздочкой*)
Эти задания дополнительные, то есть не обязательные к выполнению, и никак не повлияют на получение вами зачёта по этому домашнему заданию. Вы можете их выполнить, если хотите глубже шире разобраться в материале.

### Задание 3*

Самостоятельно изучите, какие типы индексов используются в PostgreSQL. Перечислите те индексы, которые используются в PostgreSQL, а в MySQL — нет.

*Приведите ответ в свободной форме.*