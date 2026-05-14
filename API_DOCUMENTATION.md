# Liquidity OUTLET Backend — Sprint 1 API Documentation

> **Project:** `liquidity-outlet-backend-nodejs` (Outlet Admin)
> **Base URL:** `http://localhost:8002/api`
> **Default Login (after seed):** `outlet@demo.com` / `outlet123`
>
> **Sprint 1 scope (this build):** Auth · Profile · Dashboard · Employees · Menu · Stock
> Tables / Slots / Bookings / Transactions / Ledger / Tips / Reports → Sprint 2 backlog.

---

## 🚀 How to test in Postman

### Step 1 — Run the seeder once (creates demo outlet)
In your project terminal:
```bash
node src/seeders/seed.js
```

### Step 2 — Login first
- Method: `POST`
- URL: `http://localhost:8002/api/auth/login`
- Headers: `Content-Type: application/json`
- Body (raw → JSON):
```json
{ "email": "outlet@demo.com", "password": "outlet123" }
```
- ✅ Copy `data.token` from the response.

### Step 3 — Use token for ALL other APIs
Add to every other request:
```
Authorization: Bearer YOUR_TOKEN_HERE
Content-Type: application/json
```

> Tip: Save token as Postman environment variable `{{token}}` and use `Bearer {{token}}` everywhere.

---

# 📚 ALL ENDPOINTS

## 1️⃣ AUTH — `/api/auth`

### POST `/api/auth/login`
```json
{ "email": "outlet@demo.com", "password": "outlet123" }
```

### POST `/api/auth/register`
```json
{
  "name": "My New Bar",
  "email": "mybar@example.com",
  "password": "bar123pass",
  "phone": "9876543210",
  "address": "123 Main Street, City"
}
```

### GET `/api/auth/me` 🔒
*No body — returns logged-in outlet*

### PUT `/api/auth/change-password` 🔒
```json
{ "currentPassword": "outlet123", "newPassword": "newpass456" }
```

### POST `/api/auth/forgot-password`
```json
{ "email": "outlet@demo.com" }
```

### POST `/api/auth/logout` 🔒
*No body*

---

## 2️⃣ MY PROFILE / EDIT OUTLET — `/api/profile` 🔒

### GET `/api/profile/me`
*No body — returns full outlet profile with all KYC fields*

### PUT `/api/profile/me`
*This is the "Edit Outlet" form. Send only the fields you want to change.*
```json
{
  "name": "Casa Mezcal",
  "phone": "9876543210",
  "address": "123 Main Street, City",
  "city": "Mumbai",
  "state": "Maharashtra",
  "country": "India",
  "postalCode": "400001",
  "shopImage": "https://example.com/shop.jpg",
  "offerRate": 10,
  "offerText": "10% off on first order",
  "houseRules": "No outside food. Smart casual dress code.",
  "hstNo": "HST123456789",
  "hstImage": "https://example.com/hst.jpg",
  "businessIdProofNo": "BIZ123456",
  "businessIdProofImage": "https://example.com/biz-id.jpg",
  "ownerIdProofCard": "Aadhar 1234 5678 9012",
  "ownerIdProofImage": "https://example.com/owner-id.jpg",
  "openingTime": "11:00",
  "closingTime": "23:00",
  "logo": "https://example.com/logo.png",
  "description": "Premium tequila bar",
  "taxRate": 13
}
```

### PATCH `/api/profile/shop-status`
*Toggle Shop Open/Close (the green "Online" badge)*
```json
{ "isShopOpen": true }
```

---

## 3️⃣ DASHBOARD — `/api/dashboard` 🔒

### GET `/api/dashboard`
*No body — overview: total orders, total order amount, today's orders by status, total tips, received from Liquidity, paid to Liquidity, isShopOpen*

### GET `/api/dashboard/top-sold-items?limit=5`
*Query: `limit` (default 5)*

### GET `/api/dashboard/data-overview`
*No body — total orders, total sales amount, breakdown by Liquor / Food / Vault*

### GET `/api/dashboard/monthly-sales`
*No body — last 12 months sales for the chart*

---

## 4️⃣ EMPLOYEES — `/api/employees` 🔒

### GET `/api/employees?page=1&limit=20&status=&search=`
*Query params only*

### GET `/api/employees/:id`
*No body*

### POST `/api/employees`
```json
{
  "name": "John Doe",
  "email": "john@bar.com",
  "phone": "9999999999",
  "role": "Bartender",
  "salary": 25000,
  "joiningDate": "2026-02-01",
  "identityProofNo": "Aadhar 1234 5678 9012",
  "identityProofImage": "https://example.com/aadhar.jpg",
  "photo": "https://example.com/photo.jpg",
  "address": "Employee address here",
  "status": "Active"
}
```
> `role` examples: `Manager`, `Waiter`, `Bartender`, `Chef`, `Cashier`, `Staff`
> `status`: `Active`, `Inactive`

### PUT `/api/employees/:id`
```json
{ "name": "John Updated", "salary": 28000, "role": "Senior Bartender" }
```

### PATCH `/api/employees/:id/status`
```json
{ "status": "Inactive" }
```

### DELETE `/api/employees/:id`
*No body*

---

## 5️⃣ MENU MANAGEMENT — `/api/menu` 🔒

### GET `/api/menu?page=1&limit=50&category=&type=&status=&isAvailable=&search=`
*Query params only*
> `type` filter: `Food` | `Drink`
> `isAvailable` filter: `true` | `false`

### GET `/api/menu/categories`
*No body — distinct list of categories used by this outlet*

### GET `/api/menu/:id`
*No body*

### POST `/api/menu`
```json
{
  "name": "Jack Daniel's Old No. 7",
  "category": "Whisky",
  "subCategory": "Tennessee",
  "description": "Iconic Tennessee whiskey",
  "image": "https://example.com/jd.png",
  "price": 350,
  "unit": "60ml",
  "type": "Drink",
  "vaultItemId": null,
  "isAvailable": true,
  "status": "Active"
}
```
> `type`: `Food` | `Drink`
> `unit` examples: `60ml`, `1 Plate`, `Glass`, `Bottle`, `750ml`, `1 Pint`

### PUT `/api/menu/:id`
```json
{ "price": 400, "isAvailable": true }
```

### PATCH `/api/menu/:id/availability`
*No body — toggles isAvailable on/off*

### DELETE `/api/menu/:id`
*No body*

---

## 6️⃣ STOCK MANAGEMENT — `/api/stock` 🔒

### GET `/api/stock/categories`
*No body — returns the 12 fixed PHP categories:*
```
["Whisky", "Beer", "Specialty Cocktails", "Vodka", "Gin", "Tequila",
 "Rum", "Wines & Sangria", "Beverage", "Liquor", "Non Alcoholic", "Bar Rail"]
```

### GET `/api/stock?page=1&limit=50&category=&subCategory=&productId=&keyword=&status=`
*Query params only — matches the PHP "Search Data" form (Sub Category, Product, Keyword)*

### GET `/api/stock/:id`
*No body*

### POST `/api/stock`
```json
{
  "menuItemId": null,
  "category": "Whisky",
  "subCategory": "Tennessee",
  "itemName": "Jack Daniel's 750ml",
  "lockPrice": 2500,
  "currentStock": 50,
  "highestPrice": 2800,
  "minimumPrice": 2300,
  "currentPrice": 2600,
  "unit": "Bottle",
  "lowStockAlert": 5,
  "status": "Active"
}
```

### PUT `/api/stock/:id` (update price / stock)
```json
{
  "lockPrice": 2600,
  "currentPrice": 2700,
  "currentStock": 45,
  "highestPrice": 2900,
  "minimumPrice": 2400
}
```

### POST `/api/stock/bulk-add` (BULK STOCK ADD button)
```json
{
  "items": [
    { "stockId": "STOCK_ID_1", "quantity": 10 },
    { "stockId": "STOCK_ID_2", "quantity": 5 }
  ],
  "reason": "New shipment received"
}
```

### POST `/api/stock/deduct` (STOCK DEDUCT button)
```json
{
  "stockId": "STOCK_ID_HERE",
  "quantity": 3,
  "reason": "Manual deduction — broken bottle"
}
```

### GET `/api/stock/movements?page=1&limit=50&stockId=&type=`
*Query params only — audit log of stock changes*
> `type` filter: `ADD`, `DEDUCT`, `BULK_ADD`, `BULK_DEDUCT`

### GET `/api/stock/export`
*No body — full list for CSV export (EXPORT DATA button)*

### DELETE `/api/stock/:id`
*No body*

---

---

# 🎯 Common test flow (current sprint)

```
1. POST /api/auth/login                  → save token
2. GET  /api/auth/me                     → verify login
3. PUT  /api/profile/me                  → fill outlet KYC fields
4. PATCH /api/profile/shop-status        → toggle Shop Open/Close
5. POST /api/employees                   → add a Bartender
6. POST /api/menu                        → add a Whisky item
7. POST /api/stock                       → add stock for the item
8. POST /api/stock/bulk-add              → bulk-add 10 more bottles
9. GET  /api/dashboard                   → see overall stats
10. GET /api/dashboard/top-sold-items    → top sellers
```

🔒 = needs `Authorization: Bearer <token>` header.

# 🗄️ SQL Mirror Layer (MySQL → MongoDB Sync)

Added 2026-05-13. Mirrors every column of every table from the MySQL
`liquiditybars` database into MongoDB so both DBs can hold the same data.

This layer adds **no new HTTP endpoints** — it is a CLI tool plus a set of
Mongoose models that you can `require()` from any controller.

## Configuration (`.env`)

```
SQL_HOST=localhost
SQL_PORT=3306
SQL_USER=liquiditybars
SQL_PASSWORD=********
SQL_DATABASE=liquiditybars
```

## CLI

```bash
npm install                # installs mysql2
npm run sync:sql           # full sync of all 51 tables (idempotent)
node src/sqlMirror/sync.js users shops products   # sync specific tables only
```

The sync uses `bulkWrite` upserts keyed on `sqlId` (the original MySQL `id`).
Re-running it updates changed rows and inserts new rows; nothing is deleted.

## Programmatic use

```js
const { sql } = require('./models');     // or require('./sqlMirror').models

// Each property is a Mongoose model named after the SQL table
await sql.users.find({ is_deleted: 0 });
await sql.orders.findOne({ sqlId: 1234 });
await sql.shops.countDocuments({});
```

## Collections created

All collections are prefixed `sql_` so they never collide with existing app
collections. The 51 mirrored tables are:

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

Each model has `sqlId` (unique, indexed) plus an exact-name field for every
column of the source SQL table.

## 📋 Model field reference (after SQL parity update)

Every existing Mongoose model now carries **all columns** of its SQL counterpart
table in addition to its original fields. Field names match the SQL columns
exactly (snake_case), and a unique `sqlId` is included on every model so MongoDB
docs can be linked back to their original MySQL row.

| Mongoose model | Mirrors MySQL table | Extra SQL columns now on the doc |
|----------------|---------------------|----------------------------------|
| `Admin`              | `admins`              | `phone, address, city, is_super, role_id, is_active, is_deleted` |
| `User`               | `users`               | `mobile, image, gender, dob, otp, is_verified, referral_code, referrer_code, referred_by, is_ambassador, ambassador_code, used_ambassador_code, is_active, is_deleted` |
| `Outlet`             | `shops`               | `image, lat, lng, city_id, rating, review, offer_rate, offer_text, house_rules, gst_no, pan_no, aadhar_no, gst_image, pan_image, aadhar_image, is_fixed_price, start_time, end_time, tax_rate, commission_rate, opening_time, close_time, is_coming_soon, is_active, is_deleted, is_open` |
| `Order`              | `orders`              | `unique_id, device_id, name, email, mobile, someone_else_name, user_id, shop_id, amount, tax_amount, deduct_amount, total_amount, wallet_amount, online_amount, outlet_commission_rate, outlet_commission_amount, transaction_id, payment_type, tips, order_date, order_time, accept_time, ready_time, complete_time, abandone_time, is_abandone_count_start, is_order_abandoned, scanned_by, order_type, table_no, floor, served_by, is_ready, sqaure_order_id, cancellation_reason, deleted_by_user, is_active, is_deleted` |
| `VaultItem`          | `vault_products`      | `category_id, sub_category_id, is_active, is_deleted` |
| `VaultOutlet`        | `vault_shops`         | `vault_category_id, name, image, address, email, phone, rating, review, main_shop_id, is_active, is_deleted` |
| `VaultOrder`         | `vault_orders`        | `unique_id, device_id, user_id, name, email, mobile, amount, tax_amount, deduct_amount, total_amount, end_date, transaction_id, payment_type, has_renewed, is_active, is_deleted` |
| `WalletTransaction`  | `wallets`             | `user_id, credit_type, date_time, transaction_id, pay_id, order_id, is_active, is_deleted` |
| `Payment`            | `payment_receivables` | `shop_id, order_date, commission_amount, tips_amount, tax_amount, cancellation_charge, total_amount, is_active, is_deleted` |
| `Event`              | `events`              | `title, description, image, event_date, event_time, event_place, contact_email, contact_phone, is_active, is_deleted` |
| `OutletTransaction`  | `outlet_transactions` | `shop_id, amount, payment_type, bank_name, payment_details, is_active, is_deleted` |
| `Employee` *(p2)*    | `outlet_users`        | `shop_id, mobile, password, device_type, device_id, type, is_active, is_deleted` |
| `MenuItem` *(p2)*    | `products`            | `category_id, sub_category_id, shop_id, has_variation, image, is_double_shot, double_shot_price, highest_price, lowest_price, current_price, stock_count, stock_alert, is_add_mixture, choice_of_alcohol_sub_category, choice_of_mixture_sub_category, is_active, is_deleted, is_show` |
| `Stock` *(p2)*       | `products`            | (same as MenuItem — products carries the stock fields) |
| `StockMovement` *(p2)* | `stock_logs`        | `shop_id, product_id, type, count, comment, order_id` |
| `Table` *(p2)*       | `tables`              | `shop_id, title, capacity, is_active, is_deleted` |
| `Slot` *(p2)*        | `slots`               | `shop_id, start_time, end_time, comment, is_active, is_deleted` |
| `TableBooking` *(p2)* | `table_bookings`     | `table_id, shop_id, waiter_id, name, mobile, booking_date, booking_time, is_completed, is_active, is_deleted` |
| `LedgerEntry` *(p2)* | `outlet_ledger`       | `order_id, shop_id, amount, type, note, is_active, is_deleted` |
| `Tip` *(p2)*         | `orders` (tips col.)  | full `orders` columns (so commission/tip rows can be filtered) |
| `Commission` *(p2)*  | `orders` (commission) | full `orders` columns |

Every doc also carries a unique `sqlId` (the original MySQL `id`) so you can
join Mongo data back to MySQL when needed.

### Quick examples

```js
// Find Mongo Admin doc by its old MySQL id
const admin = await Admin.findOne({ sqlId: 1 });

// Use legacy fields and SQL fields side-by-side
admin.role        // 'super_admin'  (existing app field)
admin.role_id     // 1              (SQL parity field)
admin.is_active   // 1              (SQL parity field)

// Save a new doc that satisfies both old and new schemas
await Outlet.create({
  name: 'Bar 99',
  email: 'bar99@x.com',
  phone: '9999999999',
  address: '...',
  // SQL parity:
  sqlId: 99,
  is_open: 1,
  is_active: 1,
  tax_rate: 13,
  offer_rate: 5,
  start_time: '11:00',
  end_time: '23:00'
});
```
