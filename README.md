# Full-Stack Stock Trading Platform

![React](https://img.shields.io/badge/React-Frontend-61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-API-339933)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248)

**One-line summary:** A full-stack trading dashboard inspired by Zerodha, with account authentication, watchlists, holdings, positions, funds, and order management.

**Live demo:** [Open the deployed application](https://zerodha-frontend-taupe.vercel.app)

## Production Deployment

- **Render API**: Use `backend` as the root directory, `npm install` as the
  build command, and `npm start` as the start command. Configure `MONGO_URL`,
  `TOKEN_KEY`, `FRONTEND_URL=https://zerodha-frontend-taupe.vercel.app`, and
  `DASHBOARD_URL=https://zerodha-dashboard-xi.vercel.app`.
- **Vercel landing app** (`frontend`): Set
  `REACT_APP_API_URL=https://zerodha-backend-lp6r.onrender.com` and
  `REACT_APP_DASHBOARD_URL=https://zerodha-dashboard-xi.vercel.app`.
- **Vercel dashboard** (`dashboard`): Set
  `REACT_APP_API_URL=https://zerodha-backend-lp6r.onrender.com` and
  `REACT_APP_LANDING_URL=https://zerodha-frontend-taupe.vercel.app`.

The API listens on Render's `PORT`. Set Render's health check path to
`/health`; requesting
`https://zerodha-backend-lp6r.onrender.com/health` returns the API and database
status. Rebuild both Vercel projects after changing their environment
variables. Local development uses ports 3000, 3001, and 3002 by default.

## Problem

The project provides a web interface for learning how the core screens of a trading platform work, including public landing pages, user login, a portfolio dashboard, and order creation/removal.

It is a software demo, not a licensed brokerage or live trading service.

## Key Features

- User signup and login with username, email, and password
- Session verification and logout
- Dashboard summary and account profile
- Stock watchlist with buy actions and a doughnut chart
- Holdings table with quantity, average cost, current price, and P&L calculations
- Positions table using local dashboard data
- Order creation, order history, and order deletion
- Funds overview and separate landing-page support/product/pricing sections
- Separate landing and dashboard applications

## Tech Stack

| Tool | Role |
| --- | --- |
| React 19 | Public landing pages and authentication UI |
| React 18 | Trading dashboard UI |
| React Router | Client-side routes in both React applications |
| Axios | HTTP requests between the frontend apps and Express API |
| Material UI | Dashboard icons and tooltips |
| Chart.js / react-chartjs-2 | Doughnut and vertical chart components |
| Node.js | JavaScript runtime for the backend |
| Express 5 | REST API and route handling |
| MongoDB / Mongoose | User, holding, position, and order data |
| bcryptjs | Password hashing |
| JSON Web Token | Stateless session token generation and verification |
| cookie-parser / CORS | Cookie parsing and cross-origin request control |
| Vercel | Frontend and dashboard deployment |
| Render | Backend deployment |

## Architecture

The repository contains three independent applications:

```text
frontend  -> Public website and authentication
dashboard -> Authenticated trading dashboard
backend   -> Express REST API and MongoDB models
```

The landing app sends signup and login requests to the API. After authentication, it sends the browser to the dashboard. The dashboard verifies the session and adds a JWT bearer token to API requests as a fallback for cross-origin cookie restrictions.

```text
Full-Stack-Stock-Trading-Platform/
├── frontend/
│   ├── public/
│   └── src/
│       ├── landing_page/
│       │   ├── about/
│       │   ├── home/
│       │   ├── pricing/
│       │   ├── product/
│       │   ├── signup/
│       │   └── support/
│       ├── config.js
│       └── index.js
├── dashboard/
│   ├── public/
│   ├── build/       # Existing production build
│   └── src/
│       ├── components/
│       ├── data/
│       ├── config.js
│       └── index.js
├── backend/
│   ├── Controllers/
│   ├── Middleware/
│   ├── Routes/
│   ├── model/
│   ├── schemas/
│   ├── util/
│   └── index.js
└── README.md
```

## Database Models

MongoDB is connected through Mongoose.

| Model | Fields |
| --- | --- |
| `User` | `email`, `username`, `password`, `createdAt` |
| `Holding` | `name`, `qty`, `avg`, `price`, `net`, `day` |
| `Position` | `product`, `name`, `qty`, `avg`, `price`, `net`, `day`, `isLoss` |
| `Order` | `userId`, `name`, `qty`, `price`, `mode`, `createdAt` |

The order collection is associated with a user through `userId`. The holdings page loads data from MongoDB; the positions page currently uses static data in `dashboard/src/data/data.js`. TODO: document or add an existing data-seeding process for initial holdings.

## API Routes

### Authentication

| Method | Route | Purpose |
| --- | --- | --- |
| `POST` | `/auth/signup` | Create a user and issue a session |
| `POST` | `/auth/login` | Authenticate a user and issue a session |
| `POST` | `/auth/verify` | Verify the cookie or bearer token |
| `POST` | `/auth/logout` | Clear the authentication cookie |

### Protected trading data

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/allHoldings` | Return holdings |
| `GET` | `/allPositions` | Return positions |
| `GET` | `/orders` | Return orders owned by the authenticated user |
| `POST` | `/newOrder` | Create a buy order for the authenticated user |
| `DELETE` | `/orders/:id` | Delete an order owned by the authenticated user |

`/orders`, `/newOrder`, `/allHoldings`, and `/allPositions` require authentication.

## Authentication and Security

- Passwords are hashed with bcrypt before a user document is saved.
- Sessions use signed JWTs with a three-day expiry.
- JWTs can arrive in an HTTP-only cookie or an `Authorization: Bearer <token>` header.
- Production cookies use `Secure` and `SameSite=None`; local cookies use `SameSite=Lax`.
- Dashboard API requests use credentialed Axios requests and a bearer-token fallback.
- CORS allows configured frontend/dashboard origins plus the local development origins.
- Order reads and deletes are restricted to the authenticated user's `userId`.
- TODO: Review whether `MONGO_URL`, `TOKEN_KEY`, and deployment URLs should be rotated or changed for a new environment.

## Setup

### Prerequisites

- Node.js
- npm
- MongoDB connection

### 1. Clone the repository

```bash
git clone https://github.com/Ankit522coder/Full-Stack-Stock-Trading-Platform.git
cd Full-Stack-Stock-Trading-Platform
```

### 2. Configure the backend

Create `backend/.env`:

```env
MONGO_URL=
TOKEN_KEY=
PORT=3002
FRONTEND_URL=http://localhost:3000
DASHBOARD_URL=http://localhost:3001
NODE_ENV=development
```

Never commit real values for `MONGO_URL` or `TOKEN_KEY`.

Install and start the API:

```bash
cd backend
npm install
npm run dev
```

### 3. Start the landing app

Create `frontend/.env` if custom deployment URLs are needed:

```env
REACT_APP_API_URL=http://localhost:3002
REACT_APP_DASHBOARD_URL=http://localhost:3001
REACT_APP_LANDING_URL=http://localhost:3000
```

Then run:

```bash
cd frontend
npm install
npm start
```

The landing app uses port `3000` by default.

### 4. Start the dashboard

Create `dashboard/.env` if custom URLs are needed:

```env
REACT_APP_API_URL=http://localhost:3002
REACT_APP_LANDING_URL=http://localhost:3000
```

Then run:

```bash
cd dashboard
npm install
npm start
```

The dashboard uses port `3001` by default.

## Screenshots

> Replace these placeholders with project screenshots.

### Landing Page

![Landing page screenshot placeholder](./screenshots/landing-page.png)

### Login and Signup

![Authentication screenshot placeholder](./screenshots/authentication.png)

### Dashboard

![Dashboard screenshot placeholder](./screenshots/dashboard.png)

### Orders

![Orders screenshot placeholder](./screenshots/orders.png)

## Challenges Solved

- Kept the public website, dashboard, and API as separate origins while preserving the authenticated session.
- Added a bearer-token fallback when browsers block cross-site authentication cookies.
- Restricted order history and order deletion to the currently authenticated user.
- Combined MongoDB-backed holdings/orders with dashboard chart components and static demo watchlist data.

## Future Scope

TODO: Confirm planned features with the project author. Potential additions are limited to ideas that are not currently implemented and should be reviewed before being treated as project scope:

- Live market-data integration
- Real holdings and positions updates
- Order validation and more complete trading workflows
- Automated tests for authentication and API ownership rules

## Author

**Ankit Nain**

- [GitHub](https://github.com/Ankit522coder)
- [LinkedIn](https://www.linkedin.com/feed/foryou/)
- [Email](sagarnain18131421@gmmail.com)
