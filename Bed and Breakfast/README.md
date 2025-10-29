# 🏨 Bed and Breakfast Management

> Master SQL views and complex filtering with a hotel booking system database.

## 📋 Overview

This exercise focuses on a bed and breakfast property management system. Learn to create views, filter availability data, and analyze property performance using realistic hospitality industry data.

## 🗄️ Database Schema

The database contains tables for:

- **Listings**: Property information and details
- **Availabilities**: Booking availability calendar
- **Reviews**: Guest feedback and ratings

## 🎯 Learning Objectives

- Create and use database views effectively
- Master complex WHERE clauses and filtering
- Practice date-based queries for availability
- Learn hospitality industry data patterns

## 🚀 Getting Started

1. Open the database:
   ```bash
   sqlite3 bnb.db
   ```

2. Explore the available views:
   ```sql
   .tables
   ```

3. Run the provided SQL files in order

## 📁 Files

- `available.sql` - View for available properties
- `frequently_reviewed.sql` - Properties with many reviews
- `june_vacancies.sql` - June availability analysis
- `no_descriptions.sql` - Properties missing descriptions
- `one_bedrooms.sql` - One-bedroom property queries
- `bnb.db` - Sample database

## 💡 Key Concepts

### Views
Learn to create reusable query views that simplify complex operations:

```sql
CREATE VIEW "available" AS
    SELECT "listings"."id", "property_type", "host_name", "date"
    FROM "listings"
    JOIN "availabilities" ON
        "availabilities"."listing_id" = "listings"."id"
    WHERE "available" = 'TRUE';
```

### Date Filtering
Practice filtering by specific months and date ranges:

```sql
-- Find June vacancies
SELECT * FROM "available" 
WHERE "date" LIKE '%-06-%';
```

## 🎓 Difficulty Level

**Intermediate**

- View creation and management
- Complex JOIN operations
- Date-based filtering
- Business logic queries