# Foodbank

Foodbank is an Express/EJS web application for placing, preparing, and delivering food orders. It provides separate customer, restaurant, rider, and administrator workflows backed by Oracle Database.

## Features

- Customer signup/login, restaurant discovery, menu browsing, cart, checkout, and order tracking
- Restaurant signup/login, menu and food management, discounts and gift offers, reviews, and order preparation
- Rider login, available-order pickup, delivery tracking, and picked-order details
- Administrator audit-log viewer
- Password hashing with bcrypt and server-side Express sessions
- Same-origin checks for state-changing requests

## Tech Stack

- Node.js and Express
- EJS templates
- Oracle Database / `node-oracledb`
- bcrypt
- Express sessions

## Prerequisites

- Node.js 18 or newer
- npm
- An accessible Oracle Database instance
- Oracle Instant Client if required by `node-oracledb` thin-client mode

## Environment Configuration

Create a local `.env` file or export these variables in the shell:

```env
ORACLE_USER=foodbank_app
ORACLE_PASSWORD=replace-me
ORACLE_CONNECTION_STRING=localhost:1521/ORCL
SESSION_SECRET=replace-with-a-long-random-value
ADMIN_USERNAME=replace-me
ADMIN_PASSWORD=replace-me
NODE_ENV=development
PORT=3000
```

`ORACLE_USER` must be the least-privileged database account that can access the application tables and procedures.

The application does not contain database or administrator credentials. Rotate any credentials that were previously committed.

For PowerShell:

```powershell
$env:ORACLE_USER="foodbank_app"
$env:ORACLE_PASSWORD="replace-me"
$env:ORACLE_CONNECTION_STRING="localhost:1521/ORCL"
$env:SESSION_SECRET="replace-with-a-long-random-value"
$env:ADMIN_USERNAME="replace-me"
$env:ADMIN_PASSWORD="replace-me"
```

## Installation

```bash
npm install
```

Start the application:

```bash
npm start
```

For development with automatic restarts:

```bash
npm run dev
```

Open `http://localhost:3000`.

## Database Setup

Create an Oracle schema that includes the tables and procedures referenced by `index.js`, including:

- `Customer`
- `Restaurant`
- `Rider`
- `MENU`, `FOOD`, and `OFFER`
- `GIFT`
- `Order`, `ORDER_ITEM`, and `PAYMENT`
- `REVIEW_SYSTEM`
- `LOG_RECORDS`

The application calls stored procedures/functions such as `Add_food`, `pick_order`, `validate_orders`, and `VALID_REVIEWER`.

Grant the application account only the privileges required for the application tables and procedures. Do not grant it DBA or unrestricted schema privileges.

## Running in Production

Set `NODE_ENV=production` and provide a strong `SESSION_SECRET`. The session cookie will then be marked `Secure`, so the application must be served over HTTPS.

Use a process manager or reverse proxy, and keep Oracle credentials in a secret manager or protected environment variables rather than source control.

## Security Notes

- New passwords are hashed with bcrypt.
- Authentication state is stored server-side in an Express session; cookie state is HTTP-only and uses `SameSite=Strict`.
- Customer, restaurant, and rider routes verify that the signed-in role owns the requested resource.
- Mutation routes reject cross-origin requests.
- `/logs` requires an administrator session.
- Do not expose `.env` files or database credentials.

## Project Structure

- `index.js` - Express server, routes, Oracle queries, and authentication
- `public/` - EJS views, images, stylesheets, and browser scripts
- `package.json` - dependencies and npm scripts
