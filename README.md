# 🍽️ Fooding

**Eat like never before!** Fooding is a full-stack web app that helps you keep track of the food you own, warns you before it expires, and turns whatever is left in your pantry into a recipe.

Built as a team project (4 students) for the *Web- und Mobile Computing* course at HTL — a small SaaS-style CRUD application with authentication, an AI-assisted feature set, and full unit test coverage on both ends.

## ✨ Features

- **Inventory management** — add products with quantity, storage location and expiration date; get a full overview of everything you own.
- **Expiry tracking** — items are flagged as *expiring soon* or *expired*, sorted by urgency (e.g. "expires today", "2 days overdue"), so nothing gets forgotten in the back of the fridge.
- **AI-powered expiry scanning** — snap a photo of a product's best-before label and have the date extracted automatically (via GPT-4o-mini, proxied through the backend).
- **Recipe suggestions** — generate recipes from what's currently in your inventory, optionally guided by dietary preferences (vegetarian, vegan, ...) and free-text wishes.
- **Recipe → shopping list** — describe a dish you want to cook and get a ready-made shopping list of the ingredients you're missing.
- **Shopping list management** — add, check off and manage items independent of recipes.
- **Accounts & profiles** — email/password authentication (JWT), user profile with avatar upload and stats (items tracked, expiring soon, recipes cooked, ...).

## 🧱 Tech stack

| Layer      | Technology |
|------------|------------|
| Frontend   | Vue 3 (Composition API, `<script setup>`), TypeScript, Vue Router, Vite |
| Backend    | Node.js, Express 5, TypeScript |
| Database   | SQLite via `better-sqlite3` |
| Auth       | JSON Web Tokens (`jsonwebtoken`), `bcrypt` password hashing |
| AI         | OpenAI `gpt-4o-mini` (image-based date extraction, recipe generation) |
| Testing    | Jest + Supertest (backend), Vitest + Vue Test Utils (frontend unit), Playwright (frontend e2e) |
| Tooling    | ESLint, oxlint, Prettier, `concurrently` |

## 📁 Project structure

```
Fooding/
├── backend/server/         # Express + TypeScript API
│   ├── src/
│   │   ├── models/         # feature modules (routes + service + repository per resource)
│   │   │   ├── ai/                 # OpenAI proxy (expiry scan, recipe suggestions/wishes)
│   │   │   ├── inventory_item/
│   │   │   ├── product/
│   │   │   ├── recipe/
│   │   │   ├── shopping_list_item/
│   │   │   └── user/
│   │   ├── middleware/     # JWT auth handlers
│   │   ├── db/              # SQLite connection + migrations
│   │   └── app.ts          # Express app entrypoint
│   └── tests/               # Jest unit tests (repositories & services)
├── frontend/                # Vue 3 SPA
│   └── src/
│       ├── views/            # route-level pages (Inventory, Recipes, ShoppingList, Profile, Login, ...)
│       ├── components/       # reusable & UI components
│       ├── services/          # typed API clients
│       ├── composables/, store/, router/
│       └── services/__tests__/ # Vitest unit tests
├── documentation/           # AsciiDoc project docs (proposal, use case, ERD) published via GitHub Pages
└── api-tests.http           # example REST Client requests for manual API testing
```

Each backend resource follows a **routes → service → repository** layering, and every layer is unit tested.

## 🚀 Getting started

### Prerequisites

- Node.js `^20.19.0` or `>=22.12.0`
- npm

### Install

```bash
npm run install:all
```

This installs dependencies for both `backend/server` and `frontend`.

### Configure environment variables

Create a `.env` file inside `backend/server/`:

```env
PORT=3000
CORS_ORIGIN=http://localhost:5173
JWT_SECRET=change-me-to-a-long-random-string
OPENAI_API_KEY=sk-...        # required for expiry scanning & recipe generation
```

Optionally, create a `.env` file in `frontend/` if the API doesn't run on the default `http://127.0.0.1:3000`:

```env
VITE_API_URL=http://127.0.0.1:3000
```

### Run in development

From the project root:

```bash
npm run dev
```

This starts the backend (`http://127.0.0.1:3000`) and the frontend dev server (`http://localhost:5173`) concurrently.

## ✅ Testing

```bash
# backend unit tests (Jest, in-memory SQLite)
cd backend/server && npm test

# frontend unit tests (Vitest)
cd frontend && npm run test:unit

# frontend end-to-end tests (Playwright)
cd frontend && npm run build && npm run test:e2e
```

## 📖 Documentation

Project proposal, use case diagram and entity-relationship diagram live in [`documentation/`](documentation) as AsciiDoc and are published automatically to GitHub Pages on every push to `main` (see [`.github/workflows/docs.yaml`](.github/workflows/docs.yaml)).

## 👥 Team

Lorenz Parzer, Leon Marazovic, Marko Trkulja, Mario Solomun
