# EventHub

A backend API for a simplified event ticketing platform built with Django and Django REST Framework.

## How to Run

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd Python-EventHub
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Apply database migrations**
   ```bash
   python manage.py migrate
   ```

4. **Start the development server**
   ```bash
   python manage.py runserver
   ```

The API is available at `http://127.0.0.1:8000/api/`.

## Endpoints

### Events (`/api/events/`)

| Method | URL | Description |
|--------|-----|-------------|
| GET | `/api/events/` | List all events |
| GET | `/api/events/?status=upcoming` | Filter events by status |
| GET | `/api/events/?venue=Convention` | Filter events by venue (case-insensitive partial match) |
| POST | `/api/events/` | Create a new event |
| GET | `/api/events/{id}/` | Retrieve a single event |
| PUT/PATCH | `/api/events/{id}/` | Update an event |
| DELETE | `/api/events/{id}/` | Delete an event |

**Create event example:**
```json
{
  "title": "PyCon India 2025",
  "venue": "NIMHANS Convention Centre, Bangalore",
  "date": "2025-09-20",
  "total_seats": 500,
  "available_seats": 500,
  "status": "upcoming"
}
```

### Reservations (`/api/reservations/`)

| Method | URL | Description |
|--------|-----|-------------|
| GET | `/api/reservations/` | List all reservations |
| GET | `/api/reservations/?event_id=1` | Filter reservations by event |
| POST | `/api/reservations/` | Create a reservation (deducts seats from event) |
| GET | `/api/reservations/{id}/` | Retrieve a single reservation |
| PUT/PATCH | `/api/reservations/{id}/` | Update a reservation |
| DELETE | `/api/reservations/{id}/` | Delete a reservation |
| POST | `/api/reservations/{id}/cancel/` | Cancel a reservation (restores seats to event) |

**Create reservation example:**
```json
{
  "event": 1,
  "attendee_name": "Priya Sharma",
  "attendee_email": "priya@example.com",
  "seats_reserved": 2
}
```

## Design Decision

**Seat deduction and reservation creation are handled together in `ReservationSerializer.create()`.**

When a reservation is created, the serializer deducts `seats_reserved` from the event's `available_seats` and saves the event before creating the reservation record. This keeps both writes in one place and ensures the seat count is always updated alongside the reservation.

Validation runs before `create()`, so overbooking is rejected with a 400 response when `seats_reserved` exceeds `available_seats`. In a production system with high concurrency, you would wrap this in `transaction.atomic()` and use database-level locking (e.g. `select_for_update()`) to prevent race conditions when two users book the last seat simultaneously.

## Project Structure

```
eventhub/
├── manage.py
├── eventhub/
│   ├── settings.py
│   └── urls.py
├── events/
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   ├── urls.py
│   ├── middleware.py
│   └── migrations/
├── db.sqlite3
└── requirements.txt
```

## Middleware

`RequestLoggingMiddleware` logs every request to the terminal with the HTTP method, path, status code, and duration.
