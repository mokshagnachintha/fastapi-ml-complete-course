# Contributing to FastAPI ML Complete Course

Thank you for your interest in contributing to the FastAPI ML Complete Course! We welcome contributions from the community. This guide will help you get started.

## Code of Conduct

We are committed to providing a welcoming and inspiring community. Please read and follow our Code of Conduct:

- Be respectful and inclusive
- Welcome different perspectives and experiences
- Focus on constructive feedback
- Report unacceptable behavior to the maintainers

## How Can I Contribute?

### 1. Reporting Bugs

If you find a bug, please create an issue with:
- **Clear description** of the bug
- **Steps to reproduce** the issue
- **Expected behavior** vs actual behavior
- **Your environment** (Python version, OS, etc.)
- **Screenshots or code snippets** if applicable

### 2. Suggesting Enhancements

For feature requests:
- Use a clear and descriptive title
- Provide a detailed description of the suggested enhancement
- List some examples of similar features in other projects
- Explain why this enhancement would be useful

### 3. Code Contributions

We welcome pull requests! Here's how to contribute:

#### Step 1: Fork the Repository
```bash
# Click "Fork" on GitHub
```

#### Step 2: Clone Your Fork
```bash
git clone https://github.com/your-username/fastapi-ml-complete-course.git
cd fastapi-ml-complete-course
```

#### Step 3: Create a Branch
```bash
git checkout -b feature/your-feature-name
# or for bugfixes
git checkout -b bugfix/your-bugfix-name
```

**Branch Naming Conventions:**
- `feature/add-new-endpoint` for new features
- `bugfix/fix-auth-issue` for bug fixes
- `docs/update-readme` for documentation
- `test/add-integration-tests` for tests
- `refactor/optimize-database` for refactoring

#### Step 4: Make Your Changes

- Write clear, readable code
- Follow PEP 8 style guide
- Add comments for complex logic
- Update relevant documentation

#### Step 5: Test Your Changes

```bash
# Run unit tests
pytest . -v

# Run specific test file
pytest tests/test_module.py -v

# Check code coverage
pytest . --cov=app --cov-report=html
```

#### Step 6: Commit Your Changes

```bash
git add .
git commit -m "feat: add new prediction endpoint"
# or
git commit -m "fix: resolve authentication bug in JWT validation"
```

**Commit Message Format:**
- `feat:` for new features
- `fix:` for bug fixes
- `docs:` for documentation updates
- `test:` for test additions
- `refactor:` for code refactoring
- `perf:` for performance improvements

#### Step 7: Push to Your Fork
```bash
git push origin feature/your-feature-name
```

#### Step 8: Create a Pull Request

1. Go to your fork on GitHub
2. Click "Compare & pull request"
3. Fill in the PR description:
   - **Describe your changes** clearly
   - **Reference related issues** (Closes #123)
   - **Explain your approach** and any tradeoffs
   - **List any breaking changes**

## Coding Standards

### Python Style Guide

We follow PEP 8:
```python
# Good
def calculate_price(base_price: float, tax_rate: float) -> float:
    """Calculate price including tax."""
    return base_price * (1 + tax_rate)

# Bad
def calculatePrice(basePrice,taxRate):
    return basePrice*(1+taxRate)
```

### Type Hints

Always use type hints:
```python
from typing import List, Optional

def get_users(user_ids: List[int]) -> Optional[List[dict]]:
    """Fetch users by IDs."""
    pass
```

### Docstrings

Use clear docstrings:
```python
def predict_price(features: dict) -> float:
    """
    Predict house price based on features.
    
    Args:
        features: Dictionary containing feature values
        
    Returns:
        Predicted price as float
        
    Raises:
        ValueError: If features are invalid
    """
    pass
```

### Testing

- Write tests for new features
- Maintain >80% code coverage
- Test both success and failure cases
- Use meaningful test names

```python
def test_prediction_with_valid_features():
    """Test prediction endpoint with valid input."""
    pass

def test_prediction_with_invalid_features():
    """Test prediction endpoint raises error for invalid input."""
    pass
```

## Project Structure

```
fastapi-ml-complete-course/
├── 1. Introduction to APIs/
├── 2. Introduction to FastAPI/
├── 3. Building APIs/
├── 4. Database Integration/
├── 5. Machine Learning Integration/
├── 6. Advanced FastAPI Concepts/
├── 7. Testing & Debugging/
├── 8. Performance Optimization and Monitoring/
├── 9. Capstone Project/
├── README.md
├── GETTING_STARTED.md
├── CONTRIBUTING.md
├── LICENSE
└── requirements.txt
```

## Review Process

All pull requests go through:

1. **Automated checks** (linting, tests)
2. **Code review** by maintainers
3. **Approval** and merge

We aim to review PRs within 2 weeks.

## Questions or Need Help?

- 📖 Check the README.md
- 🚀 See GETTING_STARTED.md
- 💬 Open an issue with the question tag
- 🔗 Reference related issues or discussions

## Recognition

Contributors will be recognized in:
- Pull request comments
- README.md contributors section
- Release notes

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

## Commit Conventions

Following conventional commits helps us maintain clear history:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat` - A new feature
- `fix` - A bug fix
- `docs` - Documentation only changes
- `style` - Changes that don't affect code meaning
- `refactor` - Code change that neither fixes a bug nor adds a feature
- `perf` - Code change that improves performance
- `test` - Adding missing tests
- `chore` - Changes to build process or dependencies

**Example:**
```
feat(ml-model): add batch prediction endpoint

Add support for batch ML predictions to improve throughput
for high-volume requests.

Closes #42
```

## Additional Notes

- Please squash commits before final review
- Keep PRs focused on a single issue
- Update documentation as needed
- Add tests for new functionality

Thank you for contributing! 🎉
