# React Jobs Website

A modern job board built with React and Vite. Browse featured roles, view job details, and add new listings (mocked with `json-server`). Styled with Tailwind CSS.

## Tech Stack
- React 19 + Vite
- React Router
- Tailwind CSS
- json-server (mock API)

## Getting Started

### Prerequisites
- Node.js 18+

### Install
```bash
npm install
```

### Run Dev Servers
- App (Vite):
```bash
npm run dev
```
- Mock API (json-server on port 8000):
```bash
npm run server
```

### Build
```bash
npm run build
```

## Project Scripts
- `npm run dev` – start Vite dev server
- `npm run server` – start json-server on `src/jobs.json`
- `npm run build` – production build
- `npm run preview` – preview production build
- `npm run lint` – run ESLint

## Project Structure
```
src/
  components/     # Reusable UI components
  pages/          # Route pages
  layouts/        # Layout components
  assets/         # Images and static assets
  jobs.json       # Mock data for json-server
```

## Features
- Browse job listings with cards
- View job details page
- Add a job form page (writes to mock API)
- Responsive UI with Tailwind

## Deployment
This is a standard Vite React app and can be deployed to any static host (Netlify, Vercel, GitHub Pages). If your app depends on `json-server`, host a real API or mock endpoints.

## License
MIT
