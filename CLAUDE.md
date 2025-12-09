# CLAUDE.md

This file provides context and guidelines for Claude (AI assistants) when working on this project.

## Project Overview

This is a playground repository for experimenting with Claude Code and AI-assisted development workflows.

## Purpose of CLAUDE.md

CLAUDE.md files serve as a communication bridge between human developers and AI assistants. They provide:

- Project-specific context and architecture information
- Coding standards and conventions
- Important patterns and anti-patterns
- Development workflow guidelines
- Links to relevant documentation

## Project Structure

Currently, this is a fresh repository. As the project grows, document the structure here:

```
/
├── CLAUDE.md          # This file - context for AI assistants
├── README.md          # Project documentation for humans
└── [other files]      # To be added
```

## Development Guidelines

### Code Style
- Follow language-specific best practices
- Keep code simple and maintainable
- Prefer clarity over cleverness
- Write self-documenting code with clear variable names

### Git Workflow
- Write clear, descriptive commit messages
- Keep commits focused and atomic
- Branch naming: Use descriptive names (e.g., `feature/add-authentication`, `fix/login-bug`)

### Testing
- Write tests for new features
- Ensure tests pass before committing
- Document test scenarios for complex functionality

## Common Tasks

### Adding New Features
1. Create a new branch from the main branch
2. Implement the feature with tests
3. Commit with a descriptive message
4. Push and create a pull request

### Bug Fixes
1. Reproduce the bug
2. Write a test that fails
3. Fix the bug
4. Verify the test passes
5. Commit and push

## Important Notes

- **Security**: Never commit secrets, API keys, or sensitive data
- **Dependencies**: Document why dependencies are added
- **Breaking Changes**: Clearly communicate any breaking changes

## Resources

- [Claude Code Documentation](https://github.com/anthropics/claude-code)
- [Anthropic Documentation](https://docs.anthropic.com)

## Questions?

If you need clarification on project requirements or architecture decisions, ask the human developer before proceeding with significant changes.

---

*This file should be updated as the project evolves to reflect current architecture, patterns, and conventions.*
