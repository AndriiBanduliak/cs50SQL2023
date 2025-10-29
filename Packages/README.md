# 📦 Packages - Delivery & Logistics System

> Master logistics and delivery tracking queries with a comprehensive package management system.

## 📋 Overview

This exercise simulates a package delivery and logistics system, teaching you to track packages, analyze delivery patterns, and solve real-world logistics problems using SQL.

## 🗄️ Database Schema

The database contains delivery system data:

- **Packages**: Package information and tracking
- **Deliveries**: Delivery attempts and outcomes
- **Addresses**: Delivery locations and types
- **Drivers**: Delivery personnel information
- **Routes**: Delivery route optimization data

## 🎯 Learning Objectives

- Master complex tracking queries
- Learn logistics optimization techniques
- Practice address and location analysis
- Understand delivery performance metrics
- Apply business intelligence to logistics

## 🚀 Getting Started

1. Open the database:
   ```bash
   sqlite3 packages.db
   ```

2. View the delivery log:
   ```sql
   .read log.sql
   ```

3. Check the answers:
   ```bash
   cat answers.txt
   ```

## 📁 Files

- `log.sql` - Delivery tracking queries
- `answers.txt` - Exercise solutions
- `packages.db` - Sample delivery database

## 💡 Key Concepts

### Package Tracking
Learn to track packages through the delivery system:

```sql
-- Find lost packages
SELECT "package_id", "current_status", "last_location"
FROM "packages"
WHERE "current_status" = 'lost';
```

### Delivery Analysis
Analyze delivery performance and patterns:

```sql
-- Calculate delivery success rate by driver
SELECT "driver_id",
       COUNT(*) as "total_deliveries",
       SUM(CASE WHEN "status" = 'delivered' THEN 1 ELSE 0 END) as "successful_deliveries",
       ROUND(CAST(SUM(CASE WHEN "status" = 'delivered' THEN 1 ELSE 0 END) AS FLOAT) / COUNT(*) * 100, 2) as "success_rate"
FROM "deliveries"
GROUP BY "driver_id";
```

## 🚚 Sample Queries

- Lost package identification
- Delivery route optimization
- Driver performance analysis
- Address type classification
- Delivery time analysis

## 🎓 Difficulty Level

**Intermediate to Advanced**

- Complex tracking queries
- Logistics optimization
- Performance analytics
- Business intelligence