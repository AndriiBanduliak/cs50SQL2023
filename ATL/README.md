# 🛫 ATL - Airline Management System

> Practice SQL queries with a realistic airline management database featuring flights, passengers, and check-ins.

## 📋 Overview

This exercise simulates an airline management system with flights, passengers, airlines, and check-in processes. Perfect for learning about relational database design and complex queries involving multiple tables.

## 🗄️ Database Schema

The database contains four main tables:

- **Airlines**: Airline companies with concourse information
- **Flights**: Flight details including routes and schedules  
- **Passengers**: Customer information
- **CheckIns**: Check-in records linking passengers to flights

## 🎯 Learning Objectives

- Master JOIN operations across multiple tables
- Practice date/time functions and filtering
- Learn about foreign key relationships
- Understand airline business logic queries

## 🚀 Getting Started

1. Open the database:
   ```bash
   sqlite3 atl.db
   ```

2. View the schema:
   ```sql
   .schema
   ```

3. Start with basic queries and progress to more complex ones

## 📁 Files

- `schema.sql` - Database schema definition
- `atl.db` - Sample database with realistic data

## 💡 Sample Queries

```sql
-- Find all flights from a specific airport
SELECT * FROM "Flights" WHERE "from" = 'ATL';

-- Get passenger check-in information
SELECT p."first_name", p."last_name", f."from", f."to"
FROM "Passengers" p
JOIN "CheckIns" c ON p."id" = c."passenger_id"
JOIN "Flights" f ON c."flight_id" = f."id";
```

## 🎓 Difficulty Level

**Beginner to Intermediate**

- Basic SELECT queries
- JOIN operations
- Date/time filtering
- Aggregation functions