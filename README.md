# EventHive — Database Design & SQL Queries

**Batch 8 · Assignment 3 (B8A3) · PostgreSQL**

## Project Overview

EventHive is a relational database design for managing users, events, and ticket bookings. The project focuses on database relationships, data integrity, seat availability, booking history, and ticket sales and revenue reporting.

## Entity Relationship Diagram (ERD)

[View the EventHive ERD on DrawSQL](https://drawsql.app/teams/umayer10/diagrams/a3)

### Database Structure

The database contains three main tables:

| Table | Purpose | Primary Key | Foreign Keys |
| --- | --- | --- | --- |
| `users` | Stores attendee and organizer accounts | `id` | — |
| `events` | Stores event details, capacity, and pricing | `id` | `organizer_id` → `users.id` |
| `bookings` | Stores ticket reservations and booking history | `id` | `event_id` → `events.id`, `attendee_id` → `users.id` |

### Relationships

- **Users → Events (1:N):** One organizer may organize zero or more events. Each event belongs to one organizer.
- **Users → Bookings (1:N):** One user may make zero or more bookings. Each booking belongs to one user.
- **Events → Bookings (1:N):** One event may receive zero or more bookings. Each booking is associated with one event.
- **Users ↔ Events (M:N):** Attendance is represented through the bookings table.

### Required Fields

| Table | Fields |
| --- | --- |
| `users` | `id`, `name`, `email`, `password` (hashed), `role`, `created_at`, `updated_at` |
| `events` | `id`, `title`, `description`, `category`, `date`, `location`, `total_seats`, `available_seats`, `price`, `organizer_id`, `created_at`, `updated_at` |
| `bookings` | `id`, `event_id`, `attendee_id`, `tickets_booked`, `total_price`, `status`, `created_at`, `updated_at` |

## Database Rules

- All listed fields are required, and each table has a unique primary key named `id`.
- User emails must be unique. Passwords must be stored as hashes.
- User roles are either `attendee` (default) or `organizer`.
- Both roles can make bookings, but organizers cannot book their own events.
- Each event must have a positive capacity, and its available seats must remain between zero and its total capacity.
- Events start with all seats available.
- Ticket prices cannot be negative. Monetary values are stored to two decimal places using an appropriate `NUMERIC` type.
- Every booking reserves at least one ticket, and users may book the same event multiple times.
- Bookings start with `confirmed` status and may change to `cancelled`.
- Confirmed bookings reduce seat availability. Bookings must be rejected when there are insufficient seats.
- Cancellations restore the reserved seats while retaining the original booking record.
- Booking totals are calculated using the ticket price at the time of booking and are not changed when event prices change.
- All tables have automatically populated `created_at` and `updated_at` timestamps. The latter is refreshed whenever a row changes.

These are the required business rules; dynamic rules such as seat updates and timestamp refreshes require additional database logic beyond report queries.

## SQL Queries

The SQL reports are provided in `queries.sql` (the submitted SQL file should use this name).

| Query | Description | SQL Concepts |
| --- | --- | --- |
| 1 | Booking history, including cancelled bookings | `INNER JOIN`, `ORDER BY` |
| 2 | Events that have never received a booking | `NOT EXISTS` |
| 3 | Available tech events starting on or after the fixed cutoff | `WHERE`, `AND`, `ORDER BY` |
| 4 | Confirmed ticket sales and revenue for popular events | `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, `SUM` |

### Query 1 — Booking History

Returns all bookings, including cancelled bookings, ordered by booking ID in ascending order.

**Output columns:** `booking_id`, `attendee_name`, `event_id`, `event_title`, `tickets_booked`, `total_price`, `status`.

### Query 2 — Events with No Booking History

Finds events that have never had a booking. Events with only cancelled bookings are excluded because they still have booking history. Results are ordered by event ID.

**Output columns:** `event_id`, `title`, `category`.

### Query 3 — Available Tech Events

Finds tech events with at least one available seat starting on or after **1 February 2027, 09:00 (Dhaka time, UTC+06:00)**. Results are ordered by event start time, then event ID.

**Output columns:** `event_id`, `title`, `available_seats`, `price`.

The required fixed cutoff condition is:

```sql
AND date >= TIMESTAMPTZ '2027-02-01 09:00:00+06'
```

### Query 4 — Ticket Sales and Revenue

Reports events with more than two confirmed bookings. It counts confirmed bookings, sums ticket quantities and booking totals, and excludes cancelled bookings. Events with the same title remain separate. Results are sorted by revenue descending, then event ID ascending.

**Output columns:** `event_id`, `title`, `confirmed_bookings`, `tickets_sold`, `revenue`.

## How to Run

1. Create a fresh PostgreSQL database named `eventhive`.
2. Create the three tables according to the ERD and implement the required constraints and business rules.
3. Insert the assignment sample data.
4. Open `queries.sql` in pgAdmin or run it using the PostgreSQL command-line client:

   ```bash
   psql -d eventhive -f queries.sql
   ```

5. Compare each result with the assignment's expected output, checking column names, values, and row order.

No backend or deployment is required.

## Viva Topics

1. Primary keys and their properties
2. Foreign keys and referential integrity
3. Differences between `WHERE` and `HAVING`
4. Differences between `INNER JOIN` and `LEFT JOIN`

## Assignment Evaluation

| Section | Weight | Marks |
| --- | ---: | ---: |
| ERD Design | 40% | 24 |
| SQL Queries | 30% | 18 |
| Viva Video | 30% | 18 |
| **Total** | **100%** | **60** |
