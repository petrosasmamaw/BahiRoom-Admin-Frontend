# BahiRoom — Admin Dashboard

Administrator dashboard for the BahiRoom hotel reservation platform.

## Features

- Platform dashboard
- Client and hotel management
- Reservation overview

## Tech Stack

React · Vite · Redux Toolkit · React Router

## Getting Started

This app needs the BahiRoom API running; see that project for the backend setup.

```bash
git clone https://github.com/petrosasmamaw/BahiRoom-Admin-Frontend.git
cd BahiRoom-Admin-Frontend
npm install
npm run dev
```

Create a `.env` file in the project root:

```env
VITE_API_BASE=http://localhost:5000/api
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_KEY=your_supabase_anon_key
```

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## Author

**Petros Asmamaw** — [@petrosasmamaw](https://github.com/petrosasmamaw)
