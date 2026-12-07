# ParkSlotPilot – Frontend

The web client for **ParkSlotPilot**, a parking slot search and booking platform. It is a single-page app built with React, TypeScript and Vite. It talks to the ParkSlotPilot backend API.

---

## Tech stack

| Area          | Library                                              |
| ------------- | ---------------------------------------------------- |
| UI            | React 19, TypeScript                                 |
| Build / dev   | Vite 7 (SWC)                                         |
| Styling       | Tailwind CSS 4                                       |
| Routing       | React Router 7                                       |
| Server state  | TanStack React Query                                 |
| HTTP          | Axios                                                |
| Forms         | React Hook Form + Yup                                |
| Icons         | react-icons, lucide-react, Heroicons                 |

---

## Features

### Available

- Landing page
- Sign up with email account activation (6-digit code)
- Login with JWT authentication
- Protected routes (`/private/*`)
- Session kept in `sessionStorage` (cleared when the tab closes)
- Dashboard with the user's profile

### Upcoming

- Parking search UI
- Booking interface

---

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) 20.19+ or 22.12+ (required by Vite 7)
- The ParkSlotPilot backend running on `http://localhost:8080`

### Installation

```bash
git clone https://github.com/tmdiallo5/parkslotpilot-frontend.git
cd parkslotpilot-frontend
npm install
```

### Run in development

```bash
npm run dev
```

The app runs on Vite's default port, usually http://localhost:5173.

In development, every request to `/api/*` is forwarded to `http://localhost:8080` (see `vite.config.ts`). To use a different backend address, change the proxy `target` there.

---

## Scripts

| Command           | Description                                  |
| ----------------- | -------------------------------------------- |
| `npm run dev`     | Start the dev server with hot reload         |
| `npm run build`   | Type-check and build for production (`dist/`) |
| `npm run preview` | Serve the production build locally           |
| `npm run lint`    | Run ESLint                                   |

---

## Authentication flow

1. **Sign up**: the user fills in the form, which calls `POST /api/sign-up`.
2. **Activation**: an activation code is emailed to the user. They enter it on `/active`, which calls `POST /api/activate`.
3. **Login**: `POST /api/sign-in` returns a JWT (`bearer`). The JWT is kept in the app's global state and in `sessionStorage`.
4. **Protected pages**: routes under `/private` require a token; without one, the user is sent back to `/`. Authenticated requests send `Authorization: Bearer <token>` (for example `GET /api/profile/read`).

---

## Project structure

```
src/
├── main.tsx            # Entry point – mounts the router
├── App.tsx             # Root: global context + React Query providers
├── routes/             # Route definitions
├── Layout/             # PublicLayout / PrivateLayout (auth guard)
├── pages/account/      # Login and SignUp pages
├── components/         # Landing, dashboard, activation screens, header, footer…
├── context/            # Global auth state (Context + useReducer)
├── services/           # Axios helpers for API calls
└── utils/              # Constants and static UI data
```

---

## Routes

| Path                 | Access    | Description                  |
| -------------------- | --------- | ---------------------------- |
| `/`                  | Public    | Landing page                 |
| `/signup`            | Public    | Create an account            |
| `/signUp-success`    | Public    | Sign-up confirmation         |
| `/active`            | Public    | Enter the activation code    |
| `/accountActivated`  | Public    | Activation confirmation      |
| `/login`             | Public    | Log in                       |
| `/private/dashboard` | Protected | User dashboard               |
