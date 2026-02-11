# github-docs-style

A Claude skill that encodes GitHub's complete documentation contributing guidelines from [docs.github.com/en/contributing](https://docs.github.com/en/contributing).

## What's Included

- `SKILL.md` — Core style rules, content type selection, article structure, and review checklist (308 lines)
- `references/` — 42 markdown files downloaded from GitHub Docs API, organized by section:
  - `writing/` (19 files) — Best practices, markdown/liquid syntax, YAML frontmatter, screenshots, etc.
  - `style/` (13 files) — Style guide, content model, content types (conceptual, procedural, quickstart, tutorial, etc.)
  - `collaborating/` (6 files) — Contributing workflow, git usage, content linter, labels
  - `environment/` (4 files) — Codespace, local setup, troubleshooting

## Installation

Copy the entire directory to your Claude skills folder:

```bash
cp -r . ~/.claude/skills/github-docs-style
```

## Usage

Once installed, the skill triggers automatically when you ask Claude to write, review, or edit documentation following GitHub's standards.

## Updating References

The reference docs were fetched from GitHub's API (`https://docs.github.com/api/article/body?pathname=...`). To refresh them, re-run the download process or manually fetch updated pages.

## License

The reference content is sourced from [GitHub Docs](https://github.com/github/docs), which is licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/).
