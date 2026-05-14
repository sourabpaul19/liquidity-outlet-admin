# SQL Mirror — MySQL ↔ MongoDB sync layer

This folder mirrors every table in the **MySQL `liquiditybars`** database as a
Mongoose collection (named `sql_<table>`). Each mirror collection holds *every*
SQL column with the same name + a `sqlId` field that stores the SQL `id` and is
used as the upsert key.

## What you get

* `index.js` – 51 auto-generated Mongoose models, one per SQL table, with
  identical field names and types. Collection names are prefixed with `sql_`
  so they never collide with your existing app collections.
* `sync.js` – CLI tool that connects to MySQL, reads every row and upserts it
  into the matching Mongo collection by `sqlId`.

## Setup

1. Make sure these env vars are in your `.env`:

   ```
   SQL_HOST=localhost
   SQL_PORT=3306
   SQL_USER=liquiditybars
   SQL_PASSWORD=...           # your DB password
   SQL_DATABASE=liquiditybars
   MONGO_URL=mongodb://...
   DB_NAME=liquiditybars
   ```

2. Install dependency once (already added to `package.json`):

   ```
   npm install
   ```

## Run a full sync

```bash
npm run sync:sql
```

Or only specific tables:

```bash
node src/sqlMirror/sync.js users shops products
```

The sync is **idempotent** – re-running it just updates rows whose data
changed in MySQL. Nothing in MongoDB is ever deleted.

## Tables mirrored

```
admins, banners, become_ambassador_requests, carts, categories, cities,
contacts, events, favourites, leads, notifications, orders,
order_cancellation, order_products, outlet_ledger, outlet_notifications,
outlet_transactions, outlet_users, payment_receivables, products,
product_date_prices, product_variations, product_variations_date_prices,
shops, slots, stock_logs, sub_categories, tables, table_bookings,
table_booking_requests, table_carts, table_orders, table_order_products,
tbl_orders, tbl_order_products, temp_carts, users, user_cards,
user_notifications, user_search_keywords, vault_carts, vault_categories,
vault_orders, vault_order_products, vault_products, vault_product_prices,
vault_renew_logs, vault_shops, vault_user_redeems, wallets, watch_lists
```

## Programmatic use inside the app

```js
const { models } = require('./sqlMirror');
// All SQL users that came from MySQL
const sqlUsers = await models.users.find({ is_deleted: 0 });
```

The `sqlId` field is unique + indexed, so look-ups by SQL id are O(log n).
