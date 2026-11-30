# Hotel Reservation Operations Analytics | SQL Project

## Project Overview
This project analyzes hotel reservation operations using MySQL. It focuses on booking demand, guest behaviour, stay performance, staff performance and room utilization.

## Tools Used
- MySQL
- MySQL Workbench
- SQL

## Database Overview
The project contains six relational tables:
- Guests
- Hotels
- Staff
- Rooms
- Bookings
- Stays

**Total Records:** 7,045

## Entity Relationship Diagram (ER Diagram)

The ER diagram represents the relationships between the six tables in the hotel reservation database.

```mermaid
erDiagram
    GUESTS ||--o{ BOOKINGS : makes
    HOTELS ||--o{ BOOKINGS : receives
    HOTELS ||--o{ ROOMS : contains
    BOOKINGS ||--o{ STAYS : includes
    ROOMS ||--o{ STAYS : assigned_to
    STAFF ||--o{ STAYS : handles
```

### Table Relationships
- One guest can make multiple bookings.
- One hotel can receive multiple bookings.
- One hotel can contain multiple rooms.
- One booking can have multiple stay records.
- One room can be associated with multiple stay records.
- One staff member can handle multiple stay records.

## Project Objectives
- Analyze booking demand across different channels.
- Identify guests with the highest number of bookings.
- Analyze stay statuses.
- Evaluate staff performance.
- Understand hotel reservation operations.

## SQL Concepts Used
- SELECT
- WHERE
- GROUP BY
- ORDER BY
- JOIN
- Aggregate Functions
- Subqueries

## Project Files
- SQL source code
- ER Diagram
- PDF report with SQL query outputs
- MySQL Workbench screenshots

## Key Findings
- Website is the leading booking channel.
- 2,117 stays are checked out.
- 1,022 stays are cancelled or no-show.

## Conclusion
This project demonstrates the use of SQL for relational database management, data analysis and generating business insights.
