# CLAUDE.md

## Repository Overview

This is the **teste** repository (`lucianolopestx/teste`). It is currently in its initial state with no application code, serving as a fresh project workspace.

## Project Structure

```
teste/
├── CLAUDE.md          # AI assistant guidance (this file)
└── .git/              # Git version control
```

## Development Workflow

### Branching

- The default branch is used for stable, reviewed code.
- Feature branches should follow the naming convention: `feature/<description>` or `fix/<description>`.
- Always create pull requests for code review before merging.

### Commits

- Write clear, descriptive commit messages.
- Use imperative mood in commit subjects (e.g., "Add feature" not "Added feature").
- Keep commits focused on a single logical change.

### Getting Started

```bash
git clone <repository-url>
cd teste
```

## Conventions for AI Assistants

- Read existing code before making modifications.
- Do not create unnecessary files — prefer editing existing ones.
- Keep changes minimal and focused on what was requested.
- Do not add comments, docstrings, or type annotations to code you didn't change.
- Avoid over-engineering; implement only what is needed.
- Never commit secrets, credentials, or `.env` files.
- Run any available tests and linters before committing.
