# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working on this repository.

## Project Overview

**Repository:** `legal1`
**Description:** Temas legales Peru — a repository focused on Peruvian legal topics.
**Language:** Spanish (primary), English (documentation)
**Status:** Early-stage / skeleton repository. No application code exists yet.

## Current Repository State

As of the initial commit, this repository contains only:

- `README.md` — minimal project description
- `CLAUDE.md` — this file

There is no source code, framework, build system, tests, or configuration beyond Git. All structural decisions (language, framework, architecture) are yet to be made.

## Repository Structure

```
legal1/
├── README.md       # Project title and brief description
└── CLAUDE.md       # AI assistant guidance (this file)
```

## Git Workflow

### Branches

| Branch | Purpose |
|--------|---------|
| `master` | Stable, production-ready code |
| `claude/<session-id>` | AI-assisted feature/task branches |

### Conventions

- **Branch naming:** `claude/<task-id>` for AI-assisted work; `feature/<name>` or `fix/<name>` for human work.
- **Commit messages:** Use imperative mood in English or Spanish, be descriptive. Example: `Add contract review module` or `Agrega módulo de revisión de contratos`.
- **Always push to your designated feature branch**, never directly to `master` without a pull request review.
- When creating a PR, target `master` and include a clear summary of changes.

### Git Push Protocol

```bash
git push -u origin <branch-name>
```

- If push fails due to network error, retry up to 4 times with exponential backoff: 2s → 4s → 8s → 16s.
- Branch names for AI sessions must start with `claude/` and end with the matching session ID.

## Development Guidelines

### When Adding Code

Since no stack has been chosen yet, follow these general guidelines once a technology is selected:

1. **Document the tech stack** in this file and in `README.md` before writing significant code.
2. **Add a `.gitignore`** appropriate for the chosen language/framework before committing build artifacts or dependencies.
3. **Include a setup section** in `README.md` with installation and run instructions.
4. **Write tests** alongside new functionality; do not leave code untested.
5. **Use environment variables** for any secrets, API keys, or environment-specific config; never hard-code them.

### Code Quality

- Keep functions small and single-purpose.
- Comment non-obvious logic, especially domain-specific legal rules or Peruvian law references.
- Validate all user input at system boundaries.
- Avoid over-engineering; build the minimum needed for the current requirement.

### Legal Domain Conventions

- Reference specific Peruvian laws, decrees, or articles using their official identifiers (e.g., `Ley N° 29571`, `D.Leg. 1071`).
- Use Spanish legal terminology accurately; include brief explanations in code comments where terms may be ambiguous.
- Be precise about dates — Peruvian legal deadlines and statutes of limitations are often strictly time-bound.

## Environment Setup

No environment setup is required at this time. Update this section when dependencies or configuration are introduced.

## Testing

No tests exist yet. When tests are added, document here:

- How to run the test suite
- Any required test environment setup
- Coverage expectations

## Frequently Needed Commands

Update this section as the project grows. Example structure:

```bash
# Install dependencies
# <command here>

# Run the application
# <command here>

# Run tests
# <command here>

# Build for production
# <command here>
```

## Notes for AI Assistants

- **Do not create files speculatively.** Only add files that are directly needed for a task.
- **Read before editing.** Always read existing files before modifying them.
- **Minimal changes.** Make only the changes requested or clearly necessary; avoid refactoring unrelated code.
- **No secrets in code.** Never commit API keys, passwords, or sensitive data.
- **Confirm before destructive actions.** Before deleting files, force-pushing, or resetting branches, confirm with the user.
- **Update this file** when significant structural decisions are made (new framework, new directory structure, new conventions).
