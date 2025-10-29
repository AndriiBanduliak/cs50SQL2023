# 🎓 Cyberchase - Educational Content Management

> Learn basic SQL concepts through educational content management exercises.

## 📋 Overview

This exercise introduces fundamental SQL concepts using an educational content management system. Perfect for beginners who want to learn SQL basics through practical, real-world scenarios.

## 🗄️ Database Schema

The database contains educational content data:

- **Episodes**: Educational video episodes
- **Seasons**: Content organization by seasons
- **Categories**: Content categorization
- **Viewers**: Audience engagement data

## 🎯 Learning Objectives

- Master basic SELECT statements
- Learn WHERE clause filtering
- Practice ORDER BY sorting
- Understand data types and constraints
- Build confidence with simple queries

## 🚀 Getting Started

1. Open the database:
   ```bash
   sqlite3 [database-file]
   ```

2. Start with the first exercise:
   ```sql
   .read 1.sql
   ```

3. Progress through files 1.sql to 13.sql

## 📁 Files

- `1.sql` through `13.sql` - Progressive difficulty exercises
- Database files vary by implementation

## 💡 Key Concepts

### Basic Queries
Learn fundamental SQL operations:

```sql
-- Simple SELECT
SELECT "title" FROM "episodes" WHERE "season" = 1;

-- Sorting results
SELECT "title", "duration" 
FROM "episodes" 
ORDER BY "duration" DESC;
```

### Filtering Data
Practice data filtering techniques:

```sql
-- Filter by multiple conditions
SELECT * FROM "episodes" 
WHERE "season" = 2 AND "duration" > 30;
```

## 🎓 Difficulty Level

**Beginner**

- Basic SELECT queries
- Simple WHERE clauses
- ORDER BY sorting
- Data type understanding