# CLAUDE.md - AI Assistant Guide for pydantic-tutorial

## Repository Overview

This repository is a **Pydantic tutorial project** designed to demonstrate and teach Pydantic usage patterns, validation techniques, and best practices in Python.

**Repository**: AJ-appz/pydantic-tutorial
**Primary Language**: Python
**Framework**: Pydantic (Python data validation library)
**Status**: Initial development phase

## Project Purpose

This project serves as a learning resource and reference implementation for:
- Pydantic model definitions and validation
- Type hints and data validation patterns
- Schema generation and serialization
- Advanced Pydantic features (validators, settings, custom types)

## Current Repository Structure

```
pydantic-tutorial/
├── README.md          # Project documentation
├── CLAUDE.md          # This file - AI assistant guide
└── .git/              # Git version control
```

## Expected Project Structure (To Be Developed)

```
pydantic-tutorial/
├── README.md                 # Project overview and setup
├── CLAUDE.md                 # AI assistant guide
├── requirements.txt          # Python dependencies
├── pyproject.toml           # Project configuration (optional)
├── .gitignore               # Git ignore patterns
├── src/                     # Source code
│   ├── __init__.py
│   ├── models/              # Pydantic models
│   │   ├── __init__.py
│   │   ├── base.py          # Base models
│   │   └── examples.py      # Example models
│   ├── validators/          # Custom validators
│   │   └── __init__.py
│   └── utils/               # Utility functions
│       └── __init__.py
├── examples/                # Tutorial examples
│   ├── 01_basic_models.py
│   ├── 02_validation.py
│   ├── 03_advanced.py
│   └── ...
├── tests/                   # Test suite
│   ├── __init__.py
│   ├── test_models.py
│   └── test_validators.py
└── docs/                    # Additional documentation
    └── notes.md
```

## Development Workflows

### 1. Initial Setup

When setting up the project for the first time:

```bash
# Ensure you're on the correct branch
git checkout claude/claude-md-mi7kcwa5qddk70z6-01YNEDFqG8hRnZnHh2JY5uVV

# Create virtual environment
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install pydantic pytest mypy black flake8
```

### 2. Adding New Features

When implementing new Pydantic examples or features:

1. Create appropriate directory structure if needed
2. Write the model/validator code with proper type hints
3. Add corresponding tests
4. Update examples if tutorial-related
5. Commit with descriptive messages
6. Push to the feature branch

### 3. Git Workflow

**Current Development Branch**: `claude/claude-md-mi7kcwa5qddk70z6-01YNEDFqG8hRnZnHh2JY5uVV`

**Commit Guidelines**:
- Use clear, descriptive commit messages
- Prefix commits with context: `feat:`, `fix:`, `docs:`, `test:`, `refactor:`
- Examples:
  - `feat: add basic user model with validation`
  - `docs: add validation examples to tutorial`
  - `test: add tests for custom validators`

**Push Command**:
```bash
git push -u origin claude/claude-md-mi7kcwa5qddk70z6-01YNEDFqG8hRnZnHh2JY5uVV
```

## Python & Pydantic Conventions

### 1. Code Style

- **PEP 8**: Follow Python's PEP 8 style guide
- **Line Length**: Maximum 88 characters (Black formatter default)
- **Type Hints**: Always use type hints for function signatures and class attributes
- **Docstrings**: Use Google-style or NumPy-style docstrings

### 2. Pydantic Specific Conventions

#### Model Definitions

```python
from pydantic import BaseModel, Field, validator
from typing import Optional, List
from datetime import datetime

class User(BaseModel):
    """User model with validation.

    Attributes:
        id: Unique user identifier
        username: User's username (3-50 characters)
        email: Valid email address
        created_at: Account creation timestamp
    """
    id: int = Field(..., gt=0, description="User ID must be positive")
    username: str = Field(..., min_length=3, max_length=50)
    email: str
    created_at: datetime = Field(default_factory=datetime.now)
    tags: Optional[List[str]] = None

    @validator('email')
    def validate_email(cls, v):
        """Validate email format."""
        if '@' not in v:
            raise ValueError('Invalid email address')
        return v.lower()

    class Config:
        """Pydantic model configuration."""
        validate_assignment = True
        json_encoders = {
            datetime: lambda v: v.isoformat()
        }
```

#### Key Patterns

1. **Field Validation**: Use `Field()` for constraints and metadata
2. **Validators**: Use `@validator` for custom validation logic
3. **Config Class**: Define model behavior in nested `Config` class
4. **Type Hints**: Always specify types, use `Optional` for nullable fields
5. **Defaults**: Use `Field(default_factory=...)` for mutable defaults

### 3. File Organization

- **One model per file** for complex models
- **Group related models** in the same file for simple cases
- **Separate validators** into dedicated modules when reusable
- **Keep examples simple** and focused on one concept

### 4. Naming Conventions

- **Classes**: PascalCase (e.g., `UserModel`, `ProductValidator`)
- **Functions/Methods**: snake_case (e.g., `validate_email`, `parse_data`)
- **Constants**: UPPER_SNAKE_CASE (e.g., `MAX_LENGTH`, `DEFAULT_TIMEOUT`)
- **Private**: Prefix with underscore (e.g., `_internal_method`)

## Testing Standards

### Test Structure

```python
import pytest
from pydantic import ValidationError
from src.models.user import User

class TestUserModel:
    """Test suite for User model."""

    def test_valid_user_creation(self):
        """Test creating a user with valid data."""
        user = User(
            id=1,
            username="testuser",
            email="test@example.com"
        )
        assert user.id == 1
        assert user.username == "testuser"
        assert user.email == "test@example.com"

    def test_invalid_email_raises_error(self):
        """Test that invalid email raises ValidationError."""
        with pytest.raises(ValidationError) as exc_info:
            User(id=1, username="testuser", email="invalid")

        errors = exc_info.value.errors()
        assert any('email' in str(e) for e in errors)

    def test_email_normalization(self):
        """Test that email is normalized to lowercase."""
        user = User(id=1, username="test", email="TEST@EXAMPLE.COM")
        assert user.email == "test@example.com"
```

### Testing Guidelines

- **Test Coverage**: Aim for >80% coverage on model validation logic
- **Test Naming**: Use descriptive names starting with `test_`
- **Fixtures**: Use pytest fixtures for common test data
- **Parametrize**: Use `@pytest.mark.parametrize` for multiple test cases
- **Error Testing**: Always test validation errors with `pytest.raises(ValidationError)`

## Documentation Standards

### 1. Code Documentation

- **Module Docstrings**: Every Python file should have a module-level docstring
- **Class Docstrings**: Explain the purpose and attributes of each model
- **Method Docstrings**: Document parameters, return values, and exceptions
- **Inline Comments**: Use sparingly, only for complex logic

### 2. Tutorial Examples

When creating tutorial examples:

1. **Start Simple**: Begin with basic concepts
2. **Progressive Complexity**: Build on previous examples
3. **Explain Why**: Include comments explaining the reasoning
4. **Show Output**: Include example inputs and expected outputs
5. **Common Pitfalls**: Highlight common mistakes and how to avoid them

Example structure:
```python
"""
Example 01: Basic Pydantic Models

This example demonstrates:
- Creating a simple Pydantic model
- Basic field types
- Automatic validation
"""

from pydantic import BaseModel

# Define a simple model
class Book(BaseModel):
    title: str
    author: str
    pages: int
    isbn: str

# Create an instance with valid data
book = Book(
    title="Python Mastery",
    author="Jane Doe",
    pages=350,
    isbn="978-0-123456-78-9"
)

print(book.json())  # Output: {"title": "Python Mastery", ...}

# This will raise ValidationError (pages must be an integer)
# book = Book(title="Test", author="Test", pages="invalid", isbn="123")
```

## Common Pydantic Patterns

### 1. Data Validation

```python
# Use validators for complex validation logic
@validator('field_name')
def validate_field(cls, v):
    if not meets_criteria(v):
        raise ValueError('error message')
    return v
```

### 2. Data Transformation

```python
# Transform data during validation
@validator('email', pre=True)
def normalize_email(cls, v):
    return v.lower().strip() if isinstance(v, str) else v
```

### 3. Model Composition

```python
# Nest models for complex structures
class Address(BaseModel):
    street: str
    city: str
    country: str

class User(BaseModel):
    name: str
    address: Address  # Nested model
```

### 4. Custom Types

```python
# Create reusable custom types
from pydantic import constr

Username = constr(min_length=3, max_length=50, regex='^[a-zA-Z0-9_]+$')

class User(BaseModel):
    username: Username
```

## AI Assistant Guidelines

### When Working on This Repository

1. **Understand Context**: This is a tutorial project - prioritize clarity and education
2. **Follow Pydantic Best Practices**: Use modern Pydantic V2 patterns when applicable
3. **Write Tests**: Always include tests for new models and validators
4. **Document Thoroughly**: Add clear docstrings and comments
5. **Keep Examples Simple**: Tutorial code should be easy to understand
6. **Version Awareness**: Check if using Pydantic V1 or V2 (check requirements.txt)

### Code Review Checklist

Before committing code, verify:

- [ ] Type hints are present and correct
- [ ] Docstrings are complete and accurate
- [ ] Tests are included and passing
- [ ] No security vulnerabilities (SQL injection, XSS, etc.)
- [ ] Code follows PEP 8 style guidelines
- [ ] Validation logic is comprehensive
- [ ] Error messages are clear and helpful
- [ ] Examples are well-commented

### Common Tasks

#### Adding a New Pydantic Model

1. Create model file in `src/models/`
2. Define model with proper type hints and validators
3. Add docstrings
4. Create corresponding tests in `tests/`
5. Add example usage in `examples/`
6. Update README if it's a major addition

#### Adding a Tutorial Example

1. Create numbered example file in `examples/`
2. Include explanatory docstring at top
3. Use comments to explain each step
4. Show both valid and invalid cases
5. Include expected output in comments
6. Keep focused on one concept

#### Fixing a Bug

1. Understand the issue
2. Write a failing test that reproduces the bug
3. Fix the code
4. Verify test now passes
5. Check for similar issues elsewhere
6. Commit with clear description

## Dependencies and Tools

### Core Dependencies

- **pydantic**: Data validation using Python type hints
- **python**: >=3.7 (3.8+ recommended for better type hints)

### Development Dependencies

- **pytest**: Testing framework
- **mypy**: Static type checking
- **black**: Code formatting
- **flake8**: Linting
- **pytest-cov**: Test coverage reporting

### Recommended VS Code Extensions

- Python
- Pylance
- Python Test Explorer
- autoDocstring

## Security Considerations

### Validation Security

1. **Always Validate Input**: Never trust external data
2. **Sanitize Strings**: Be cautious with user-provided strings
3. **Limit Size**: Set max_length on string fields
4. **Numeric Bounds**: Use gt/lt/ge/le constraints on numbers
5. **Regex Safety**: Avoid complex regex that could cause ReDoS

### Common Vulnerabilities to Avoid

- **Mass Assignment**: Be explicit about allowed fields
- **Injection Attacks**: Validate and sanitize all inputs
- **Information Disclosure**: Don't expose sensitive data in error messages
- **Denial of Service**: Set reasonable limits on collection sizes

## Additional Resources

### Pydantic Documentation

- Official Docs: https://docs.pydantic.dev/
- GitHub: https://github.com/pydantic/pydantic
- Migration Guide (V1 to V2): https://docs.pydantic.dev/latest/migration/

### Python Resources

- PEP 8: https://pep8.org/
- Type Hints: https://docs.python.org/3/library/typing.html
- pytest: https://docs.pytest.org/

## Version History

- **2025-11-20**: Initial CLAUDE.md creation - repository structure and conventions established

## Questions or Issues?

For questions about this codebase or suggestions for improvements, please:
1. Check existing documentation
2. Review Pydantic official documentation
3. Open an issue in the repository

---

**Last Updated**: 2025-11-20
**Maintained By**: AI Assistant (Claude)
**For**: AJ-appz/pydantic-tutorial
