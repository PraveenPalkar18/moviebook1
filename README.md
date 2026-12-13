# MovieBook

A beginner-friendly movie ticket booking MVP with a React/Vite frontend, Express REST API, and SQLite database. Reservations do not require payment.

## Requirements

- Node.js 20.19+ or 22.12+
- npm

## Run locally

Open two terminals from the project root.

### Backend

```powershell
cd backend
npm install
$env:ADMIN_USERNAME = "admin"
$env:ADMIN_PASSWORD = "choose-a-strong-password"
$env:ADMIN_TOKEN_SECRET = "use-a-long-random-secret"
npm run dev
```

The API starts at `http://localhost:3001`. On its first start, it creates `backend/data/moviebook.sqlite` and seeds five movies with three shows each.

### Frontend

```powershell
cd frontend
npm install
npm run dev
```

Open the Vite URL shown in the terminal (normally `http://localhost:5173`). The frontend uses `http://localhost:3001/api` by default. To use a different backend URL, define `VITE_API_URL` in a `frontend/.env` file.

## Admin access

Set the environment variables in the backend terminal before starting the server. `ADMIN_USERNAME` defaults to `admin`; `ADMIN_PASSWORD` is required to enable login, and there is no default password. If `ADMIN_TOKEN_SECRET` is omitted, the server generates a temporary signing secret on startup, so admin sessions end when the server restarts. Sign in at `/admin`. The API issues an expiring bearer token and protects all admin dashboard and management endpoints. Use HTTPS if exposing the app outside a trusted local network.

## Booking flow

1. Choose a movie and show.
2. Select one or more available seats and enter a name and email.
3. Confirm the reservation. The backend calculates the total and saves the booking in a SQLite transaction.
4. Visit **My bookings** and search with the same email address. Confirmed upcoming bookings can be cancelled there after confirming with the same email address; cancelled bookings remain in the history with their original seats and cancellation time. The MVP has no customer accounts, so the booking email is used to verify cancellation ownership.

Seat numbers 1-40 are unique per show. Concurrent attempts to reserve the same seat are protected by a SQLite unique constraint; the losing request receives an HTTP 409 response. Cancelling a booking transactionally releases its seats; bookings cannot be cancelled more than once or after their show starts.

## REST endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/movies` | List movies |
| GET | `/api/movies/:id` | Get a movie |
| GET | `/api/movies/:id/shows` | List its shows |
| GET | `/api/shows/:id/seats` | Get show details and booked seats |
| POST | `/api/bookings` | Create a booking |
| GET | `/api/bookings?email=...` | Search bookings by customer email |
| POST | `/api/bookings/:id/cancel` | Cancel a confirmed booking (JSON body: `{"email":"alex@example.com"}`) |

### Admin endpoints

Except for `POST /api/admin/login`, admin endpoints require the bearer token returned by login.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/admin/login` | Sign in with the configured admin credentials |
| GET | `/api/admin/dashboard` | Read totals, confirmed/cancelled bookings, confirmed revenue and per-show seat availability |
| GET, POST | `/api/admin/movies` | List or add movies |
| PUT, DELETE | `/api/admin/movies/:id` | Update or delete a movie |
| GET, POST | `/api/admin/shows` | List or add show timings |
| PUT, DELETE | `/api/admin/shows/:id` | Update or delete a show |
| GET | `/api/admin/bookings` | View customer bookings and seats |

Movies and shows with existing bookings cannot be deleted, and booked shows cannot be edited. These safeguards preserve customer booking history.

The database automatically adds booking status, original seat-number history and cancellation timestamp columns to existing SQLite databases. Cancelled bookings remain visible to the customer and admin; revenue statistics count confirmed bookings only.

Booking request example:

```json
{
  "showId": 1,
  "customerName": "Alex Taylor",
  "customerEmail": "alex@example.com",
  "seats": [3, 4]
}
```
