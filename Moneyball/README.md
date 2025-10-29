# ⚾ Moneyball - Sports Analytics

> Dive into sports statistics and analytics using SQL queries inspired by the famous Moneyball approach.

## 📋 Overview

This exercise explores baseball statistics and analytics, teaching you to extract meaningful insights from sports data. Perfect for learning about statistical analysis, aggregations, and data-driven decision making.

## 🗄️ Database Schema

The database contains comprehensive baseball statistics including:

- **Teams**: Team information and performance data
- **Players**: Player statistics and career metrics
- **Games**: Game results and outcomes
- **Batting**: Detailed batting statistics
- **Pitching**: Pitching performance data

## 🎯 Learning Objectives

- Master complex statistical aggregations
- Learn sports analytics methodologies
- Practice advanced GROUP BY and HAVING clauses
- Understand performance metrics and KPIs
- Apply data science concepts to real-world data

## 🚀 Getting Started

1. Open the database:
   ```bash
   sqlite3 moneyball.db
   ```

2. Explore the data structure:
   ```sql
   .tables
   .schema
   ```

3. Run the exercise files in numerical order

## 📁 Files

- `1.sql` through `12.sql` - Progressive difficulty exercises
- `moneyball.db` - Comprehensive baseball statistics database

## 💡 Key Analytics Concepts

### Performance Metrics
Learn to calculate key baseball statistics:

```sql
-- Calculate batting average
SELECT "player_id", 
       ROUND(CAST(SUM("hits") AS FLOAT) / SUM("at_bats"), 3) AS "batting_average"
FROM "batting"
GROUP BY "player_id"
HAVING SUM("at_bats") > 100;
```

### Team Analysis
Analyze team performance over time:

```sql
-- Find teams with best win percentage
SELECT "team", 
       ROUND(CAST(SUM("wins") AS FLOAT) / COUNT(*), 3) AS "win_percentage"
FROM "teams"
GROUP BY "team"
ORDER BY "win_percentage" DESC;
```

## 📊 Sample Analytics

- Player performance trends
- Team comparison metrics
- Season-long statistics
- Position-specific analysis
- Advanced sabermetrics

## 🎓 Difficulty Level

**Intermediate to Advanced**

- Complex statistical queries
- Advanced aggregations
- Sports analytics concepts
- Data science applications