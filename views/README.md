# 👁️ Views - Database Views Practice

> Master database views and virtual tables with comprehensive SQL exercises.

## 📋 Overview

This exercise focuses on creating and using database views effectively. Learn to build reusable query components, optimize complex queries, and understand the power of virtual tables in SQL.

## 🗄️ Database Schema

The database contains various tables for view creation:

- **Users**: User account information
- **Orders**: Order and transaction data
- **Products**: Product catalog
- **Categories**: Product categorization
- **Reviews**: User reviews and ratings

## 🎯 Learning Objectives

- Create and manage database views
- Understand view benefits and limitations
- Practice complex query abstraction
- Learn view optimization techniques
- Master virtual table concepts

## 🚀 Getting Started

1. Open the database:
   ```bash
   sqlite3 views.db
   ```

2. Start with basic view creation:
   ```sql
   .read 1.sql
   ```

3. Progress through files 1.sql to 10.sql

## 📁 Files

- `1.sql` through `10.sql` - Progressive view exercises
- `views.db` - Sample database for view practice

## 💡 Key Concepts

### View Creation
Learn to create reusable query views:

```sql
-- Create a view for active users
CREATE VIEW "active_users" AS
SELECT "id", "username", "email", "created_at"
FROM "users"
WHERE "status" = 'active';
```

### Complex Views
Build sophisticated view hierarchies:

```sql
-- Create a view for order summaries
CREATE VIEW "order_summary" AS
SELECT 
    o."id" as "order_id",
    u."username",
    COUNT(oi."product_id") as "item_count",
    SUM(oi."price" * oi."quantity") as "total_amount"
FROM "orders" o
JOIN "users" u ON o."user_id" = u."id"
JOIN "order_items" oi ON o."id" = oi."order_id"
GROUP BY o."id", u."username";
```

### View Management
Practice view modification and optimization:

```sql
-- Update a view definition
DROP VIEW IF EXISTS "old_view";
CREATE VIEW "new_view" AS
SELECT * FROM "table" WHERE "condition" = 'updated';
```

## 🔧 View Best Practices

- Use descriptive view names
- Document view purposes
- Consider performance implications
- Keep views simple and focused
- Use views for data abstraction

## 🎓 Difficulty Level

**Intermediate to Advanced**

- View creation and management
- Complex query abstraction
- Performance optimization
- Database design patterns