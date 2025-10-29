# 🗄️ SQL Practice Collection

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![SQL](https://img.shields.io/badge/SQL-SQLite-blue.svg)](https://www.sqlite.org/)
[![Database](https://img.shields.io/badge/Database-Practice-green.svg)](https://github.com)

> A comprehensive collection of SQL practice exercises and real-world database scenarios covering various domains and complexity levels.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Exercises](#exercises)
- [Technologies Used](#technologies-used)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

This repository contains a curated collection of SQL exercises designed to help developers practice and improve their database querying skills. Each exercise focuses on different real-world scenarios, from airline management systems to census data analysis.

## ✨ Features

- **Diverse Scenarios**: 15+ different database domains
- **Progressive Difficulty**: From basic queries to complex analytical tasks
- **Real-world Data**: Practical examples using realistic datasets
- **Multiple Languages**: SQL, Java, and Python implementations
- **Well-documented**: Clear schemas and problem descriptions
- **Ready-to-run**: Complete database files and setup scripts
- **Professional Structure**: GitHub-ready with proper documentation
- **Issue Templates**: Streamlined bug reporting and feature requests
- **CI/CD Pipeline**: Automated SQL linting and validation
- **Comprehensive Guides**: Contributing guidelines and project structure

## 📁 Project Structure

```
├── 📄 README.md                    # Main project documentation
├── 📄 LICENSE                      # MIT License
├── 📄 CONTRIBUTING.md              # Contribution guidelines
├── 📄 PROJECT_STRUCTURE.md         # Detailed structure overview
├── 📄 .gitignore                   # Git ignore rules
├── 🛫 ATL/                         # Airline management system
├── 🏨 Bed and Breakfast/           # Hotel booking system
├── 📊 Census Taker/               # Population data analysis
├── 🎓 Cyberchase/                 # Educational content management
├── 🏫 DESE/                       # Educational data analysis
├── 🔐 Don't Panic!/               # Security and password management
├── 🐍 dont-panic-python/          # Python implementation
├── 🌐 Happy to Connect/           # Social networking platform
├── ☄️ Meteorite Cleaning/         # Scientific data processing
├── ⚾ Moneyball/                  # Sports analytics
├── 📈 Normals/                    # Statistical analysis
├── 📦 Packages/                   # Package delivery system
├── 🎮 Players/                    # Gaming platform
├── 🔍 The Private Eye/            # Investigation database
├── 🍩 Union Square Donuts/        # Business management
├── 👁️ views/                      # Database views practice
├── 🎓 your.harvard/               # Academic data analysis
└── 📁 .github/                    # GitHub configuration
    ├── 📁 ISSUE_TEMPLATE/         # Issue templates
    └── 📁 workflows/              # GitHub Actions
```

## 🚀 Getting Started

### Prerequisites

- SQLite 3.x
- Java 8+ (for Java exercises)
- Python 3.x (for Python exercises)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/sql-practice-collection.git
cd sql-practice-collection
```

2. Navigate to any exercise directory:
```bash
cd "Bed and Breakfast"
```

3. Open the database file:
```bash
sqlite3 bnb.db
```

4. Run the SQL queries:
```sql
.read available.sql
```

## 📚 Exercises

### 🛫 ATL - Airline Management
- **Focus**: Flight scheduling, passenger management, check-ins
- **Skills**: JOINs, aggregations, date/time functions
- **Files**: `schema.sql`, `atl.db`

### 🏨 Bed and Breakfast
- **Focus**: Property listings, availability management
- **Skills**: Views, complex WHERE clauses, data filtering
- **Files**: `available.sql`, `frequently_reviewed.sql`, `june_vacancies.sql`

### 📊 Census Taker
- **Focus**: Population data analysis, demographic insights
- **Skills**: Statistical functions, GROUP BY, HAVING
- **Files**: `by_district.sql`, `most_populated.sql`, `rural.sql`

### 🎓 Cyberchase
- **Focus**: Educational content management
- **Skills**: Basic SELECT queries, filtering
- **Files**: `1.sql` through `13.sql`

### 🏫 DESE
- **Focus**: Educational data analysis
- **Skills**: Complex aggregations, educational metrics
- **Files**: `1.sql` through `13.sql`

### 🔐 Don't Panic!
- **Focus**: Security, password management, logging
- **Skills**: Data manipulation, security practices
- **Files**: `hack.sql`, `reset.sql`
- **Languages**: SQL, Java, Python

### 🌐 Happy to Connect
- **Focus**: Social networking features
- **Skills**: Social graph queries, user relationships
- **Files**: `schema.sql`, `connect.db`

### ☄️ Meteorite Cleaning
- **Focus**: Scientific data processing
- **Skills**: Data cleaning, CSV import, data validation
- **Files**: `import.sql`, `meteorites.csv`

### ⚾ Moneyball
- **Focus**: Sports analytics and statistics
- **Skills**: Advanced aggregations, sports metrics
- **Files**: `1.sql` through `12.sql`

### 📈 Normals
- **Focus**: Statistical analysis and normalization
- **Skills**: Statistical functions, data normalization
- **Files**: `1.sql` through `10.sql`

### 📦 Packages
- **Focus**: Package delivery and logistics
- **Skills**: Tracking queries, delivery optimization
- **Files**: `log.sql`, `answers.txt`

### 🎮 Players
- **Focus**: Gaming platform data
- **Skills**: User analytics, gaming metrics
- **Files**: `1.sql` through `10.sql`

### 🔍 The Private Eye
- **Focus**: Investigation and detective work
- **Skills**: Complex queries, data correlation
- **Files**: `private.sql`, `private.db`

### 🍩 Union Square Donuts
- **Focus**: Business management and sales
- **Skills**: Business analytics, sales reporting
- **Files**: `schema.sql`, `donuts.db`

### 👁️ Views
- **Focus**: Database views and virtual tables
- **Skills**: View creation, complex queries
- **Files**: `1.sql` through `10.sql`

### 🎓 your.harvard
- **Focus**: Academic data analysis
- **Skills**: Educational metrics, academic reporting
- **Files**: `indexes.sql`

## 🛠️ Technologies Used

- **SQLite**: Lightweight, serverless database engine
- **Java**: Object-oriented programming for database applications
- **Python**: Data science and database scripting
- **CS50 Library**: Harvard's introductory computer science library

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📚 Additional Documentation

- **[PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md)**: Detailed project organization guide
- **[CONTRIBUTING.md](CONTRIBUTING.md)**: Comprehensive contribution guidelines
- **Exercise READMEs**: Each exercise folder contains detailed documentation
- **Issue Templates**: Use `.github/ISSUE_TEMPLATE/` for bug reports and feature requests

## 🔧 Development Tools

- **SQL Linting**: Automated syntax checking via GitHub Actions
- **Database Validation**: Integrity checks for all database files
- **Code Quality**: Consistent formatting and documentation standards

## 🙏 Acknowledgments

- Harvard CS50 for the educational framework
- SQLite team for the excellent database engine
- The open-source community for inspiration and support

---

<div align="center">
  <p>Made with ❤️ for the SQL learning community</p>
  <p>
    <a href="#top">⬆️ Back to Top</a>
  </p>
</div>