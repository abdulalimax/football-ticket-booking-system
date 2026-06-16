# Football Ticket Booking System - Database Design and SQL Queries

This repository contains the complete database design, Entity-Relationship Diagram (ERD) specifications, and optimized SQL queries for a Football Ticket Booking System.

---

## Project Overview

The system is designed to manage a football ticket booking platform, handling core data entities including Users, Matches, and Bookings. It supports essential operations such as tracking user accounts, dynamic ticket pricing, match schedules, and real-time transaction statuses.

---

## Repository Structure

* QUERY.sql - Contains the full PostgreSQL database schema creation, sample data insertion, and the 7 required evaluation queries.
* README.md - Documentation of the project.

---

## Database Schema and Entities

The database model is structured around three core entities with relational integrity:

1. Users: Handles user authentication and profiling (user_id, name, email, phone, role).
2. Matches: Contains match details, stadium pricing, and availability (match_id, team_one, team_two, match_date, stadium_name, ticket_price, available_tickets).
3. Bookings: Tracks the transaction and booking information (booking_id, user_id, match_id, booking_date, number_of_tickets, total_amount, status).

---

## Getting Started

### Prerequisites
* PostgreSQL (Version 14 or higher recommended)

### Setup and Execution
1. Clone this repository to your local machine:
   git clone https://github.com/abdulalimax/football-ticket-booking-system.git

2. Open the QUERY.sql file in your preferred database management tool (e.g., pgAdmin, Beekeeper Studio).

3. Execute the script to create tables, populate sample data, and run the analytical queries.

---

## Evaluation Queries Covered

The QUERY.sql script addresses the following analytical and transactional requirements:

* Query 1: Fetch bookings filtered by specific patterns using text-matching operators.
* Query 2: Identify users with zero booking history using exclusive joins.
* Query 3: Calculate aggregate revenue analytics per match with fallback defaults for null values.
* Query 4: Filter match datasets based on relative pricing thresholds via subqueries.
* Query 5: Retrieve high-volume transaction records with correlated match metadata using internal joins.
* Query 6: Segment match demand profiles using relational conditional filtering.
* Query 7: Fetch paginated booking records optimized for user interface data loading.
