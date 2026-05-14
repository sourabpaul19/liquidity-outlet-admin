# SQL Mirror — both layers added

This project was upgraded so that **every field of every SQL table** in the
MySQL `liquiditybars` database is reflected in MongoDB, in TWO ways:

## 1) Existing app models (Admin, User, Outlet, Order, ...) extended
Every existing Mongoose schema now also carries every column of its SQL
counterpart (with the exact SQL field name + a `sqlId` key). So you can keep
using your current code AND read/write SQL-compatible data on the same doc.

| Model | Mirrors SQL table |
|-------|-------------------|
| Admin | `admins` |
| User | `users` |
| Outlet | `shops` |
| Order | `orders` |
| VaultItem | `vault_products` |
| VaultOutlet | `vault_shops` |
| VaultOrder | `vault_orders` |
| WalletTransaction | `wallets` |
| Payment | `payment_receivables` |
| Event | `events` |
| OutletTransaction | `outlet_transactions` |
| Employee | `outlet_users` |
| MenuItem / Stock | `products` |
| StockMovement | `stock_logs` |
| Table | `tables` |
| Slot | `slots` |
| TableBooking | `table_bookings` |
| LedgerEntry | `outlet_ledger` |
| Tip / Commission | `orders` (commission/tip columns) |

## 2) `src/sqlMirror/` — pure SQL mirror collections
Separately, all 51 SQL tables are mirrored as `sql_<table>` collections so
you can ingest the entire SQL DB 1:1 without touching app models.

## Sync the SQL data into Mongo

```bash
npm install
cp .env.example .env
npm run sync:sql
```

After it finishes, the `sql_<table>` collections will be populated and you
can also use `sqlId` on the app-level docs to cross-reference.
