# Traveloop

Traveloop is a modern AI-powered travel planning web app with a React/Vite frontend and an Express, PostgreSQL, Prisma backend.

## Features

- JWT authentication with bcrypt password hashing
- Protected dashboard routes
- AI itinerary generation, budget estimation, and activity recommendations
- Trip creation with cover image upload preview
- City and activity search
- Budget analytics with Recharts
- Packing checklist, notes/journal, and profile management
- Responsive glassmorphism UI with dark/light mode and Framer Motion animations

## Tech Stack

Frontend: React, Vite, Tailwind CSS, React Router, Axios, Framer Motion, Recharts, Lucide React, React Hot Toast.

Backend: Node.js, Express, PostgreSQL, Prisma ORM, JWT, bcrypt, OpenAI API.

## Folder Structure

```txt
client/
  src/
    api/
    components/
    hooks/
    layouts/
    pages/
    routes/
    styles/
    utils/
server/
  src/
    controllers/
    middleware/
    prisma/
    routes/
    services/
    utils/
```

## Setup

1. Install dependencies:

```bash
npm install --prefix client
npm install --prefix server
```

2. Create environment files:

```bash
cp client/.env.example client/.env
cp server/.env.example server/.env
```

3. Update `server/.env` with your PostgreSQL connection string and JWT secret:

```env
DATABASE_URL="postgresql://postgres:password@localhost:5432/traveloop?schema=public"
JWT_SECRET="replace-with-a-long-random-secret"
OPENAI_API_KEY=""
```

`OPENAI_API_KEY` is optional. Without it, the backend returns a beginner-friendly fallback itinerary so the app still works locally.

4. Generate Prisma client and run migrations:

```bash
npm run prisma:generate --prefix server
npm run prisma:migrate --prefix server
```

5. Start both apps in separate terminals:

```bash
npm run server
npm run client
```

The frontend runs at `http://localhost:5173` and the API runs at `http://localhost:5000`.

## Main API Routes

- `POST /api/auth/signup`
- `POST /api/auth/login`
- `GET /api/auth/me`
- `GET /api/trips`
- `POST /api/trips`
- `GET /api/trips/:id`
- `PUT /api/trips/:id`
- `DELETE /api/trips/:id`
- `POST /api/ai/itinerary`
- `POST /api/ai/budget`
- `POST /api/ai/recommendations`
- `GET /api/cities/search?q=kyoto`
- `GET /api/activities?category=food`
- `GET /api/expenses`
- `GET /api/packing`
- `GET /api/notes`
- `PUT /api/users/profile`
- `PUT /api/users/password`

## Beginner Notes

The frontend keeps auth state in `localStorage`, Axios attaches the JWT automatically, and protected routes redirect logged-out users to `/login`.

The backend follows a simple MVC shape: routes define URLs, controllers handle request logic, middleware handles cross-cutting concerns, services hold reusable business logic, and Prisma manages database access.
