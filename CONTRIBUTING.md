# Contributing to Flight Data ETL Pipeline

Thank you for your interest in contributing! This document provides guidelines for contributing to this project.

## How to Contribute

1. **Fork the repository**
   ```bash
   git clone https://github.com/your-username/flight-data-etl-pipeline.git
   cd flight-data-etl-pipeline
   ```

2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make your changes**
   - Ensure code follows the project style
   - Add documentation for new features
   - Test thoroughly in your Databricks workspace

4. **Commit with clear messages**
   ```bash
   git commit -m "Add: descriptive message of changes"
   ```

5. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Submit a Pull Request**
   - Describe your changes clearly
   - Reference any related issues
   - Include examples if applicable

## Code Guidelines

### Notebook Style
- Use markdown cells to document sections
- Add comments for complex logic
- Include output examples for verification
- Use consistent naming conventions

### Python Code
```python
# Good examples:
def process_flight_data(df, date_col='date'):
    """Transform raw flight data with proper schema."""
    return df.select('*').filter(col(date_col).isNotNull())

# Add docstrings for functions
# Keep functions focused and reusable
```

### Naming Conventions
- DataFrames: `df_bronze`, `df_silver`, `df_gold_monthly`
- Paths: `checkpoint_dir`, `landing_zone`
- Functions: `snake_case` (e.g., `calculate_delays`)
- Variables: descriptive names, avoid single letters

## Testing

- Test new features in a fresh Databricks notebook
- Verify against sample datasets
- Check for schema compatibility
- Validate output correctness

## Issues

Found a bug or have an idea?
- Check existing issues first
- Provide detailed description
- Include error messages and logs
- Suggest solutions if possible

## Documentation

- Update README.md for new features
- Add inline comments for complex logic
- Include usage examples
- Document any new dependencies

## Code of Conduct

- Be respectful and inclusive
- Provide constructive feedback
- Focus on the work, not the person
- Help others learn

Thank you for contributing!
