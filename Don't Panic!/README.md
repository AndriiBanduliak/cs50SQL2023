# 🔐 Don't Panic! - Security & Password Management

> Learn about database security, password management, and logging systems through hands-on exercises.

## 📋 Overview

This exercise demonstrates real-world security scenarios including password updates, user logging, and data manipulation. Available in multiple programming languages (SQL, Java, Python) to show different approaches to database security.

## 🗄️ Database Schema

The database contains:

- **Users**: User accounts with usernames and passwords
- **User_logs**: Audit trail for user account changes

## 🎯 Learning Objectives

- Understand database security principles
- Learn about audit logging and data tracking
- Practice secure password management
- Master data manipulation operations
- Compare SQL, Java, and Python database approaches

## 🚀 Getting Started

### SQL Version
```bash
sqlite3 dont-panic.db
.read hack.sql
```

### Java Version
```bash
javac Hack.java
java Hack
```

### Python Version
```bash
python hack.py
```

## 📁 Files

- `hack.sql` - SQL implementation
- `reset.sql` - Database reset script
- `Hack.java` - Java implementation
- `hack.py` - Python implementation
- `sqlite-jdbc-3.43.0.0.jar` - Java SQLite driver
- `dont-panic.db` - Sample database

## 💡 Security Concepts

### Audit Logging
Learn to track changes in sensitive data:

```sql
INSERT INTO "user_logs" ("type", "old_username", "new_username", 
                        "old_password", "new_password")
SELECT 'update', 'admin', 'admin', 
       (SELECT "password" FROM "users" WHERE "username" = 'admin'),
       (SELECT "password" FROM "users" WHERE "username" = 'emily33');
```

### Secure Updates
Practice safe password update procedures:

```sql
UPDATE "users"
SET "password" = 'new_secure_hash'
WHERE "username" = 'admin';
```

## 🔒 Security Best Practices

- Always log sensitive operations
- Use parameterized queries to prevent SQL injection
- Implement proper access controls
- Regular security audits

## 🎓 Difficulty Level

**Intermediate to Advanced**

- Security concepts
- Multi-language implementation
- Audit logging
- Data manipulation
- SQL injection prevention