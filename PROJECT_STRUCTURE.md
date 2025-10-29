# 📁 Project Structure

This document provides a detailed overview of the SQL Practice Collection project structure and organization.

## 🏗️ Root Level Files

```
├── README.md                 # Main project documentation
├── LICENSE                   # MIT License
├── CONTRIBUTING.md          # Contribution guidelines
├── .gitignore               # Git ignore rules
├── PROJECT_STRUCTURE.md     # This file
└── .github/                 # GitHub configuration
    ├── ISSUE_TEMPLATE/      # Issue templates
    └── workflows/           # GitHub Actions
```

## 📚 Exercise Categories

### 🛫 Transportation & Logistics
- **ATL/**: Airline management system
- **Packages/**: Delivery and logistics tracking

### 🏨 Hospitality & Tourism
- **Bed and Breakfast/**: Hotel booking system

### 📊 Government & Demographics
- **Census Taker/**: Population data analysis
- **your.harvard/**: Academic data analysis

### 🎓 Education
- **Cyberchase/**: Educational content management
- **DESE/**: Educational data analysis

### 🔐 Security & Technology
- **Don't Panic!/**: Security and password management
- **Don't Panic! with Java/**: Java implementation
- **dont-panic-python/**: Python implementation

### 🌐 Social & Networking
- **Happy to Connect/**: Social networking platform

### 🔬 Science & Research
- **Meteorite Cleaning/**: Scientific data processing

### ⚾ Sports & Analytics
- **Moneyball/**: Sports analytics and statistics

### 📈 Statistics & Analysis
- **Normals/**: Statistical analysis and normalization
- **Normals_old/**: Previous version (archived)
- **Players/**: Gaming platform data
- **views/**: Database views practice

### 🔍 Investigation & Research
- **The Private Eye/**: Investigation database

### 🍩 Business & Commerce
- **Union Square Donuts/**: Business management system

## 📋 File Naming Conventions

### SQL Files
- `schema.sql`: Database schema definitions
- `1.sql`, `2.sql`, etc.: Progressive exercise files
- `[descriptive-name].sql`: Specific query files
- `import.sql`: Data import scripts
- `reset.sql`: Database reset scripts

### Database Files
- `[exercise-name].db`: SQLite database files
- `[exercise-name].csv`: CSV data files

### Documentation
- `README.md`: Exercise-specific documentation
- `answers.txt`: Exercise solutions (where applicable)

### Code Files
- `[name].java`: Java implementation files
- `[name].py`: Python implementation files
- `[name].class`: Compiled Java files
- `[name].jar`: Java library files

## 🎯 Exercise Difficulty Levels

### Beginner
- Basic SELECT queries
- Simple WHERE clauses
- Single table operations
- **Examples**: Cyberchase, basic DESE exercises

### Intermediate
- JOIN operations
- Complex WHERE clauses
- Aggregation functions
- Views and subqueries
- **Examples**: ATL, Bed and Breakfast, Census Taker

### Advanced
- Complex statistical analysis
- Multi-table joins
- Performance optimization
- Security concepts
- **Examples**: Moneyball, Don't Panic!, Packages

## 🔧 Technology Stack

### Databases
- **SQLite 3.x**: Primary database engine
- **CSV**: Data import/export format

### Programming Languages
- **SQL**: Primary query language
- **Java**: Object-oriented database applications
- **Python**: Data science and scripting

### Tools & Libraries
- **sqlite-jdbc**: Java SQLite driver
- **CS50 Library**: Python database library

## 📊 Data Characteristics

### Real-world Datasets
- Airline flight data
- Hotel booking information
- Census demographic data
- Sports statistics
- Scientific measurements

### Synthetic Data
- User accounts and passwords
- Package delivery records
- Social network connections
- Educational content

## 🎨 Design Principles

### Consistency
- Uniform file naming across exercises
- Standardized README structure
- Consistent code formatting

### Educational Value
- Progressive difficulty levels
- Real-world scenarios
- Multiple implementation approaches

### Maintainability
- Clear documentation
- Modular structure
- Version control friendly

## 🚀 Getting Started

1. **Choose an Exercise**: Browse the categories above
2. **Read the README**: Check the exercise-specific documentation
3. **Open the Database**: Use SQLite to explore the data
4. **Run the Queries**: Execute the SQL files in order
5. **Experiment**: Try your own queries and modifications

## 📝 Contributing

When adding new exercises:

1. Create a new directory with a descriptive name
2. Follow the file naming conventions
3. Include a comprehensive README.md
4. Add appropriate difficulty level indicators
5. Test all SQL queries thoroughly

## 🔍 Navigation Tips

- Use the main README.md for project overview
- Check individual exercise READMEs for specific details
- Look for `schema.sql` files to understand database structure
- Start with `1.sql` files for basic exercises
- Check `answers.txt` for solutions when available