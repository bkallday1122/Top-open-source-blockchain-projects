# Contributing to Top Open Source Blockchain Projects

Thanks for helping improve this ranked blockchain project list. This repository
is a curated Markdown table, so contributions should keep the data accurate,
neutral, and easy to review.

## Setup

1. Fork the repository and clone your fork.
2. Create a branch for your change:

   ```bash
   git checkout -b docs/update-project-list
   ```

3. Edit `README.md`.
4. Preview the Markdown table locally before opening a pull request.

No package install or build step is required for normal documentation updates.

## What to Contribute

Good contributions include:

- Open-source blockchain projects with public GitHub repositories.
- Corrections for stale repository names, descriptions, languages, or star
  counts.
- Removed or updated entries for projects that moved, archived, or became
  unavailable.
- Small wording fixes that make the table more accurate or easier to scan.

Avoid adding:

- Promotional copy, referral links, or sponsored placement.
- Closed-source projects or projects without a public repository.
- Duplicate entries for the same project or organization.
- Links that do not resolve or only point to placeholder pages.

## Entry Style

Use the existing table format:

```markdown
| [Project Name](https://github.com/owner/repo) | 1.2k | Language | Short description. |
```

Keep descriptions factual and short. Prefer the repository's own description
when it is clear, and avoid ranking claims that are not reflected by the table
data.

## Validation

Before opening a pull request, run:

```bash
git diff --check
```

Also manually verify that changed links open successfully and that the Markdown
table still renders correctly. When updating star counts, mention when you
checked them because counts change over time.

## Pull Request Guidelines

When opening a pull request:

- Explain what changed and why.
- List any project links you added, removed, or updated.
- Note how you checked the Markdown table and links.
- Keep unrelated formatting changes out of the same PR.

Small, focused pull requests are easier to review and merge.
