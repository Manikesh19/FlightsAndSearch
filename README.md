# ✈️ BookMyAirline: Flight Booking Microservices

A flight search and booking backend built as **five independent Node.js microservices** behind an **API Gateway**. The services talk over REST, and RabbitMQ carries the asynchronous booking-to-notification flow.

**Stack:** Node.js · Express.js · MySQL · Sequelize ORM · RabbitMQ (amqplib) · JWT · bcrypt · Nodemailer · node-cron · http-proxy-middleware · express-rate-limit

---

## Architecture

```
                         ┌──────────────────────────┐
   Client ─────────────▶ │       API Gateway        │  rate limiting, request logging,
                         │      (Express, :3004)    │  auth check, reverse proxy
                         └──────┬─────────────┬─────┘
             isAuthenticated?   │             │  /bookingservice/*
                                ▼             ▼
                    ┌──────────────┐   ┌────────────────────┐   REST    ┌──────────────────────┐
                    │ Auth Service │   │  Booking Service   │ ────────▶ │ Flights & Search     │
                    │ JWT + RBAC   │   │  create booking,   │ ◀──────── │ cities, airports,    │
                    │ MySQL        │   │  seat check, cost  │           │ airplanes, flights   │
                    └──────────────┘   └─────────┬──────────┘           └──────────────────────┘
                                                 │ publish (RabbitMQ, direct exchange)
                                                 ▼
                                       ┌──────────────────────┐
                                       │  Reminder Service    │  stores notification tickets,
                                       │  cron + Nodemailer   │  sends pending emails every 2 min
                                       └──────────────────────┘
```

| Service | Repository | Responsibility |
|---|---|---|
| **Flights & Search** | this repo | CRUD for cities, airports, airplanes and flights; flight search filtered by route and price range |
| **Auth Service** | [Auth_service](https://github.com/Manikesh19/Auth_service) | Sign-up and sign-in with bcrypt-hashed passwords, JWT issue and verify, role-based access (`/isAdmin`) |
| **Booking Service** | [AirTicketBookingService](https://github.com/Manikesh19/AirTicketBookingService) | Creates bookings: checks seat availability with the Flights service, computes total cost, updates the seat count; publishes booking events to a RabbitMQ direct exchange |
| **Reminder Service** | [ReminderService](https://github.com/Manikesh19/ReminderService) | Ticket API for booking notifications, RabbitMQ subscriber utility, and a node-cron job that emails pending tickets with Nodemailer |
| **API Gateway** | [API_Gateway](https://github.com/Manikesh19/API_Gateway) | Single entry point: rate limiting, morgan logging, token check against the Auth service, proxying to the Booking service |

## Booking flow

1. The client calls `POST /bookingservice/api/v1/bookings` on the **API Gateway** with an `x-access-token` header.
2. The gateway validates the token against **Auth Service** `GET /api/v1/isAuthenticated`. Requests without a valid token are rejected with `401`. The gateway also rate-limits clients (5 requests per 2-minute window).
3. The **Booking Service** fetches the flight from **Flights & Search**, rejects the booking if there aren't enough seats, computes `totalCost = noOfSeats × price`, and saves the booking.
4. It then decrements `totalSeats` on the flight (`PATCH /api/v1/flights/:id`) and marks the booking **Booked**.
5. Booking events are published to a RabbitMQ direct exchange (`POST /api/v1/publish`). The **Reminder Service** stores notification tickets (`POST /api/v1/tickets`), and a node-cron job emails pending tickets every 2 minutes and marks them `SUCCESS`.

## Design notes

- **Layered architecture** in every service: routes → controllers → services → repositories → Sequelize models, with a shared generic `CrudRepository` / `CrudService`.
- **Custom error classes** (`AppError`, `ValidationError`, `ServiceError`) mapped to HTTP status codes.
- **Schema migrations and seeders** with sequelize-cli. Seeders load airports and airplanes.
- **Request validation middleware** for flight creation and auth requests.

## Flights & Search: data model

- **City** has many **Airports**. An **Airport** belongs to one City.
- An **Airplane** can operate many **Flights**. A **Flight** belongs to one Airplane.
- A **Flight** links a departure and an arrival Airport and stores times, price and `totalSeats`.

### API (v1)

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/city` · `/api/v1/cities` | Create one or many cities |
| GET | `/api/v1/city` · `/api/v1/city/:id` | List or fetch cities |
| PATCH / DELETE | `/api/v1/city/:id` | Update or delete a city |
| POST | `/api/v1/airports` | Create an airport |
| POST | `/api/v1/flights` | Create a flight (validated) |
| GET | `/api/v1/flights` | Search flights by departure/arrival airport and min/max price |
| GET / PATCH | `/api/v1/flights/:id` | Fetch a flight / update seats |

## Running locally

```bash
git clone https://github.com/Manikesh19/FlightsAndSearch.git
cd FlightsAndSearch && npm install
```

1. Create a `.env` file in the root with `PORT=3000`.
2. Create `src/config/config.json`:

```json
{
  "development": {
    "username": "<YOUR DB LOGIN>",
    "password": "<YOUR DB PASSWORD>",
    "database": "Flights_Search_DB_DEV",
    "host": "127.0.0.1",
    "dialect": "mysql"
  }
}
```

3. From `src/`, run `npx sequelize db:create` and then `npx sequelize db:migrate` (optionally `npx sequelize db:seed:all`).
4. `npm start`

Run the other services the same way, each with its own `.env` and database, plus a local RabbitMQ (`MESSAGE_BROKER_URL`) for the booking-to-reminder flow.
