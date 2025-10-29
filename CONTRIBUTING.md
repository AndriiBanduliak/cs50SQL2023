# 🤝 Contributing to SQL Practice Collection

Thank you for your interest in contributing to this project! This document provides guidelines and information for contributors.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [How to Contribute](#how-to-contribute)
- [Development Process](#development-process)
- [Pull Request Process](#pull-request-process)
- [Style Guidelines](#style-guidelines)
- [Reporting Issues](#reporting-issues)

## 📜 Code of Conduct

This project adheres to a code of conduct that we expect all contributors to follow. Please be respectful, inclusive, and constructive in all interactions.

## 🚀 Getting Started

### Prerequisites

- Git
- SQLite 3.x
- A text editor or IDE
- Basic knowledge of SQL

### Setting Up the Development Environment

1. Fork the repository
2. Clone your fork:
   ```bash
   git clone https://github.com/yourusername/sql-practice-collection.git
   cd sql-practice-collection
   ```
3. Create a new branch for your contribution:
   ```bash
   git checkout -b feature/your-feature-name
   ```

## 💡 How to Contribute

### Types of Contributions

We welcome several types of contributions:

- **New Exercises**: Add new SQL practice problems
- **Bug Fixes**: Fix issues in existing exercises
- **Documentation**: Improve README files and comments
- **Code Quality**: Refactor or optimize existing code
- **Translations**: Add translations for non-English speakers
- **Examples**: Add alternative solutions or approaches

### Adding New Exercises

When adding a new exercise:

1. Create a new directory with a descriptive name
2. Include the following files:
   - `schema.sql` - Database schema
   - `[exercise-name].db` - Sample database
   - `1.sql`, `2.sql`, etc. - Exercise queries
   - `README.md` - Exercise description and instructions

3. Follow the naming convention:
   - Use kebab-case for directory names
   - Use descriptive names that indicate the domain
   - Examples: `e-commerce-analytics`, `social-media-insights`

### Exercise Structure Template

```
new-exercise/
├── README.md          # Exercise description
├── schema.sql         # Database schema
├── exercise.db        # Sample database
├── 1.sql             # Basic queries
├── 2.sql             # Intermediate queries
├── 3.sql             # Advanced queries
└── solutions/        # Optional: solution files
    ├── 1.sql
    ├── 2.sql
    └── 3.sql
```

## 🔄 Development Process

### Before You Start

1. Check existing issues and pull requests
2. Discuss major changes in an issue first
3. Ensure your contribution aligns with project goals

### Making Changes

1. Make your changes in a feature branch
2. Test your changes thoroughly
3. Ensure all SQL queries work correctly
4. Update documentation as needed
5. Follow the style guidelines

### Testing Your Changes

- Verify all SQL queries execute without errors
- Test with different SQLite versions if possible
- Ensure database schemas are properly structured
- Check that exercise descriptions are clear and accurate

## 📝 Pull Request Process

### Before Submitting

- [ ] Code follows style guidelines
- [ ] All tests pass
- [ ] Documentation is updated
- [ ] Commit messages are clear and descriptive
- [ ] Branch is up to date with main

### Pull Request Template

When creating a pull request, please include:

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Code refactoring

## Testing
Describe how you tested your changes

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] No breaking changes
```

## 📏 Style Guidelines

### SQL Style

- Use UPPERCASE for SQL keywords
- Use double quotes for identifiers
- Indent subqueries and complex clauses
- Add comments for complex logic
- Use meaningful table and column names

```sql
-- Good example
SELECT "first_name", "last_name", "age"
FROM "users"
WHERE "age" > 18
  AND "status" = 'active'
ORDER BY "last_name" ASC;
```

### File Naming

- Use kebab-case for directories: `bed-and-breakfast`
- Use snake_case for SQL files: `user_analytics.sql`
- Use descriptive names: `frequently_reviewed.sql`

### Documentation Style

- Use clear, concise language
- Include examples where helpful
- Use proper markdown formatting
- Add emojis sparingly and appropriately

## 🐛 Reporting Issues

### Before Reporting

1. Check if the issue already exists
2. Try the latest version
3. Gather relevant information

### Issue Template

```markdown
**Describe the bug**
A clear description of what the bug is.

**To Reproduce**
Steps to reproduce the behavior:
1. Go to '...'
2. Run query '...'
3. See error

**Expected behavior**
What you expected to happen.

**Screenshots**
If applicable, add screenshots.

**Environment:**
- OS: [e.g. Windows, macOS, Linux]
- SQLite version: [e.g. 3.35.0]
- Browser: [if applicable]

**Additional context**
Any other context about the problem.
```

## 🏷️ Commit Message Guidelines

Use clear, descriptive commit messages:

```
feat: add new e-commerce analytics exercise
fix: correct syntax error in census queries
docs: update README with new exercise descriptions
refactor: optimize complex join queries
```

### Commit Types

- `feat`: New features
- `fix`: Bug fixes
- `docs`: Documentation changes
- `style`: Code style changes
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

## 📞 Getting Help

- Open an issue for questions
- Check existing documentation
- Review closed issues for similar problems

## 🙏 Recognition

Contributors will be recognized in:
- README.md contributors section
- Release notes
- Project documentation

Thank you for contributing to the SQL learning community! 🎉

---

<div align="center">
  <p>Questions? Open an <a href="https://github.com/yourusername/sql-practice-collection/issues">issue</a>!</p>
</div>