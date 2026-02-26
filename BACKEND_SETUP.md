# Velocity Backend Setup

## 1) Install dependencies

```bash
npm install
```

## 2) Start backend API

```bash
npm start
```

API runs on: `http://localhost:3000`

## 3) Open website

Run your website with Five Server (or any local web server), then use the site normally.

## Admin authentication

- Default admin username: `admin`
- Default admin password: `ChangeMe123!`
- Legacy PIN fallback: `2406` (for backward compatibility)
- Recommended: change all credentials and JWT secret before production.

Set environment variables before starting server:

### PowerShell

```powershell
$env:ADMIN_USER="admin"
$env:ADMIN_PASSWORD="StrongPasswordHere!"
$env:ADMIN_PIN="1234"
$env:JWT_SECRET="use-a-long-random-secret"
$env:ALLOWED_ORIGIN="http://localhost:5500"
npm start
```

## What is now stored in SQLite

Database file: `data/velocity.db`

- Orders
- Contact messages
- Inventory status (available/sold)

## API endpoints (summary)

- `GET /api/health`
- `POST /api/admin/login`
- `POST /api/admin/verify`
- `GET /api/inventory`
- `PUT /api/inventory/:productId` (admin)
- `POST /api/orders`
- `GET /api/orders` (admin)
- `PATCH /api/orders/:orderId/status` (admin)
- `POST /api/orders/:orderId/mark-sold` (admin)
- `DELETE /api/orders/:orderId` (admin)
- `DELETE /api/orders` (admin)
- `POST /api/contact`
- `GET /api/contact` (admin)
- `DELETE /api/contact/:id` (admin)
- `DELETE /api/contact` (admin)

## Notes

- Frontend still has offline fallback using localStorage if backend is down.
- Admin pages: `orders.html` and `messages.html` use the same username/password unlock flow (token-based).
- Security hardening added: JWT auth, password hashing, rate limiting, security headers, and admin audit logs.
