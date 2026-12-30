# Sweety – Blood Glucose Tracker

A small web app where a diabetes patient records up to 4 blood glucose readings a day and views daily and monthly reports.

**Stack:** React (Vite), Node.js + Express, PostgreSQL.

![Daily report](docs/screenshots/daily-report.png)

## Features

- Sign up and log in. Passwords are hashed with bcrypt, and each user sees only their own readings.
- Add, view, edit and delete readings, with a clear message when a rule is broken.
- Daily, month-to-date and previous-month reports: highest, lowest, average and number of readings.
- Bonus: pagination on `GET /api/readings`, and a Docker Compose file for the app and PostgreSQL.

## Quick start with Docker

Copy `server/.env.example` to `server/.env` and set `JWT_SECRET`. Then, from the project root:

```bash
docker compose up -d --build --wait
docker compose exec app node scripts/seed.js
```

Open http://localhost:4000 and log in with `demo@gmail.com` / `demo123`. Stop it with `docker compose down`; your data is kept.

## Setup for development

You need Node.js 22 or newer, and either Docker or your own PostgreSQL.

### 1. Install

```bash
cd server && npm install
cd ../client && npm install
```

### 2. Configure

In `server/`, copy `.env.example` to `.env` and set `JWT_SECRET`. The file explains each variable.

### 3. Set up the database

**With Docker**, from the project root:

```bash
docker compose up -d --wait db
docker compose exec db createdb -U postgres sweety_test
```

**With your own PostgreSQL**, create the two databases and update both URLs in `server/.env`:

```bash
createdb -U postgres sweety
createdb -U postgres sweety_test
```

Then create the tables and the demo user, from `server/`:

```bash
npm run db:setup
npm run db:seed
```

Demo login: `demo@gmail.com` / `demo123`

### 4. Run

Use two terminals. If the Docker app is running, stop it first with `docker compose stop app`, because both use port 4000.

```bash
cd server && npm run dev    # API on http://localhost:4000
cd client && npm run dev    # app on http://localhost:5173
```

Open http://localhost:5173.

### 5. Test

```bash
cd server && npm test
```

The tests run the real API against `TEST_DATABASE_URL`. **They delete everything in that database**, and they refuse to run if it is the same as `DATABASE_URL`.

## API

All routes except register and login need an `Authorization: Bearer <token>` header. Errors look like `{ "error": "message" }`.

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Create an account (`name`, `email`, `password`) |
| POST | `/api/auth/login` | Log in (`email`, `password`) |
| GET | `/api/readings?page=1&limit=20` | List readings, newest first |
| POST | `/api/readings` | Add a reading (`date`, `slot`, `value`) |
| PUT | `/api/readings/:id` | Edit a reading |
| DELETE | `/api/readings/:id` | Delete a reading |
| GET | `/api/reports/:type?date=2026-10-15` | `daily`, `month-to-date` or `monthly` |

Slots are `morning`, `after_breakfast`, `after_lunch` and `after_dinner`.

## Screenshots

**[Watch the demo walkthrough video (docs/demo.mp4)](docs/demo.mp4)**

| | |
|---|---|
| ![Login](docs/screenshots/login.png) | ![Validation error](docs/screenshots/validation-error.png) |
| ![Month-to-date report](docs/screenshots/month-to-date-report.png) | ![Monthly report](docs/screenshots/monthly-report.png) |

<img src="docs/screenshots/mobile.png" alt="Mobile view" width="280">

## Notes

### Assumptions

- **"Today" follows one time zone**, set by `APP_TIMEZONE` (India by default). Users in other time zones could see a date accepted or rejected a few hours early or late.
- **The 4-per-day limit and the one-per-slot rule overlap**, because there are 4 slots. When a day is full, the user sees the 4-per-day message. Otherwise a repeated slot shows the duplicate message.
- **The database also enforces the rules.** A unique constraint on user, date and slot stops duplicates even when two requests arrive together.
- **The monthly report covers the month before the selected date**, as in the brief, so the app labels it "Previous month".
- **Validation lives in the API only.** The form shows the API's messages, so the rules are written once.
- **The app does not label readings as high or low.** Targets differ between patients, so that is a decision for a doctor.

### With more time

- Keep the login token in an httpOnly cookie. It is in `localStorage` now, which is simpler but readable by any script on the page.
- Limit repeated login attempts, and add password reset and email verification.
- Add a monthly line chart, and React Testing Library tests for the reading form.
- Use versioned database migrations instead of a single `schema.sql`.
