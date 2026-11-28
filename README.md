# Udyam Registration Form (Steps 1 & 2)

A full-stack copy of the first two steps of India's **Udyam (MSME) registration** form: Aadhaar verification and PAN validation. It has responsive UI, schema validation on both ends, a PostgreSQL store, tests and Docker.

## Features

- **Step 1, Aadhaar**: 12-digit format check, name validation and OTP flow. The Aadhaar number is stored masked (`XXXX-XXXX-1234`).
- **Step 2, PAN and enterprise details**: PAN format, applicant, mobile, email, enterprise type, business activity and address
- **Validation** with Zod on the backend and matching client-side checks
- **Puppeteer** used to read the official portal's form structure and fields
- **PostgreSQL + Prisma** `Registration` model with OTP request/verify timestamps
- **Tests**: Jest + Supertest for the registration API
- **Docker**: `docker-compose.yml` runs the backend and an Nginx-served frontend

## Tech stack

React 19 · Vite · Tailwind CSS v4 · Node.js · Express 5 · Prisma · PostgreSQL · Zod · Puppeteer · Jest · Docker

## Getting started

```bash
npm install                # also runs prisma generate
npx prisma migrate dev
npm run server             # API on :5000

cd client && npm install && npm run dev
```

With Docker:

```bash
docker compose up --build  # frontend on :3000
```

Run the tests:

```bash
npx jest
```

`.env`:

```env
PORT=5000
DATABASE_URL=postgresql://...
```
