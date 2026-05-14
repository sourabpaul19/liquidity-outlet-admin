# Liquidity Outlet Backend (Node.js) — WIP build (Sprint 1)
```bash
# 1. Install dependencies
yarn install
# or
npm install

# 2. Copy and edit env
cp .env.example .env

# 3. Seed demo data (creates outlet@demo.com / outlet123 + sample menu+stock)
node src/seeders/seed.js

# 4. Start server
node src/server.js
# or for live reload
yarn dev
```

Server starts at **http://localhost:8002**.

---

## 🗂 Project Structure (Sprint 1 scope)

```
liquidity-outlet-backend-nodejs/
├── src/
│   ├── config/
│   │   └── database.js              MongoDB connection
│   ├── controllers/                 (Sprint 1: 6 modules)
│   │   ├── auth.controller.js
│   │   ├── profile.controller.js
│   │   ├── dashboard.controller.js
│   │   ├── employee.controller.js
│   │   ├── menu.controller.js
│   │   └── stock.controller.js
│   ├── middleware/
│   │   ├── auth.middleware.js       Outlet JWT auth (role: outlet_admin)
│   │   └── upload.middleware.js
│   ├── models/                      Mongoose models incl. SQL-parity fields
│   ├── routes/                      (Sprint 1: 6 route files)
│   ├── sqlMirror/                   MySQL → MongoDB sync layer
│   ├── seeders/seed.js
│   └── server.js                    Entry point — port 8002
├── public/uploads/                  Static file uploads
├── API_DOCUMENTATION.md             Full endpoint reference (Sprint 1)
├── SQL_MIRROR_UPDATE.md             SQL-parity & sync notes
├── package.json
└── .env.example
```

---

## 🔐 Default login (after `node src/seeders/seed.js`)

```
Email   : outlet@demo.com
Password: outlet123
```

---



## API endpoints (this build)

See `API_DOCUMENTATION.md` for full request/response examples.

| Module | Base path |
|--------|-----------|
| Auth          | `/api/auth/*`       |
| Profile       | `/api/profile/*`    |
| Dashboard     | `/api/dashboard/*`  |
| Employees     | `/api/employees/*`  |
| Menu          | `/api/menu/*`       |
| Stock         | `/api/stock/*`      |

## Coming next (Sprint 2 backlog)

- Tables · Slots · Table Bookings · Table Orders
- Transactions (Payment From Liquidity) · Ledger
- Tips · Reports
# liquidity-outlet-admin
