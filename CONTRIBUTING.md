# Contributing to RestoLogic

Thank you for your interest in contributing to RestoLogic! We welcome contributions from everyone. This document provides guidelines and instructions for contributing.

## Code of Conduct

Please be respectful and constructive in all interactions. We are committed to providing a welcoming and inclusive environment for all contributors.

## How to Contribute

### 1. Report Bugs

Found a bug? Please create an issue with:
- **Title**: Clear, concise description of the bug
- **Description**: Detailed explanation of the issue
- **Steps to Reproduce**: Step-by-step instructions
- **Expected Behavior**: What should happen
- **Actual Behavior**: What actually happens
- **Environment**: OS, Node version, etc.
- **Screenshots**: If applicable

### 2. Suggest Features

Have a feature idea? Please open an issue with:
- **Title**: Clear feature description
- **Rationale**: Why this feature is needed
- **Expected Behavior**: How it should work
- **Use Cases**: Real-world examples

### 3. Submit Code Changes

#### Fork and Clone
```bash
git clone https://github.com/YOUR_USERNAME/RestoLogic.git
cd RestoLogic
```

#### Create a Branch
```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/your-bug-fix-name
```

#### Make Changes
- Follow the existing code style
- Keep commits atomic and focused
- Write meaningful commit messages
- Add tests for new functionality
- Update documentation as needed

#### Code Style Guidelines
- Use consistent indentation (2 spaces)
- Use meaningful variable and function names
- Add comments for complex logic
- Follow JavaScript/Node.js best practices

#### Testing
```bash
# Run all tests
npm test

# Run tests in watch mode
npm test -- --watch

# Check code coverage
npm test -- --coverage
```

#### Commit Messages
Follow the conventional commits format:
```
type(scope): description

[optional body]

[optional footer]
```

**Types**: feat, fix, docs, style, refactor, test, chore
**Example**: `feat(orders): add order status tracking`

#### Push and Create Pull Request
```bash
git push origin feature/your-feature-name
```

Then create a Pull Request on GitHub with:
- Clear title and description
- Reference to related issues
- Explanation of changes
- Any breaking changes

### 4. Improve Documentation

Documentation improvements are always welcome:
- Fix typos
- Clarify instructions
- Add examples
- Improve README

## Pull Request Process

1. **Ensure all tests pass**
   ```bash
   npm test
   ```

2. **Update documentation** if needed

3. **Provide clear PR description** including:
   - What changes were made
   - Why the changes were made
   - How to test the changes
   - Any related issues

4. **Be responsive** to review feedback

5. **Maintainer approval** before merging

## Development Setup

### Prerequisites
- Node.js v16.0.0 or higher
- npm or yarn
- PostgreSQL (or compatible database)
- Git

### Setup Instructions
```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/RestoLogic.git
cd RestoLogic

# Install dependencies
npm install

# Create environment file
cp .env.example .env

# Update .env with your configuration

# Run database migrations
npm run db:migrate

# Start development server
npm run dev

# In another terminal, run tests
npm test
```

## Coding Standards

### Naming Conventions
- **Functions**: camelCase (e.g., `getUserOrders`)
- **Classes**: PascalCase (e.g., `OrderManager`)
- **Constants**: UPPER_SNAKE_CASE (e.g., `MAX_RETRIES`)

### File Organization
- Controllers: `src/controllers/`
- Models: `src/models/`
- Services: `src/services/`
- Routes: `src/routes/`
- Utilities: `src/utils/`
- Tests: `tests/`

### Comments
```javascript
// Single line comments for brief explanations

/**
 * Multi-line comments for functions and complex logic
 * @param {type} paramName - Description
 * @returns {type} Description of return value
 */
```

## Questions or Need Help?

- 📖 Check [documentation](./docs/)
- 💬 Start a [discussion](https://github.com/datavantagemissouri-web/RestoLogic/discussions)
- 📧 Email: [your-email@example.com]

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

Thank you for contributing to RestoLogic! 🎉