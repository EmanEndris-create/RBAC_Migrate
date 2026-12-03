# RBAC Migrate

A practice project for learning PostgreSQL schema migrations alongside a small
role-based access control (RBAC) API. The example models a clinic workflow:
users, patients, appointments, medical records, and prescriptions.

## Requirements

- Node.js and npm
- PostgreSQL

## Getting started

1. Install the project dependencies:

   ```sh
   npm install
   ```

2. Create a PostgreSQL database for local practice.

3. Create a `.env` file in the project root and configure it:

   ```dotenv
   PORT=3000
   DB_HOST=localhost
   DB_PORT=5432
   DB_USER=your_postgres_user
   DB_PASSWORD=your_postgres_password
   DB_NAME=rbac_migrate
   ACCESS_TOKEN_SECRET=replace_with_a_local_secret
   REFRESH_TOKEN_SECRET=replace_with_another_local_secret
   ```

   Use your own local values for the database credentials and secrets. Keep
   `.env` out of version control.

4. Start the server:

   ```sh
   npm run dev
   ```

   Or run it without the development file watcher:

   ```sh
   npm start
   ```

The application connects to PostgreSQL and runs pending migrations from
`src/migrations` when the server starts. Check the console for the migration
result. The API listens on port `3000` by default; set `PORT` to use another
port.

## Practicing migrations

Migration files are numbered SQL scripts in `src/migrations`. They currently
create the user and patient tables, followed by appointments, medical records,
and prescriptions.

## API overview

Routes are mounted under `/api/auth` and `/api/protected`. Protected routes
expect an access token in the `Authorization: Bearer <token>` header, and
individual routes restrict access by role (`admin`, `doctor`, or
`receptionist`).

| Method | Path | Access |
| --- | --- | --- |
| `POST` | `/api/auth/login` | Public |
| `POST` | `/api/auth/signup` | Admin |
| `GET` | `/api/protected/view-patient/:id` | Admin, doctor, receptionist |
| `GET` | `/api/protected/find-patient-info/:id` | Admin, doctor |
| `POST` | `/api/protected/add-patient` | Admin, receptionist |
| `POST` | `/api/protected/add-medical-records/:id` | Admin, doctor |
| `PUT` | `/api/protected/add-prescriptions/:id` | Admin, doctor |

## Project layout

```text
src/
  app.js              Express application and startup
  config/db.js        PostgreSQL connection pool
  migrate.js          Migration runner
  migrations/         Ordered SQL migration files
  controllers/        Route handlers
  middlewares/        Authentication and role authorization
  models/             Database queries
  routes/             API route definitions
  utils/              Token and password helpers
```

## Available scripts

- `npm run dev` — start with Nodemon
- `npm start` — start with Node.js
- `npm test` — not configured yet
