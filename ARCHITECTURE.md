# O/ Park-N-Chow — Architecture (Simple)

> **Version:** 2.0 · **Styling rules:** [STYLE_GUIDE.md](./STYLE_GUIDE.md)

---

## 1. What we are building

**O/ Park-N-Chow** is a simple internal web app for **our company's employees**. Employees can log in, see a dashboard, book bike or car parking at the office, order food from the office cafeteria, raise workplace grievances, pay, and manage their profile. Admins (facilities / HR / office administration) manage everything.

**Keep it simple:**

| We use | We do **not** use |
|--------|--------------------|
| Plain **HTML + CSS + JavaScript** in the browser | React, Angular, TypeScript, build tools |
| **Node.js + Express** (JavaScript) for the backend | Databases, ORMs |
| **JSON files** in the `data/` folder to store data | Cloud services |

---

## 2. Modules

| Module | HTML page(s) | Frontend JS | Backend route file | API path | JSON file(s) |
|--------|--------------|-------------|--------------------|----------|--------------|
| Login + Dashboard | `index.html`, `dashboard.html` | `login.js`, `dashboard.js` | `auth.js`, `dashboard.js` | `/api/auth`, `/api/dashboard` | — (reads `users.json` via the Users module's helpers) |
| Bike Parking | `bike-parking.html` | `bike-parking.js` | `bike-parking.js` | `/api/bike-parking` | `bike-slots.json`, `bike-bookings.json` |
| Car Parking | `car-parking.html` | `car-parking.js` | `car-parking.js` | `/api/car-parking` | `car-slots.json`, `car-bookings.json` |
| Admin | `admin.html` | `admin.js` | `admin.js` | `/api/admin` | — (uses other modules' APIs) |
| Payment | `payment.html` | `payment.js` | `payment.js` | `/api/payments` | `payments.json` |
| Register + Profile | `register.html`, `profile.html` | `register.js`, `profile.js` | `users.js` | `/api/users` | `users.json` |
| Grievance | `grievance.html` | `grievance.js` | `grievance.js` | `/api/grievances` | `grievances.json` |
| Food | `food.html` | `food.js` | `food.js` | `/api/food` | `food-items.json`, `food-orders.json` |
| Shared code | — | `js/common/*` | `server.js`, `utils/*` | — | — |

> **Rule:** edit only **your own module's files**. To change shared files (`css/styles.css`, `js/common/`, `backend/utils/`, `server.js`), open a Pull Request for the project lead to review.

---

## 3. High-Level Architecture

```mermaid
flowchart LR
    user["👤 Employee / Admin"]
    subgraph browser["Browser"]
        html["HTML pages<br/>+ styles.css"]
        js["Page JS files<br/>(fetch API)"]
    end
    subgraph backend["Node.js + Express (backend/)"]
        server["server.js<br/>serves pages + API"]
        routes["routes/*.js<br/>one file per module"]
        store["utils/jsonStore.js<br/>read / write JSON"]
    end
    data[("data/*.json")]

    user --> html
    html --> js
    js -- "fetch('/api/...')" --> server
    server --> routes
    routes --> store
    store --> data
```

**In words:**
1. The browser opens an HTML page.
2. The page's JS file calls the backend with `fetch('/api/...')`.
3. Express sends the request to the right route file.
4. The route file reads and writes JSON through `jsonStore.js`.
5. The backend replies with JSON, and the page updates.

One command (`npm start`) runs everything at **http://localhost:3000**. Express serves both the HTML pages and the API, so there are no CORS problems.

### Module connections

```mermaid
flowchart LR
    login["Login"] --> users["Users"]
    dashboard["Dashboard"] --> bike["Bike parking"]
    dashboard --> car["Car parking"]
    dashboard --> food["Food"]
    dashboard --> griev["Grievance"]
    bike --> pay["Payment"]
    car --> pay
    food --> pay
    admin["Admin"] --> users
    admin --> bike
    admin --> car
    admin --> food
    admin --> pay
    admin --> griev
```

- Bike parking, Car parking and Food send users to the **Payment** page to pay.
- Dashboard and Admin only **read or manage** other modules' data **through their APIs**.

---

## 4. Folder Structure

```
orion-amenities-/                  # repository (app: O/ Park-N-Chow)
├── frontend/                      # everything the browser loads
│   ├── index.html                 # Login page
│   ├── pages/
│   │   ├── dashboard.html
│   │   ├── register.html
│   │   ├── profile.html
│   │   ├── bike-parking.html
│   │   ├── car-parking.html
│   │   ├── food.html
│   │   ├── payment.html
│   │   ├── grievance.html
│   │   └── admin.html
│   ├── css/
│   │   ├── styles.css             # SHARED colours + common elements
│   │   └── <module>.css           # optional, page-specific styles
│   ├── js/
│   │   ├── common/                # SHARED helpers
│   │   │   ├── api.js             # apiGet / apiPost / apiPatch / apiDelete
│   │   │   ├── auth.js            # getCurrentUser, requireLogin, requireAdmin, logout
│   │   │   └── ui.js              # showMessage, formatCurrency, formatDate, statusBadge
│   │   ├── login.js  dashboard.js  register.js  profile.js
│   │   ├── bike-parking.js  car-parking.js  food.js
│   │   └── payment.js  grievance.js  admin.js
│   └── assets/
│       ├── images/
│       ├── logos/                 # approved O/ logo files only (see STYLE_GUIDE.md §5)
│       │   ├── oi-logo-black.png  # for light sections
│       │   └── oi-logo-white.png  # for dark sections (to be added)
│       └── fonts/                 # Circular Std + Playfair web fonts (licensed files)
│
├── backend/
│   ├── server.js                  # starts Express, serves frontend/, mounts routes (shared)
│   ├── routes/                    # ONE file per module
│   │   ├── auth.js  dashboard.js  users.js
│   │   ├── bike-parking.js  car-parking.js  food.js
│   │   └── payment.js  grievance.js  admin.js
│   ├── utils/                     # SHARED helpers
│   │   ├── jsonStore.js           # readData, writeData, generateId
│   │   ├── auth.js                # requireLogin, requireAdmin, hashPassword
│   │   ├── response.js            # sendSuccess, sendError
│   │   └── validate.js            # requireFields
│   └── package.json
│
├── data/                          # all app data (JSON)
│   ├── users.json  bike-slots.json  bike-bookings.json
│   ├── car-slots.json  car-bookings.json
│   ├── food-items.json  food-orders.json
│   └── payments.json  grievances.json
│
├── ARCHITECTURE.md                # this file
├── STYLE_GUIDE.md                 # colours, fonts, logo and common elements
├── .gitignore
└── README.md
```

---

## 5. Low-Level Design

### 5.1 How a page is built (frontend)

Every HTML page follows the same pattern:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Food · O/ Park-N-Chow</title>
  <link rel="stylesheet" href="../css/styles.css" />   <!-- always first -->
  <link rel="stylesheet" href="../css/food.css" />     <!-- optional, your own -->
</head>
<body>
  <h1>Food</h1>
  <div id="message"></div>          <!-- success / error messages -->
  <div id="food-list"></div>
  <script type="module" src="../js/food.js"></script>
</body>
</html>
```

Every page JS file follows the same pattern:

```js
// js/food.js
import { apiGet, apiPost } from './common/api.js';
import { requireLogin } from './common/auth.js';
import { showMessage, formatCurrency } from './common/ui.js';

const user = requireLogin();            // redirects to login if not logged in

async function loadMenu() {
  try {
    const items = await apiGet('/api/food/items');
    renderMenu(items);
  } catch (error) {
    showMessage(error.message, 'error');
  }
}

function renderMenu(items) {
  const list = document.getElementById('food-list');
  list.innerHTML = items.map((item) => `
    <div class="card">
      <h3>${item.name}</h3>
      <p>${formatCurrency(item.price)}</p>
      <button class="btn btn-primary" data-id="${item.id}">Add</button>
    </div>`).join('');
}

loadMenu();
```

### 5.2 Shared frontend helpers (`js/common/`)

| File | Functions | What they do |
|------|-----------|--------------|
| `api.js` | `apiGet(url)`, `apiPost(url, body)`, `apiPatch(url, body)`, `apiDelete(url)` | Call `fetch`, add the `x-user-id` header, return `data`, and throw an `Error(message)` on failure |
| `auth.js` | `saveUser(user)`, `getCurrentUser()`, `requireLogin()`, `requireAdmin()`, `logout()` | Keep the logged-in user in `localStorage` (key `orionUser`) and redirect when not allowed |
| `ui.js` | `showMessage(text, type)`, `formatCurrency(n)`, `formatDate(iso)`, `formatDateTime(iso)`, `statusBadge(status)` | Show messages and format values consistently (see the style guide) |

### 5.3 How a route file is built (backend)

```js
// backend/routes/food.js
// Endpoints (prefix /api/food):
//   GET    /items           login   available menu items
//   POST   /items           admin   add a menu item
//   PATCH  /items/:id       admin   update a menu item
import express from 'express';
import { readData, writeData, generateId } from '../utils/jsonStore.js';
import { requireLogin, requireAdmin } from '../utils/auth.js';
import { sendSuccess, sendError } from '../utils/response.js';
import { requireFields } from '../utils/validate.js';

const router = express.Router();
const ITEMS_FILE = 'food-items.json';

// GET /api/food/items?category=
router.get('/items', requireLogin, (req, res) => {
  let items = readData(ITEMS_FILE).filter((item) => item.isAvailable);
  if (req.query.category) items = items.filter((item) => item.category === req.query.category);
  sendSuccess(res, items);
});

// POST /api/food/items
router.post('/items', requireLogin, requireAdmin, (req, res) => {
  const errors = requireFields(req.body, ['name', 'category', 'price']);
  if (errors) return sendError(res, 400, 'Please fill in all required fields.', errors);

  const { name, category, price, isVeg } = req.body;
  const now = new Date().toISOString();
  const newItem = {
    id: generateId(), name, category, price: Number(price), isVeg: Boolean(isVeg),
    isAvailable: true, createdAt: now, updatedAt: now,
  };
  const items = readData(ITEMS_FILE);
  items.push(newItem);
  writeData(ITEMS_FILE, items);
  sendSuccess(res, newItem, 201, 'Menu item added successfully.');
});

// PATCH /api/food/items/:id
router.patch('/items/:id', requireLogin, requireAdmin, (req, res) => {
  const items = readData(ITEMS_FILE);
  const item = items.find((i) => i.id === req.params.id);
  if (!item) return sendError(res, 404, 'Menu item not found.');

  const allowed = ['name', 'category', 'price', 'isVeg', 'isAvailable'];
  allowed.forEach((field) => {
    if (req.body[field] !== undefined) item[field] = req.body[field];
  });
  item.updatedAt = new Date().toISOString();
  writeData(ITEMS_FILE, items);
  sendSuccess(res, item, 200, 'Menu item updated successfully.');
});

export default router;
```

Each route handler does four things, in order:
1. Check login and role (middleware).
2. Validate the input (`requireFields`), and return `400` if it's wrong.
3. Read the JSON, change it and write it back.
4. Send the response with `sendSuccess` / `sendError`, following §5.6.

**Shared backend helpers (`backend/utils/`)**

| File | Function | What it does |
|------|----------|--------------|
| `response.js` | `sendSuccess(res, data, status = 200, message)` | Sends `{ success: true, data, message? }` |
| `response.js` | `sendError(res, status, message, errors)` | Sends `{ success: false, message, errors? }` |
| `validate.js` | `requireFields(body, ['a', 'b'])` | Returns `null` if all fields are present, otherwise `{ a: 'A is required.' }` |
| `auth.js` | `requireLogin`, `requireAdmin`, `hashPassword`, `checkPassword` | Login/role middleware and password helpers |
| `jsonStore.js` | `readData`, `writeData`, `generateId` | The only way to read and write JSON files |

### 5.4 JSON storage (`backend/utils/jsonStore.js`)

```js
import fs from 'fs';
import path from 'path';
import crypto from 'crypto';
import { fileURLToPath } from 'url';

// backend/utils → ../../data, regardless of where `npm start` is run from
const DATA_DIR = path.join(path.dirname(fileURLToPath(import.meta.url)), '..', '..', 'data');

export function readData(fileName) {
  const filePath = path.join(DATA_DIR, fileName);
  if (!fs.existsSync(filePath)) return [];
  return JSON.parse(fs.readFileSync(filePath, 'utf-8'));
}

export function writeData(fileName, records) {
  const filePath = path.join(DATA_DIR, fileName);
  fs.writeFileSync(filePath, JSON.stringify(records, null, 2));
}

export function generateId() {
  return crypto.randomUUID();
}
```

**Rules:**
- Every JSON file is an **array** of objects: `[ { ... }, { ... } ]`.
- Only use `readData` / `writeData`. **Never** use `fs` in your route file.
- Only read and write **your own** JSON files (see §2). Need someone else's data? Call their API from the frontend, or ask them to export a helper function.
- We use the *Sync* file functions on purpose. Node runs one request handler at a time, so a read → change → write inside one handler can't be interrupted by another request.

### 5.5 Data model

Every record has `id` (made by `generateId()`), `createdAt` and `updatedAt` (ISO date strings, set by the server). Field names are **camelCase**; status values are **UPPERCASE**. Money is stored in **whole rupees** (`120` means ₹120.00).

```mermaid
erDiagram
    USER ||--o{ BIKE_BOOKING : makes
    USER ||--o{ CAR_BOOKING : makes
    USER ||--o{ FOOD_ORDER : places
    USER ||--o{ PAYMENT : makes
    USER ||--o{ GRIEVANCE : raises
    BIKE_SLOT ||--o{ BIKE_BOOKING : has
    CAR_SLOT ||--o{ CAR_BOOKING : has
    FOOD_ITEM ||--o{ FOOD_ORDER : "ordered in"
```

| File | Module | Fields |
|------|--------|--------|
| `users.json` | Register + Profile | `id`, `employeeId` (e.g. `ORN1024`, unique), `name`, `email` (company email, unique), `phone`, `department`, `password` (hashed), `role` (`USER` / `ADMIN`), `status` (`ACTIVE` / `INACTIVE`), `createdAt` |
| `bike-slots.json` | Bike Parking | `id`, `code` (`B-001`), `isActive`, `createdAt` |
| `bike-bookings.json` | Bike Parking | `id`, `userId`, `slotId`, `vehicleNumber`, `date`, `startTime`, `endTime`, `amount`, `status`, `paymentId`, `createdAt` |
| `car-slots.json` | Car Parking | `id`, `code` (`C-001`), `isActive`, `createdAt` |
| `car-bookings.json` | Car Parking | same fields as `bike-bookings.json` |
| `food-items.json` | Food | `id`, `name`, `category`, `price`, `isVeg`, `isAvailable`, `createdAt` |
| `food-orders.json` | Food | `id`, `userId`, `items` (`[{ foodItemId, name, price, quantity }]`), `totalAmount`, `status`, `paymentId`, `createdAt` |
| `payments.json` | Payment | `id`, `userId`, `amount`, `type` (`BIKE_BOOKING` / `CAR_BOOKING` / `FOOD_ORDER`), `referenceId`, `method` (`UPI` / `CARD` / `CASH`), `status`, `createdAt` |
| `grievances.json` | Grievance | `id`, `userId`, `category`, `subject`, `description`, `status`, `adminRemarks`, `createdAt` |

**Example record (`bike-bookings.json`)**
```json
[
  {
    "id": "c9e2b1f0-4a1d-4e2b-9a3c-1f2e3d4c5b6a",
    "userId": "6f1c2a1e-7d3b-4b8e-9a51-2f0c3d4e5a61",
    "slotId": "b1a7c3d2-8e9f-4a1b-9c2d-3e4f5a6b7c8d",
    "vehicleNumber": "KL07AB1234",
    "date": "2026-12-16",
    "startTime": "10:00",
    "endTime": "14:00",
    "amount": 40,
    "status": "CONFIRMED",
    "paymentId": "p77d1e2f-3a4b-4c5d-8e9f-0a1b2c3d4e5f",
    "createdAt": "2026-12-15T14:00:00.000Z",
    "updatedAt": "2026-12-15T14:02:00.000Z"
  }
]
```

**Status values (use exactly these):**

| Module | Statuses |
|--------|----------|
| Parking booking | `PENDING` → `CONFIRMED` → `COMPLETED`, or `CANCELLED` |
| Food order | `PENDING` → `CONFIRMED` → `PREPARING` → `DELIVERED`, or `CANCELLED` |
| Payment | `PAID`, `FAILED` |
| Grievance | `OPEN` → `IN_PROGRESS` → `RESOLVED`, or `REJECTED` |

### 5.6 API standards (everyone follows these)

Every module's API is written by a different person, but all of them must **look and behave the same**. A frontend developer should be able to guess any endpoint without asking.

#### 1. URL rules

| Rule | ✅ Do | ❌ Don't |
|------|------|---------|
| Every path starts with `/api/<module-prefix>`, using the prefix from §2 | `/api/food/...` | `/food/...`, `/api/v1/Food/...` |
| Resources are **plural nouns**, **kebab-case**, lowercase | `/api/food/items`, `/api/bike-parking/bookings` | `/api/food/getItems`, `/api/food/item`, `/api/foodItems` |
| One record = collection + `/:id` | `/api/food/items/:id` | `/api/food/items?id=...`, `/api/food/item-by-id` |
| **No verbs** in paths; the HTTP method is the verb | `POST /api/food/orders` | `POST /api/food/createOrder` |
| The logged-in user's own records: `/my` | `GET /api/payments/my` | `/mine`, `/user/:userId`, `/myPayments` |
| The logged-in user's own profile: `/me` | `GET /api/users/me` | `/api/users/profile` |
| Allowed action endings (only these) | `/:id/cancel`, `/:id/status`, `/api/auth/login` | `/:id/approve`, `/:id/doCancel` |
| Max depth: `/api/<prefix>/<resource>/:id/<action>` | `/api/food/orders/:id/status` | `/api/food/orders/:id/items/:itemId/notes` |

#### 2. HTTP methods

| Method | Use for | Example | Success code |
|--------|---------|---------|--------------|
| `GET` | Read a list or one record (never changes data) | `GET /api/food/items` | `200` |
| `POST` | Create a new record | `POST /api/food/orders` | `201` |
| `PATCH` | Change some fields of an existing record, or run an action (`cancel`, `status`) | `PATCH /api/food/items/:id` | `200` |
| `DELETE` | Remove a record (admin only; slots and items are soft-deleted with `isActive: false`) | `DELETE /api/food/items/:id` | `200` |

We do **not** use `PUT`.

#### 3. Request rules

| Rule | Detail |
|------|--------|
| Body format | JSON only (`Content-Type: application/json`), with **camelCase** field names |
| Who sets what | The **server** always sets `id`, `userId` (from the logged-in user), `createdAt`, `updatedAt` and the starting `status`. Ignore these if the client sends them. |
| Filters | Query parameters in camelCase: `?status=PENDING`, `?date=2026-12-16`, `?category=BREAKFAST` |
| Sorting | Lists are **newest first** (`createdAt` descending) unless the module says otherwise |
| IDs | Always UUID strings from `generateId()` |
| Dates | `date` as `YYYY-MM-DD`, `time` as `HH:mm`, timestamps as ISO strings (`2026-12-16T10:00:00.000Z`) |
| Money | Whole rupees as numbers (`120`), never strings like `"₹120"` |
| Status / enum values | UPPERCASE strings from §5.5 (`IN_PROGRESS`), never lowercase or free text |
| Validation | Check every required field with `requireFields()` from `utils/validate.js` before touching any JSON file |

#### 4. Response rules

Every response uses **one of two shapes**, sent **only** through `sendSuccess` / `sendError` from `utils/response.js`:

```json
// Success: list
{ "success": true, "data": [ { "id": "...", "name": "Masala Dosa" } ] }

// Success: one record (optional friendly message)
{ "success": true, "data": { "id": "...", "status": "PENDING" }, "message": "Order placed successfully." }

// Error
{ "success": false, "message": "This slot is already booked. Please choose another time." }

// Validation error (field-level details)
{ "success": false, "message": "Please fill in all required fields.",
  "errors": { "vehicleNumber": "Vehicle number is required.", "date": "Date is required." } }
```

| Rule | Detail |
|------|--------|
| `data` type | A list endpoint returns an **array** (an empty `[]` if nothing is found, never `404`). A single-record endpoint returns an **object**. |
| After create / update | Return the **full saved record**, so the frontend doesn't need a second call |
| After delete | Return `{ "id": "<deleted id>" }` |
| Never return | `password` or any other user's private data |
| Error messages | A full, friendly sentence ending with a full stop, which the UI can show as-is |
| Field names | Same camelCase names as the JSON file. Don't rename fields in responses. |

#### 5. Status codes (use exactly these)

| Code | When | Example message |
|------|------|-----------------|
| `200` | Read, update, action or delete succeeded | — |
| `201` | A record was created | "Booking created successfully." |
| `400` | Missing or invalid input | "Please fill in all required fields." |
| `401` | No or unknown `x-user-id` (not logged in) | "Please log in to continue." |
| `403` | Logged in but not allowed (not an admin, or not your record) | "You don't have permission to do this." |
| `404` | The `:id` doesn't exist | "Booking not found." |
| `409` | Business-rule conflict | "This slot is already booked. Please choose another time." |
| `500` | Unexpected server error (sent automatically by `server.js`) | "Something went wrong. Please try again." |

Never send `200` with `"success": false`.

#### 6. Access rules

| Access | Middleware | Rule |
|--------|-----------|------|
| **anyone** | none | Only `POST /api/auth/login` and `POST /api/users` (register) |
| **login** | `requireLogin` | Every other endpoint. Users can only see or change **their own** records (check `record.userId === req.user.id`, otherwise `403`) |
| **admin** | `requireLogin, requireAdmin` | Lists of everyone's records, `/:id/status`, creating or editing slots and menu items, `DELETE` |

#### 7. Route file rules

- One route file per module in `backend/routes/`, mounted **once** in `server.js`: `app.use('/api/food', foodRoutes);`
- Start the file with a comment listing all of its endpoints (see the template in §5.3).
- Declare `/my` routes **before** `/:id` routes, otherwise Express treats `my` as an id.
- Order of handlers inside the file: `GET` lists → `GET /:id` → `POST` → `PATCH` → `DELETE`.

### 5.7 API list

Every endpoint below follows §5.6. "Login" means the `x-user-id` header is required (`api.js` adds it automatically).

**Auth** — prefix `/api/auth`
| Method | Path | Access | Body | Returns (`data`) |
|--------|------|--------|------|------------------|
| POST | `/api/auth/login` | anyone | `{ email, password }` | user (without password) |

**Users (Register + Profile)** — prefix `/api/users`
| Method | Path | Access | Body | Returns (`data`) |
|--------|------|--------|------|------------------|
| POST | `/api/users` | anyone | `{ employeeId, name, email, phone, department, password }` | new user |
| GET | `/api/users/me` | login | — | my profile |
| PATCH | `/api/users/me` | login | `{ name?, phone?, department? }` | updated profile |
| GET | `/api/users` | admin | — | all users |
| PATCH | `/api/users/:id/status` | admin | `{ status: "ACTIVE" \| "INACTIVE" }` | updated user |

**Dashboard** — prefix `/api/dashboard`
| Method | Path | Access | Body | Returns (`data`) |
|--------|------|--------|------|------------------|
| GET | `/api/dashboard/summary` | login | — | `{ bikeBookings, carBookings, foodOrders, openGrievances, totalPaid }` |

**Bike Parking** — prefix `/api/bike-parking` (**Car Parking** is identical, with prefix `/api/car-parking`)
| Method | Path | Access | Body | Returns (`data`) |
|--------|------|--------|------|------------------|
| GET | `/api/bike-parking/slots?date=` | login | — | slots, each with `isAvailable` |
| GET | `/api/bike-parking/bookings/my` | login | — | my bookings |
| GET | `/api/bike-parking/bookings` | admin | — | all bookings |
| GET | `/api/bike-parking/bookings/:id` | login (own) / admin | — | one booking |
| POST | `/api/bike-parking/bookings` | login | `{ slotId, vehicleNumber, date, startTime, endTime }` | new booking (`PENDING`) |
| PATCH | `/api/bike-parking/bookings/:id/cancel` | login (own) | — | cancelled booking |
| POST | `/api/bike-parking/slots` | admin | `{ code }` | new slot |
| PATCH | `/api/bike-parking/slots/:id` | admin | `{ code?, isActive? }` | updated slot |

**Food** — prefix `/api/food`
| Method | Path | Access | Body | Returns (`data`) |
|--------|------|--------|------|------------------|
| GET | `/api/food/items?category=` | login | — | available menu items |
| GET | `/api/food/orders/my` | login | — | my orders |
| GET | `/api/food/orders` | admin | — | all orders |
| POST | `/api/food/orders` | login | `{ items: [{ foodItemId, quantity }] }` | new order (`PENDING`) |
| PATCH | `/api/food/orders/:id/cancel` | login (own) | — | cancelled order |
| PATCH | `/api/food/orders/:id/status` | admin | `{ status }` | updated order |
| POST | `/api/food/items` | admin | `{ name, category, price, isVeg }` | new item |
| PATCH | `/api/food/items/:id` | admin | `{ name?, category?, price?, isVeg?, isAvailable? }` | updated item |
| DELETE | `/api/food/items/:id` | admin | — | `{ id }` |

**Payment** — prefix `/api/payments`
| Method | Path | Access | Body | Returns (`data`) |
|--------|------|--------|------|------------------|
| GET | `/api/payments/my` | login | — | my payments |
| GET | `/api/payments` | admin | — | all payments |
| GET | `/api/payments/:id` | login (own) / admin | — | one payment |
| POST | `/api/payments` | login | `{ type, referenceId, amount, method }` | new payment (`PAID`) |

**Grievance** — prefix `/api/grievances`
| Method | Path | Access | Body | Returns (`data`) |
|--------|------|--------|------|------------------|
| GET | `/api/grievances/my` | login | — | my grievances |
| GET | `/api/grievances` | admin | — | all grievances |
| GET | `/api/grievances/:id` | login (own) / admin | — | one grievance |
| POST | `/api/grievances` | login | `{ category, subject, description }` | new grievance (`OPEN`) |
| PATCH | `/api/grievances/:id/status` | admin | `{ status, adminRemarks? }` | updated grievance |

**Admin** — prefix `/api/admin`
| Method | Path | Access | Body | Returns (`data`) |
|--------|------|--------|------|------------------|
| GET | `/api/admin/summary` | admin | — | `{ users, bikeBookings, carBookings, foodOrders, payments, openGrievances }` |

> **Adding a new endpoint?** It must follow §5.6, and you must add it to this list in the **same PR**.

### 5.8 Key flows

**Login**

```mermaid
sequenceDiagram
    actor U as User
    participant P as index.html + login.js
    participant S as backend/routes/auth.js
    participant D as data/users.json

    U->>P: Enter email and password
    P->>S: POST /api/auth/login
    S->>D: readData users.json
    alt wrong email or password
        S-->>P: 401 Invalid email or password
        P-->>U: Show error message
    else correct
        S-->>P: 200 user (without password)
        P->>P: saveUser(user) in localStorage
        P-->>U: Go to dashboard.html (admin goes to admin.html)
    end
```

**Book parking and pay** (the same pattern works for food orders)

```mermaid
sequenceDiagram
    actor U as User
    participant B as bike-parking.html
    participant BR as routes/bike-parking.js
    participant PP as payment.html
    participant PR as routes/payment.js

    U->>B: Pick date, time and slot
    B->>BR: POST /api/bike-parking/bookings
    BR->>BR: Check the slot is free
    BR-->>B: 201 booking (PENDING)
    B->>PP: Go to payment.html?type=BIKE_BOOKING&id=...&amount=40
    U->>PP: Choose method and Pay
    PP->>PR: POST /api/payments
    PR->>PR: Save payment (PAID)
    PR->>BR: markBikeBookingPaid(id, paymentId)
    BR->>BR: Booking status CONFIRMED
    PR-->>PP: 201 payment
    PP-->>U: Payment successful
```

**How Payment updates other modules:** each of these modules exports one small function from its route file, which `payment.js` imports and calls after a successful payment:

| Module | Function exported | File |
|--------|------------------|------|
| Bike Parking | `markBikeBookingPaid(bookingId, paymentId)` | `routes/bike-parking.js` |
| Car Parking | `markCarBookingPaid(bookingId, paymentId)` | `routes/car-parking.js` |
| Food | `markFoodOrderPaid(orderId, paymentId)` | `routes/food.js` |

### 5.9 Login & security (simple version)

- Passwords are **hashed** with Node's built-in `crypto` (`hashPassword()` in `utils/auth.js`). Never store or return plain passwords.
- After login, the frontend saves the user (`id`, `name`, `role`) in `localStorage`.
- `api.js` sends `x-user-id` on every request. The backend's `requireLogin` looks that user up, and `requireAdmin` checks `role === 'ADMIN'`.
- Every page calls `requireLogin()` (or `requireAdmin()` on `admin.html`) at the top of its JS file.

> ⚠️ This is fine for a learning project, but **not** secure enough for a real product. Real apps use proper sessions or tokens.

---

## 6. Coding Standards

| Item | Rule | Example |
|------|------|---------|
| File names | kebab-case | `bike-parking.js`, `car-parking.html` |
| Variables / functions | camelCase; functions start with a verb | `loadBookings()`, `totalAmount` |
| Constants | UPPER_SNAKE_CASE | `MAX_HOURS = 12` |
| CSS classes | kebab-case | `.btn-primary`, `.slot-card` |
| HTML ids | kebab-case | `id="booking-form"` |
| JSON fields | camelCase | `vehicleNumber` |
| Status values | UPPERCASE | `IN_PROGRESS` |

**General rules**
- Use `const` / `let` (never `var`), `async/await` with `try/catch`, and `===` (never `==`).
- Use ES modules everywhere (`import` / `export`). Frontend pages use `<script type="module">`, and the backend `package.json` has `"type": "module"`.
- Keep functions small (< 30 lines) and add a short comment above anything tricky.
- No inline `style="..."` or inline `onclick="..."`; use CSS classes and `addEventListener`.
- Always show a loading message, an empty message and an error message on lists.
- Remove `console.log` before committing.
- Before inserting user-entered text with `innerHTML`, escape it with `escapeHtml()` from `ui.js`.

---

## 7. Git Workflow

- Branches: `main` (stable) ← `develop` (team work) ← `feature/<module>-<short-desc>`, e.g. `feature/food-menu`.
- Commit messages: `feat(food): add menu list`, `fix(payment): show error on failure`.
- Merge into `develop` only through a **Pull Request** reviewed by at least **1 teammate**.
- Pull `develop` every day: `git pull origin develop`.
- Test data you created while trying the app should **not** be committed: run `git restore data/` before committing, unless you intentionally added sample data.

---

## 8. Running the app

```bash
cd backend
npm install        # first time only (installs Express)
npm start          # opens the app at http://localhost:3000
```

`backend/package.json` (minimal):

```json
{
  "name": "park-n-chow-backend",
  "type": "module",
  "scripts": { "start": "node server.js", "dev": "node --watch server.js" },
  "dependencies": { "express": "^4.21.0" }
}
```

Sample logins (in `data/users.json`): `admin@orion.test` / `Admin@123` and `employee@orion.test` / `Employee@123`.

---

## 9. Done checklist (per module)

- [ ] HTML page(s), JS file and route file are in the correct folders
- [ ] Uses `styles.css` classes and colours only (see [STYLE_GUIDE.md](./STYLE_GUIDE.md))
- [ ] Uses `api.js`, `auth.js` and `ui.js` helpers (no custom `fetch` code)
- [ ] Reads and writes only own JSON files, through `jsonStore.js`
- [ ] Every endpoint follows the API standards (§5.6) and is listed in §5.7
- [ ] Responses only use `sendSuccess` / `sendError`, with the correct status codes
- [ ] Input is checked on both frontend and backend
- [ ] Loading, empty, error and success messages shown
- [ ] At least 3 sample records in your JSON file(s)
- [ ] PR reviewed and merged into `develop`
