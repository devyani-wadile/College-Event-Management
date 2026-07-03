# College Event Management System (CEMS)

Generated scaffold based on the CEMS Product Requirements Document v1.0.

## Stack
Node.js · Express.js · MongoDB · Mongoose · EJS · REST API

## Getting started
```bash
cp .env.example .env      # then fill in real values
npm install
npm run dev                # requires nodemon (installed as a devDependency)
```

Visit http://localhost:5000

## Structure
- `models/` — Mongoose schemas: User, Event, Registration, Attendance, Certificate
- `controllers/` — business logic for each feature area
- `routes/api/` — REST API endpoints, mounted under `/api`
- `routes/views.routes.js` — server-rendered EJS page routes
- `views/` — EJS templates (layouts, partials, auth, student, organizer, admin)
- `public/css/style.css` — UI theme (Navy / Gold palette from the PRD)
- `middlewares/` — auth, role guard, error handler
- `utils/` — QR code generation, certificate PDF generation, JWT helper

## Roles
`student` · `organizer` · `admin` — enforced via `middlewares/role.middleware.js`
