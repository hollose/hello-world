# CLAUDE.md

This file provides guidance for AI assistants working in this repository.

## Repository Overview

**hello-world** is a minimal repository created for exploring GitHub. It currently contains a single `README.md` file.

- **Primary branch**: `master`
- **Remote**: `origin` (GitHub)

## Repository Structure

```
hello-world/
└── README.md   # Project description
```

## Development Workflows

### Branching

- Feature branches follow the pattern `claude/<description>-<id>` for AI-driven work
- Human-driven work can use any descriptive branch name
- Always branch off `master` for new work

### Making Changes

```bash
# Create and switch to a new branch
git checkout -b <branch-name>

# Stage and commit changes
git add <files>
git commit -m "Short imperative description of change"

# Push to remote
git push -u origin <branch-name>
```

### Commit Messages

- Use the imperative mood: "Add feature" not "Added feature"
- Keep the subject line under 72 characters
- Describe *what* and *why*, not *how*

## Key Conventions

- Keep the `README.md` up to date as the project grows
- No build system, test framework, or language has been established yet — update this file when they are added
- This `CLAUDE.md` should be updated whenever significant structure or workflow changes are made to the project
