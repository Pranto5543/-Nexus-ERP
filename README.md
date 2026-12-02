# Nexus ERP

A small ERP for one company: customers, sales workflow (draft → confirmed → invoiced → paid),
inventory with low-stock alerts, attendance, leave approval, comment timelines and a daily digest.

**Stack:** Vite + Tailwind (multi-page frontend) · Node/Express API · MySQL · Firebase Authentication

Roles: `admin`, `sales`, `accounting`, `marketing`. Firebase checks the password; the role is stored
in MySQL and checked by the server on every request.

## Run on your PC

Requirements: Node 20+, MySQL (e.g. XAMPP), a Firebase project with Email/Password sign-in turned on.

```bash
npm run setup                 # installs the frontend and server packages
cp .env.example .env          # then fill in the values
# put the Firebase Admin key at server/serviceAccountKey.json
npm run dev                   # API on :5000, website on http://localhost:5173
```

The tables are created automatically the first time the server starts (or run `npm run db:init`).
Sign up with the email in `ADMIN_EMAIL` first: that account becomes the admin.

## Deploy (Render + free cloud MySQL)

1. Create a free MySQL database (e.g. TiDB Cloud Serverless) and note host, port, user, password.
2. On Render: **New → Blueprint**, choose this repository (`render.yaml` sets up the service).
3. Fill in the secret values it asks for. For `FIREBASE_SERVICE_ACCOUNT_JSON`, paste the whole key file.
4. In Firebase console → Authentication → Settings → **Authorized domains**, add your `*.onrender.com` address.

The server builds the website (`npm run build`) and serves it together with the API.

## Project layout

```
client/            pages (HTML) and browser code (src/js), styles (src/css)
server/src/
  routes/          URL → controller, with role checks
  controllers/     request handling
  services/        workflow rules, notifications, chatter, email, digest
  models/db.sql    database schema
```

See `DESIGN-NOTES.md` for UI and feature notes.
