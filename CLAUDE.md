# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working on this repository.

## Project Overview

**mysite** is a web project currently in its initial setup phase. The repository is hosted at `hirohiro2003/mysite` and is in early development — no application code, framework, or dependencies have been added yet.

## Repository Status

- **State**: Empty / initial scaffolding
- **Current content**: `README.md` only
- **Technology stack**: Not yet determined
- **Active development branch**: `claude/add-claude-documentation-BiyJG`

## Git Conventions

### Branch Naming

- Claude AI development branches follow the pattern: `claude/<description>-<sessionId>`
- The main branch is `main` (remote: `origin/main`)
- A `master` branch also exists locally

### Commits

- Commit signing is enabled via SSH key — do not skip signing (`--no-gpg-sign`)
- Write clear, descriptive commit messages in the imperative mood (e.g., `Add login page`, `Fix navigation bug`)
- Keep commits focused and atomic

### Pushing

Always push with tracking:
```bash
git push -u origin <branch-name>
```

Branch names for Claude sessions must start with `claude/` — pushing to other branches will result in a 403 error.

### Workflow

1. Develop on the designated `claude/` branch
2. Commit changes with descriptive messages
3. Push to the same `claude/` branch
4. Open a pull request targeting `main`

## Development Setup

No setup steps are required yet. When the stack is chosen, update this section with:
- Installation instructions (e.g., `npm install`, `pip install -r requirements.txt`)
- Environment variable setup (e.g., copy `.env.example` to `.env`)
- Local development server command
- Database setup / migration steps

## Testing

No test framework has been configured. When tests are added, document:
- How to run the full test suite
- How to run a single test file
- Coverage reporting commands

## Code Style & Conventions

No linter or formatter has been configured. When established, document:
- Formatter (e.g., Prettier, Black, gofmt)
- Linter (e.g., ESLint, Flake8, Clippy)
- How to run checks locally
- Whether CI enforces formatting

## Key Files (to be added)

| File | Purpose |
|------|---------|
| `README.md` | Project overview and quick-start |
| `CLAUDE.md` | This file — AI assistant guidance |
| `.env.example` | Template for environment variables |
| `.gitignore` | Files excluded from version control |

## コミュニケーションスタイル

- **常に日本語で返答する**

## Instructions for AI Assistants

- **Read before editing**: Always read a file before modifying it
- **Minimal changes**: Only modify what is directly required by the task
- **No speculation**: Do not add features, abstractions, or error handling that wasn't requested
- **Security**: Never commit secrets, credentials, or `.env` files
- **Branch discipline**: Always work on the designated `claude/` branch; never push to `main` directly
- **Update this file**: When significant new conventions, dependencies, or workflows are established, update `CLAUDE.md` to reflect the current state
