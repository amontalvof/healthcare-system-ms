# 🏥 Healthcare System — Microservices Backend

Backend for a medical appointment booking platform, built as a **NestJS monorepo of event-driven microservices**. Patients can find doctors, book and pay for appointments, and get email notifications. Doctors and admins manage schedules, profiles and data.

**Frontend repo:** [healthcare-client](https://github.com/amontalvof/healthcare-client) (React + TypeScript)

## Architecture

```
                    ┌──────────────────────────────┐
  React client ───► │  API Gateway (HTTP, /api)    │  JWT auth · roles · rate limiting
                    │  Swagger at /api-docs        │  Redis response cache
                    └──────────────┬───────────────┘
                                   │ RabbitMQ (request/response + events)
     ┌──────────┬──────────┬───────┴──┬──────────┬──────────────┐
     ▼          ▼          ▼          ▼          ▼              ▼
   Auth      Patient    Doctor   Appointment  Billing      Notification
 (MongoDB) (PostgreSQL)(PostgreSQL)(PostgreSQL)(MongoDB)      (Brevo)
             Cloudinary Cloudinary               Stripe
```

| Service | Responsibility | Data / integrations |
| --- | --- | --- |
| **api-gateway** | Single HTTP entry point. Validates requests, checks JWT and roles, caches and forwards to the services | Redis, Swagger |
| **auth** | Register, login, email verification codes, resend code | MongoDB, JWT, bcrypt |
| **patient** | Patient profiles and profile image upload | PostgreSQL (TypeORM), Cloudinary |
| **doctor** | Doctors, specialties and accepted insurances | PostgreSQL (TypeORM), Cloudinary |
| **appointment** | Booking, rescheduling, cancelling, and a doctor's booked hours | PostgreSQL (TypeORM) |
| **billing** | Stripe Checkout sessions, webhooks and refunds | MongoDB, Stripe |
| **notification** | Verification and appointment-scheduled emails | Brevo |

## Tech stack

- TypeScript, Node.js
- NestJS (monorepo with `apps/` and a shared `libs/common-utils`)
- RabbitMQ (`@nestjs/microservices`)
- PostgreSQL + TypeORM, MongoDB + Mongoose
- Redis (cache)
- JWT + Passport, role-based guards (Admin, Doctor, Patient)
- Stripe, Brevo, Cloudinary
- Swagger / OpenAPI
- Docker + Docker Compose

## Highlights

- **Role-based access control:** custom `@Roles()` and `@Public()` decorators with JWT and roles guards
- **Validation everywhere:** a global `ValidationPipe` with whitelisting, DTOs using `class-validator`, and env vars checked with Joi
- **Rate limiting** with `@nestjs/throttler`, and **response caching** in Redis
- **Payments:** Stripe Checkout, plus a webhook that confirms payment and triggers refunds on cancellation
- **Async notifications:** the notification service listens for events and sends HTML emails
- **Seed scripts** for users, doctors, specialties and insurances
- **Debuggable in Docker:** each service runs in its own container with its own inspector port (9229–9235), and VS Code launch configs are included

## API overview

All routes are prefixed with `/api`. Full interactive docs are at `/api-docs`.

| Resource | Endpoints |
| --- | --- |
| Auth | `POST /auth/register` · `POST /auth/login` · `POST /auth/verify` · `POST /auth/resend` |
| Patient | `POST /patient` · `POST /patient/image` · `GET /patient` · `GET /patient/:identifier` · `PUT /patient/:id` · `DELETE /patient/:id` |
| Doctor | `POST /doctor` · `GET /doctor` · `GET /doctor/specialties` · `GET /doctor/insurances` · `GET /doctor/:id` · `PATCH /doctor/:id` · `DELETE /doctor/:id` |
| Appointment | `POST /appointment` · `GET /appointment` · `GET /appointment/:id` · `GET /appointment/booked-hours/:doctorId` · `PUT /appointment/:id` · `DELETE /appointment/:id` |
| Billing | `POST /billing/create-payment-session` · `POST /billing/refund` · `POST /billing/stripe-webhook` |

## Getting started

### Prerequisites

- Node.js 20+
- PostgreSQL, MongoDB, Redis and RabbitMQ, either local or hosted (for example CloudAMQP or Redis Cloud)
- Stripe, Brevo and Cloudinary accounts

### Environment variables

Create a `.env` file in the project root:

```bash
NODE_ENV=development
PORT=3000
APP_BASE_URL=http://localhost:3000
CORS_ORIGIN=http://localhost:5173
CORS_METHODS=GET,POST,PUT,PATCH,DELETE

JWT_SECRET=
JWT_EXPIRATION=

CLOUDAMQP_URL=amqp://localhost
REDISCLOUD_URL=redis://localhost:6379
MONGO_DB_URI=mongodb://localhost:27017/healthcare
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_USER=
POSTGRES_PASSWORD=
POSTGRES_DB=

STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
STRIPE_PMC=
STRIPE_RETURN_URL=

BREVO_API_KEY=
BREVO_FROM_EMAIL=

CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

SEED_BASIC_USER=
SEED_BASIC_PASS=
```

### Run locally

```bash
npm install
npm run db:sync          # sync the PostgreSQL schema
npm run start:dev:all    # start the gateway and all services in watch mode
```

### Run with Docker

```bash
docker compose up --build
```

The API is available at `http://localhost:3000/api`, and Swagger at `http://localhost:3000/api-docs`.

## Project structure

```
apps
├── api-gateway    # HTTP entry point, guards, decorators, interceptors
├── appointment
├── auth
├── billing
├── doctor
├── notification   # email templates
└── patient
libs
└── common-utils   # shared helpers (logging, etc.)
```

## Author

**Andy Montalvo** — [Portfolio](https://andymontalvowd-portfolio.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/andy-montalvo-6a9a37148) · [GitHub](https://github.com/amontalvof)
