# Запросы в кликхаус

## Создание таблиц

```sql
CREATE TABLE orders (
    order_id Int32,
    user_id Int32,
    order_date Date,
    total_amount Float64,
    payment_status String
) ENGINE = MergeTree()
ORDER BY order_id;

CREATE TABLE order_items (
    item_id Int32,
    order_id Int32,
    product_name String,
    product_price Float64,
    quantity Int32
) ENGINE = MergeTree()
ORDER BY item_id;
```

## Импорт данных

```sql
INSERT INTO orders
SELECT
    order_id,
    user_id,
    toDate(order_date),
    total_amount,
    payment_status
FROM s3(
    'https://storage.yandexcloud.net/homework-data-bucket/orders.csv',
    '<key-id>',
    '<key-value>',
    'CSVWithNames',
    'order_id Int32, user_id Int32, order_date String, total_amount Float64, payment_status String'
);

INSERT INTO order_items
SELECT *
FROM s3(
    'https://storage.yandexcloud.net/homework-data-bucket/order_items.txt',
    '<key-id>',
    '<key-value>',
    'CSVWithNames',
    'item_id Int32, order_id Int32, product_name String, product_price Float64, quantity Int32'
)
SETTINGS format_csv_delimiter = ';';
```