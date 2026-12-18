SQL - Structured Query Language
SQL is _declarative_: you describe **what** you want, and the database works out **how** to get it.
## Foundations

### Tables relate through keys

- A **primary key** uniquely identifies each row, like `customers.customer_id`.
- A **foreign key** is a column that points to a primary key in another table, like `orders.customer_id` pointing to `customers.customer_id`.
- That pointer is the "relation": one customer has many orders, one order has many order items.

OutputCopy

```
customers (customer_id PK) ──< orders (order_id PK, customer_id FK) ──< order_items (order_id FK, product_id FK) >── products
```

### The four things SQL does

| Kind                   | Statements                            | Example                   |
| ---------------------- | ------------------------------------- | ------------------------- |
| Query                  | `SELECT`                              | read rows                 |
| Change data (DML)      | `INSERT`, `UPDATE`, `DELETE`, `MERGE` | add or change rows        |
| Define structure (DDL) | `CREATE`, `ALTER`, `DROP`             | tables, indexes           |
| Control                | `BEGIN`, `COMMIT`, `GRANT`            | transactions, permissions |
## Querying data
