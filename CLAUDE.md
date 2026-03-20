# CLAUDE.md

## Repository Overview

This is a **GitHub profile repository** (`pablo906/pablo906`). GitHub treats a repository with the same name as the account as special — its `README.md` is displayed directly on the user's GitHub profile page (https://github.com/pablo906).

## Repository Structure

```
pablo906/
└── README.md    # GitHub profile page content (Markdown)
```

There is no build system, test suite, CI/CD pipeline, or source code. This repository contains only Markdown documentation.

## Purpose

The sole purpose of this repository is to maintain the content shown on the GitHub profile page. Changes to `README.md` on the default branch (`main`/`master`) are immediately reflected on the public profile.

## Development Workflow

### Making Changes

1. Edit `README.md` directly — it's the only file that matters
2. Commit with a descriptive message
3. Push to the default branch (`main` or `master`) for changes to appear on the profile

```bash
git add README.md
git commit -m "Update profile README"
git push origin main
```

### Branch Strategy

- Default branch (`main`/`master`): content shown on the public profile
- Feature branches: use for drafting changes before merging

## README.md Conventions

- Written in standard GitHub-flavored Markdown (GFM)
- Supports HTML for advanced formatting (badges, alignment, etc.)
- Emoji shortcodes (`:rocket:`) and Unicode emoji are both supported
- GitHub renders the file with full GFM support including tables, task lists, and syntax-highlighted code blocks

## Common Profile README Elements

- **Badges**: Use shields.io or similar services for technology/stats badges
- **GitHub Stats**: GitHub README stats widgets (e.g., `github-readme-stats`) via `<img>` tags
- **Links**: Standard Markdown links `[text](url)` for social/project links
- **Sections**: Bio, current projects, tech stack, contact info, contribution stats

## Key Constraints

- Only `README.md` on the default branch is rendered as the profile page
- No scripts, build steps, or dependencies to manage
- Keep the file focused — it renders in a constrained width column on GitHub
