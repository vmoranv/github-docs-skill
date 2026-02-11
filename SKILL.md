---
name: github-docs-style
description: >
  GitHub documentation style guide, content model, and contributing guidelines.
  Use when writing, reviewing, or editing documentation that follows GitHub's
  documentation standards. Triggers for: (1) Writing new GitHub-style documentation,
  (2) Reviewing docs for GitHub style compliance, (3) Choosing content types
  for documentation articles, (4) Formatting docs with GitHub's Markdown and
  Liquid conventions, (5) Contributing to the GitHub Docs repository,
  (6) Any task involving docs.github.com content standards.
---

# GitHub Docs Style Guide

This skill encodes GitHub's complete documentation standards from
[docs.github.com/en/contributing](https://docs.github.com/en/contributing),
covering style guide, content model, writing guidelines, and collaboration workflows.

## How to Use This Skill

The Core Style Principles below are always in context. For deeper guidance, you MUST
read the specific reference files listed in each workflow. Use the Read tool to load them.

### Workflow: Writing New Documentation

1. Determine the content type using the Content Type Selection table below
2. Read the matching content type spec: `references/style/{type}.md`
3. Read `references/style/article-contents.md` for article structure
4. Read `references/writing/best-practices.md` for writing guidelines
5. If the doc includes code examples, also read `references/writing/annotating-code.md`
6. If writing for a translated audience, also read `references/writing/translation.md`

### Workflow: Reviewing Documentation

1. Apply the Review Checklist below against the document
2. Read `references/style/style-guide.md` for the complete rule set with examples
3. For any flagged content type issues, read the relevant `references/style/{type}.md`

### Workflow: Formatting and Metadata

- Markdown/Liquid syntax questions → Read `references/writing/markdown-liquid.md`
- YAML frontmatter questions → Read `references/writing/yaml-frontmatter.md`
- Screenshot guidelines → Read `references/writing/screenshots.md`
- Diagram guidelines → Read `references/writing/diagrams.md`
- Tool switcher usage → Read `references/writing/tool-switchers.md`
- Versioning across products → Read `references/writing/versioning.md`

### Workflow: Contributing to GitHub Docs Repo

1. Read `references/collaborating/about-contributing.md`
2. Read `references/collaborating/using-git.md` for git workflow
3. Read `references/collaborating/content-linter.md` for linter rules before committing

## Core Style Principles

These are the essential rules. For the complete guide, read `references/style/style-guide.md`.

### Voice and Tone

- Use second person ("you") to address the reader directly
- Use active voice: "You can configure..." not "It can be configured..."
- Use present tense where possible
- Be clear and direct; avoid jargon, idioms, and wordplay
- Use plain language: common, everyday words over complex alternatives

### Sentence Structure

- Keep sentences short — one idea per sentence
- Begin each sentence/paragraph with the most important information
- Use the "inverted pyramid": conclusion first, then details
- Avoid complex sentences with multiple clauses

### Headings

- Use sentence case: "Changing a commit message" not "Changing A Commit Message"
- Start with H2 (never H1 in body); don't skip levels (H2 → H3 → H4)
- Must have text between a header and subheader
- Each header at the same level on a page must be unique
- Task-based for procedures (gerund): "Configuring notifications"
- Noun-based for conceptual/referential: "About notifications"

### Titles

- Article titles: max 80 characters (60 preferred), `shortTitle` max 30 characters
- Category titles: max 67 characters, `shortTitle` max 26 characters
- Map topic titles: max 63 characters, `shortTitle` max 29 characters
- Write title and intro together; use intro to develop the title's ideas

### Intro

- Articles: 1-2 sentences; map topics and categories: 1 sentence
- High-level summary that develops the title with more detail
- Use synonyms of title words; avoid repeating the title
- Include keywords for searchability
- Don't include permissions in the intro

### Links

- Use descriptive link text that makes sense out of context
- Never use "click here", "this link", or bare URLs
- Format: `[Descriptive text](/en/path/to/article)`
- For external links: `[Title](URL) in External Resource Name`

### Code

- Use inline backticks for short command/file references: `git status`
- Use fenced code blocks with language identifier for multi-line code
- Keep code lines to ~60 characters to avoid horizontal scrolling
- Use ALL CAPS for placeholders: `git checkout -b BRANCH-NAME`
- Don't use command prompts (`$`) before commands
- Comment out output in examples: `# output text`

### UI Elements

- Bold UI labels: Click **Save**
- Match the exact label text from the UI
- Use: "select", "click", "choose" (not "hit", "press" for UI)

### Lists

- Use parallel structure (all items start with same part of speech)
- Max 2 levels of nesting
- Numbered lists for sequential steps; bulleted for non-sequential items
- Don't add commas or semicolons to ends of list items

### Product Names

- Always capitalize correctly: GitHub, GitHub Actions, GitHub Copilot
- Use full product names on first reference, then can abbreviate
- GHEC = GitHub Enterprise Cloud, GHES = GitHub Enterprise Server

### Inclusive Language

- Use "they/them" for singular third-person pronouns
- Avoid gendered language
- Use "allowlist/denylist" not "whitelist/blacklist"
- Use "primary/default" not "master" (except for `main` branch references)

### Accessibility

- Every image must have alt text (40-150 characters)
- Alt text starts with type: "Screenshot of..." or "Diagram that shows..."
- Don't start alt text with "Image..." (screen readers say this automatically)
- End alt text with punctuation
- Use descriptive link text (not "click here")
- Maintain semantic heading hierarchy

### Alerts

Five types, use sparingly (max one per section, never consecutive):

```markdown
> [!NOTE]
> Additional context users may need.

> [!TIP]
> Recommendations or best practices.

> [!IMPORTANT]
> Key information for achieving their goal.

> [!WARNING]
> Potential risks before starting a task.

> [!CAUTION]
> Dangerous or destructive actions.
```

## Content Type Selection

| Content Type | Use When | Title Pattern | Reference |
|---|---|---|---|
| Conceptual | Explaining what something is and why | "About [feature]" | `style/conceptual.md` |
| Procedural | Step-by-step task instructions | "Verb-ing [task]" | `style/procedural.md` |
| Quickstart | Getting started with minimal explanation | "Quickstart for [feature]" | `style/quickstart.md` |
| Tutorial | Learning through end-to-end project | "Building/Creating [project]" | `style/tutorial.md` |
| Referential | Looking up specific information | "[Feature] reference" | `style/referential.md` |
| Troubleshooting | Diagnosing and fixing problems | "Troubleshooting [feature]" | `style/troubleshooting.md` |
| Release notes | Announcing product changes | "[Product] release notes" | `style/release-notes.md` |

Decision flowchart:
- Reader trying to DO something? → Procedural (Quickstart if first-time, Tutorial if learning)
- Reader trying to UNDERSTAND something? → Conceptual
- Reader trying to LOOK UP something? → Referential
- Reader trying to FIX something? → Troubleshooting

For combining types in one article, read `references/style/combining-types.md`.

## Article Structure

Standard order of elements in every article:

1. **Title** — task-based for procedures, noun-based for conceptual/referential
2. **Intro** — 1-2 sentences, no heading, explains what and why
3. **Permissions statement** — role required (if applicable), before procedures
4. **Product callout** — if feature is limited to specific products
5. **Tool switcher** — if content varies by tool (CLI, Desktop, Web)
6. **Prerequisites** — what readers need before starting (immediately before steps)
7. **Body content** — organized by task or concept, not by UI layout
8. **Next steps** — logical next actions (if applicable)
9. **Further reading** — bulleted list of related articles not already linked

Content order within sections (broadest to most specific):
1. Conceptual → 2. Referential → 3. Enable → 4. Use → 5. Manage → 6. Disable → 7. Delete → 8. Troubleshoot

For full article structure details, read `references/style/article-contents.md`.

## Writing for Translation

- Simple sentence structures (subject-verb-object)
- Avoid idioms, metaphors, culturally specific references
- Keep sentences under 25 words
- Use consistent terminology throughout
- Use complete sentences, not fragments
- Avoid humor or wordplay

Full guide: `references/writing/translation.md`

## Review Checklist

### Style

- [ ] Second person ("you") used consistently
- [ ] Active voice throughout
- [ ] Present tense where possible
- [ ] Sentence case for all headings
- [ ] No unnecessary jargon or unexpanded acronyms
- [ ] Product names capitalized correctly (GitHub, not github)
- [ ] Plain language, concise sentences
- [ ] Bold for UI elements only

### Structure

- [ ] Correct content type applied and consistent
- [ ] Title follows conventions for its content type and length limits
- [ ] Intro present, concise (1-2 sentences), no heading
- [ ] Prerequisites listed before procedures
- [ ] Logical heading hierarchy (H2 → H3 → H4, no skips)
- [ ] Text between every header and subheader
- [ ] Content ordered: conceptual → referential → procedural → troubleshooting

### Accessibility

- [ ] All images have descriptive alt text (40-150 chars)
- [ ] Alt text starts with "Screenshot of..." or "Diagram that shows..."
- [ ] Link text is descriptive (no "click here" or bare URLs)
- [ ] Code blocks specify language identifier
- [ ] Tables have header rows

### Formatting

- [ ] Markdown follows GitHub Docs conventions
- [ ] YAML frontmatter is valid and complete
- [ ] Alerts used sparingly (max one per section)
- [ ] Code placeholders in ALL CAPS
- [ ] No command prompts (`$`) in code blocks
- [ ] Lists use parallel structure
- [ ] No animated GIFs

## Reference Files

All reference files are in the `references/` directory relative to this skill.
When a workflow step says "Read `references/style/style-guide.md`", use the Read tool
to load that file into context before proceeding.

### Style and Content Model (`references/style/`)

| File | Load When |
|------|-----------|
| `style-guide.md` | Reviewing any doc; need complete style rules with examples |
| `about-content-model.md` | Planning doc organization or content hierarchy |
| `article-contents.md` | Structuring a new article (element order, titles, intros) |
| `topics.md` | Choosing topic tags for articles |
| `conceptual.md` | Writing or reviewing "About..." conceptual articles |
| `procedural.md` | Writing or reviewing how-to/step-by-step guides |
| `quickstart.md` | Writing or reviewing getting-started guides |
| `tutorial.md` | Writing or reviewing end-to-end learning tutorials |
| `referential.md` | Writing or reviewing reference/lookup documentation |
| `troubleshooting.md` | Writing or reviewing troubleshooting guides |
| `release-notes.md` | Writing or reviewing release notes |
| `combining-types.md` | Mixing multiple content types in one article |

### Writing Guidelines (`references/writing/`)

| File | Load When |
|------|-----------|
| `best-practices.md` | Starting any writing task |
| `philosophy.md` | Understanding GitHub's documentation approach |
| `fundamentals.md` | Onboarding new contributors |
| `content-design-principles.md` | Planning content strategy |
| `markdown-liquid.md` | Formatting with Markdown or Liquid syntax |
| `yaml-frontmatter.md` | Setting up article metadata |
| `translation.md` | Writing content for international audiences |
| `search.md` | Optimizing content for search/SEO |
| `versioning.md` | Writing multi-version documentation |
| `videos.md` | Adding video content to docs |
| `reusable-content.md` | Creating shared/reusable content blocks |
| `screenshots.md` | Adding screenshots to docs |
| `diagrams.md` | Adding diagrams to docs |
| `tool-switchers.md` | Creating tool-specific content variants |
| `redirects.md` | Handling URL changes |
| `changing-titles.md` | Renaming articles safely |
| `annotating-code.md` | Adding code annotations |
| `templates.md` | Starting a new article from a template |

### Collaborating (`references/collaborating/`)

| File | Load When |
|------|-----------|
| `about-contributing.md` | First-time contributor to GitHub Docs |
| `using-git.md` | Making changes via git |
| `todocs-placeholder.md` | Leaving TODOCS notes in content |
| `content-linter.md` | Validating content before commit |
| `label-reference.md` | Triaging issues/PRs with labels |

### Environment Setup (`references/environment/`)

| File | Load When |
|------|-----------|
| `codespace.md` | Setting up cloud dev environment |
| `local-environment.md` | Setting up local dev environment |
| `troubleshooting-env.md` | Fixing environment setup issues |
