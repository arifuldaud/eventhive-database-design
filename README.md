# EventHive – Event Booking System

## Project Overview

EventHive is a simple event booking system built with PostgreSQL.

It helps users find events and book tickets. There are two types of users: attendees and organizers.

Organizers can create events, and attendees can book tickets for those events.

This project has three tables: `users`, `events`, and `bookings`.

It also includes four SQL queries to show booking history, events without bookings, available tech events, and event revenue.

---

## Design Considerations

- The database has three tables: users, events, and bookings.
- A user can be an attendee or an organizer.
- An organizer can create many events.
- An attendee can book tickets for many events.
- One event can have bookings from many attendees.
- The bookings table connects users and events.
- A user can book the same event more than once.
- A new event starts with all its seats available.
- An organizer cannot book their own event.
- A confirmed booking reduces the available seats.
- If there are not enough seats, the booking is not allowed.
- When a booking is cancelled, the seats are added back.
- Cancelled bookings stay in the database but are not counted in sales or revenue.
- The booking price stays the same even if the event price changes later.
- Available seats cannot be less than zero or greater than total seats.
- Event prices and booking prices cannot be negative.
- Passwords are saved as hashed values, not plain text.
- Every table has `created_at` and `updated_at` fields.

---

## Database Tables

### 1. Users Table

This table stores all users of the system.

**Fields:**

- `id` – Primary Key
- `name` – User's name
- `email` – Unique email address
- `password` – Hashed password
- `role` – attendee or organizer
- `created_at` – Account creation time
- `updated_at` – Last update time

### 2. Events Table

This table stores all events created by organizers.

**Fields:**

- `id` – Primary Key
- `title` – Event name
- `description` – Event details
- `category` – Event category
- `date` – Event date and time
- `location` – Event location
- `total_seats` – Total number of seats
- `available_seats` – Number of free seats
- `price` – Ticket price
- `organizer_id` – Foreign Key referencing users
- `created_at` – Event creation time
- `updated_at` – Last update time

### 3. Bookings Table

This table stores all ticket bookings made by attendees.

**Fields:**

- `id` – Primary Key
- `event_id` – Foreign Key referencing events
- `attendee_id` – Foreign Key referencing users
- `tickets_booked` – Number of tickets booked
- `total_price` – Total booking price
- `status` – confirmed or cancelled
- `created_at` – Booking creation time
- `updated_at` – Last update time

---

## Table Relationships

| Relationship | Type | Meaning |
|---|---|---|
| Users → Events | 1:N | One organizer can create many events. |
| Users → Bookings | 1:N | One attendee can make many bookings. |
| Events → Bookings | 1:N | One event can have many bookings. |
| Users ↔ Events | M:N | Attendees can book many events, and one event can have many attendees. |

The `bookings` table connects users and events.

---

## ERD

[EventHive ERD](https://drawsql.app/teams/arifuldaud/diagrams/eventhive-erd-design-2)

The ERD shows all three tables, their fields, primary keys, foreign keys, and relationships.

---

## queries.sql Explanation

All four SQL queries are saved in the `queries.sql` file.

### Query 1: INNER JOIN

**Requirement:**

Show all bookings with the attendee's name and event title.

**Explanation:**

This query joins the `bookings`, `users`, and `events` tables.

It shows the booking ID, attendee name, event ID, event title, tickets booked, total price, and status.

Both confirmed and cancelled bookings are included.

The results are sorted by booking ID from smallest to largest.

### Query 2: NOT EXISTS

**Requirement:**

Find events that have never received any booking.

**Explanation:**

This query checks whether an event has any booking.

`NOT EXISTS` finds events that have no booking records.

An event with only cancelled bookings is not included because it still has booking history.

I used `SELECT 1` because I only need to check whether a booking exists.

### Query 3: WHERE

**Requirement:**

Find tech events that have at least one available seat and start on or after February 1, 2027, at 9:00 AM Dhaka time.

**Explanation:**

This query uses three conditions:

- The event category must be `tech`.
- At least one seat must be available.
- The event must start at or after the given date and time.

The exact cutoff time is also included.

The results are sorted by event date first and event ID second.

### Query 4: GROUP BY and HAVING

**Requirement:**

Find events with more than two confirmed bookings.

Show the event ID, title, number of confirmed bookings, total tickets sold, and total revenue.

**Explanation:**

First, `WHERE` selects only confirmed bookings.

Then, `GROUP BY` puts bookings of the same event together.

`COUNT()` counts the confirmed bookings.

`SUM()` adds the tickets and total prices.

`HAVING` keeps only events with more than two confirmed bookings.

Events with the same title stay separate because they have different event IDs.

Finally, `ORDER BY` shows the highest revenue first. If two events have the same revenue, the smaller event ID comes first.

---

## Key Features

- Three PostgreSQL tables.
- Primary keys and foreign keys.
- User roles: attendee and organizer.
- Event creation and ticket booking.
- Seat availability management.
- Booking cancellation.
- Booking price saved at booking time.
- Four SQL queries.
- INNER JOIN and NOT EXISTS.
- WHERE, GROUP BY, HAVING, COUNT, and SUM.

---

## Viva Video

I recorded four separate videos to explain the database topics. In each video, I explain the topic in simple words with examples from my EventHive project.

### Video Links

1. **Question 1 – Primary Key**  
   [Watch Video](https://youtu.be/51psL3uj0Uk)

2. **Question 2 – Foreign Key**  
   [Watch Video](https://youtu.be/ujlYCqtzIys)

3. **Question 3 – WHERE vs HAVING**  
   [Watch Video](https://youtu.be/8t2kM2JT_BY)

4. **Question 4 – INNER JOIN vs LEFT JOIN**  
   [Watch Video](https://youtu.be/1I0n47Yrzyc)

All four videos are uploaded separately for easy viewing.

---

## Conclusion

EventHive is a simple event booking database project built with PostgreSQL.

I created three tables to manage users, events, and bookings. I also wrote four SQL queries to get useful information from the database.

Through this project, I learned how to create table relationships and use different SQL queries to find and manage data.