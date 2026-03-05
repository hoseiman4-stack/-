# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Repository Status

This repository is in its **initial state** — no source files or history exist yet. This CLAUDE.md was created as a foundational document. Update every section below as the project evolves.

---

## Project Overview

> **TODO:** Replace this section with a description of what this project does, its purpose, and who uses it.

```
Name:    -
Remote:  hoseiman4-stack/-
```

---

## Repository Structure

> **TODO:** Fill in the directory layout once files are added. Example template:

```
/
├── src/           # Application source code
├── tests/         # Automated tests
├── docs/          # Documentation
├── scripts/       # Build and utility scripts
└── CLAUDE.md      # This file
```

---

## Development Setup

> **TODO:** Add setup instructions. Until then, the general workflow is:

```bash
# 1. Clone the repository
git clone <repo-url>
cd -

# 2. Install dependencies (fill in the correct command)
# npm install | pip install -r requirements.txt | go mod download | etc.

# 3. Run the project (fill in the correct command)
# npm start | python main.py | go run . | etc.
```

---

## Development Workflow

### Branching Strategy

- **Main branch:** `main` (or `master`) — production-ready code only
- **Feature branches:** `feature/<short-description>`
- **Bug fix branches:** `fix/<short-description>`
- **Claude-initiated branches:** `claude/<task-id>` — created automatically by Claude Code

### Commit Messages

Follow the conventional commits format:

```
<type>(<optional scope>): <short summary>

<optional body>
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

Examples:
```
feat(auth): add OAuth2 login flow
fix(api): handle null response from /users endpoint
docs: update setup instructions in README
```

### Pull Requests

- Keep PRs focused on a single concern
- Include a clear description of what changed and why
- Reference related issues with `Closes #<issue-number>`
- Ensure all tests pass before requesting review

---

## Testing

> **TODO:** Add test commands and conventions once a test framework is chosen.

```bash
# Run all tests (fill in correct command)
# npm test | pytest | go test ./... | etc.

# Run a single test
# <command> <path-to-test-file>
```

**Conventions:**
- Write tests for all new features and bug fixes
- Aim for meaningful coverage, not just high percentage
- Test file naming: `<module>.test.<ext>` or `test_<module>.<ext>`

---

## Code Style & Linting

> **TODO:** Add linter/formatter commands once tooling is configured.

```bash
# Lint (fill in correct command)
# npm run lint | flake8 . | golangci-lint run

# Format (fill in correct command)
# npm run format | black . | gofmt -w .
```

**General conventions (update for language-specific rules):**
- Prefer clarity over cleverness
- Keep functions small and single-purpose
- Avoid unnecessary abstractions
- Delete dead code rather than commenting it out

---

## Environment Variables

> **TODO:** Document required environment variables.

| Variable | Required | Description |
|----------|----------|-------------|
| `NODE_ENV` | No | `development` \| `production` |

Store secrets in a `.env` file (never commit it). Use `.env.example` as a template.

---

## Key Conventions for AI Assistants

When working in this repository, follow these rules:

### Do
- Read existing files before editing them
- Match the code style already present in the file being edited
- Write the minimum code necessary to accomplish the task
- Add comments only where logic is non-obvious
- Run linters/tests after making changes
- Commit with descriptive messages following the format above
- Push to the designated `claude/<task-id>` branch

### Do Not
- Add unrequested features, refactors, or "improvements"
- Add error handling for scenarios that cannot occur
- Create new abstractions or helpers for single-use operations
- Commit `.env` files, secrets, or large binaries
- Force-push to `main` or `master`
- Skip pre-commit hooks (`--no-verify`)
- Amend already-published commits

### File Editing Workflow
1. Read the file first to understand context
2. Make the minimal targeted change
3. Verify the change is correct and complete
4. Run relevant tests or linters
5. Commit and push

---

## Common Tasks

> **TODO:** Add project-specific common commands here.

```bash
# Example placeholders — replace with real commands
# npm run build       # Build for production
# npm run dev         # Start development server
# npm run test:watch  # Run tests in watch mode
```

---

## Deployment

> **TODO:** Document how the project is deployed.

---

## Getting Help

- Open an issue in this repository for bugs or feature requests
- Reference specific files and line numbers when asking questions
- For Claude Code feedback: https://github.com/anthropics/claude-code/issues
