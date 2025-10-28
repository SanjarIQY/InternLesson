# C# Best Practices Training

Naming Standards, Code Analyzers, and Coding Standards

## Overview

This training presentation covers essential C# best practices including:

- ✅ C# Naming Conventions (PascalCase, camelCase, interfaces)
- ✅ Code Analyzers & Static Analysis
- ✅ Microsoft Coding Standards
- ✅ Common Violations & How to Fix Them
- ✅ Setting Up Code Quality Pipelines

## How to View

### Option 1: Direct HTML File
1. Open `index.html` in your web browser
2. That's it! The presentation is self-contained

### Option 2: GitHub Pages (Recommended)

If you want to host it on GitHub Pages like the async training:

1. Push this repository to GitHub
2. Go to Settings → Pages
3. Select the `main` branch and `/ (root)` folder
4. Your presentation will be live at `https://yourusername.github.io/repository-name`

### Option 3: Local Server

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js
npx http-server

# Then visit http://localhost:8000
```

## File Structure

```
.
├── index.html          # Main presentation file
├── README.md           # This file
└── .gitignore          # Git ignore rules
```

## Training Duration

- **Time:** ~60 minutes
- **Level:** Junior to Mid-Level
- **Format:** Self-paced with examples

## Key Topics Covered

1. **Naming Conventions**
   - PascalCase for public APIs
   - camelCase for local/private
   - Interface naming (I prefix)
   - Async method naming
   - Boolean naming patterns

2. **Code Analyzers**
   - What are Roslyn analyzers
   - Installing and configuring analyzers
   - Setting up .editorconfig
   - Directory.Build.props configuration

3. **Coding Standards**
   - Prefer 'var' for local variables
   - Object initializers
   - Null-conditional operators
   - Pattern matching
   - Expression-bodied members
   - String interpolation
   - Using statements
   - And more...

4. **Practical Examples**
   - ❌ Wrong vs ✅ Correct code examples
   - Common violations and their fixes
   - Best practices checklist

## Learning Objectives

After completing this training, participants will be able to:

- Apply consistent C# naming conventions
- Configure and use code analyzers
- Follow Microsoft coding standards
- Identify and fix common violations
- Set up automated code quality checks

## Resources

- [Microsoft C# Coding Conventions](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)
- [Code Analysis Overview](https://docs.microsoft.com/en-us/dotnet/fundamentals/code-analysis/overview)
- [EditorConfig](https://editorconfig.org/)

## License

This training material is provided for educational purposes.

## Contributing

Feel free to submit issues or pull requests to improve the training content.

