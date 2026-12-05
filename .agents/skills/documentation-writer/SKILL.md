---
name: documentation-writer
description: Write, edit, or review a repository's documentation, including docs pages, README and AGENTS.md prose, and documentation updates that accompany code changes. Applies the shared rules for page ownership, one source of truth, plain prose, scannable structure, and checks. Use whenever documentation is written, changed, or reviewed.
metadata:
  source: github.com/airohq/agent-skills
---

# Documentation

Rules in the repository's `AGENTS.md` take precedence over this skill.

## Choose the page

Find the documentation before writing: `README.md`, `AGENTS.md`, and the pages
under `docs/`. When the repository builds a docs site, the `navigation` in its
config (such as `docmd.config.json`) is the published structure. Find pages
with `rg --files docs` and `rg -n 'topic' docs`. Read the matching page and
its neighbors before editing.

Work out who reads each page, and for which task, from the existing pages.
Choose the page from the reader's task:

| Page | Purpose |
| --- | --- |
| `README.md` | Orientation: what this is, a quick start, the layout. Links to the docs and repeats nothing from them. |
| `docs/` | One page per reader task or concept. Explanation, steps, and reference stay on separate pages. |
| `AGENTS.md` | Working rules for agents and contributors. Short, because it is loaded into every session. |

Infer the audience, scope, and structure from the request and the existing
pages. Ask only when missing information changes the work.

## Keep one source of truth

- The repository is the truth; docs describe it. Verify every changed claim,
  command, and path against the code, tests, and configuration. Update the
  docs in the same change that alters behavior.
- Put each fact on the page that owns it and link there from other pages.
  **Repetition across pages is a defect.**
- Why a setting or a piece of code is the way it is belongs in a comment next
  to it. Docs explain what the reader needs to do and know.
- Do not document upstream tools beyond what this repository does with them.
  Link to their docs instead.
- Mark what isn't implemented yet as such, and remove the note when it ships.
- Keep instructions for coding agents in `AGENTS.md` and skills, not in
  `docs/`.

## Write the prose

Use short sentences, common words, and one idea per sentence. Terms the
reader already knows need no explanation; explain the repository's own terms
when first used.

**Keep it short.** Write what the reader needs to act, and link to the page
that explains more. If a sentence can go without the reader missing anything,
cut it.

State facts plainly. Remove rhetorical flourishes, clever asides, repetition,
and sentences that add emphasis without information.

- Name the subject: "`make generate` rewrites the CRDs", rather than "that is
  where it happens".
- Name things as the reader sees them: commands, flags, fields, labels.
- Spell an abbreviation out at its first use on the page, with the short form
  in parentheses. After that, the short form alone is fine.
- Say what a thing is. Avoid defining it through what it is not or what is
  absent.
- State a claim directly. Avoid the aphoristic reversal ("it is X, and it is
  not Y"); replace the twist with the plain fact it carries.
- Improve a page by rephrasing what is there, not by adding beside it. A new
  point goes into the sentence or paragraph that owns its subject; add a new
  paragraph or section only as the last option.
- Open a paragraph with its point stated as fact. Never stage a question or a
  wrong answer to knock down.
- Remove qualifiers that only hedge. If removing a qualifier makes a claim
  false, rewrite the claim precisely.
- Open with the first fact. Never announce a page's completeness, importance,
  or shape ("this page covers", "the rest of this page").
- In reference pages, every sentence supplies a fact someone came to look up.
- Prefer a command over a description of a command. One code block with the
  command and a short comment beats a paragraph explaining it.
- Show a working example before explaining its fields.
- Avoid dashes as punctuation. Use commas, parentheses, or a second sentence.
  Hyphens in words such as `built-in` are fine. Use colons sparingly.

## Structure for scanning

Write for two reading modes, scanning and deep reading. Follow the inverted
pyramid: show the essential information first, then let the reader go deeper
when they need it. Apply it at every level, the page, each section, and each
paragraph.

Open every page with exactly one paragraph between the title and the first
H2: one or two sentences summarizing the whole page.

Open each H2 section with a short subject label suitable for navigation. The
first sentence below it states the main point of the whole section.

Inside body text, **bold is the scan point**. Bold conclusions, decisions,
warnings, and key takeaways, and keep each to a phrase or one short sentence.
Bold that only adds emphasis is noise.

When reviewing, read only the page lead, the headings, the section leads, and
the bold text. Together they should tell the page's main story.

Prefer a table to a list of parallel items, and a list to a paragraph of
parallel items. Keep procedures as numbered steps, each ending in something
the reader can check.

## Explain with visuals

Use a diagram when it makes a relationship, sequence, or dependency easier to
understand than prose alone. Give each diagram one clear point. Use Mermaid
code blocks unless the repository already draws its diagrams another way.
Don't set colors in a diagram, so it follows the light and dark themes.

## Format and check

Match the existing pages: line wrapping, heading levels, front matter, and
spelling. Link to other pages by their source file, relative to the page, such
as `../install.md#requirements`.

Before finishing:

- Review changed claims against their sources, check page ownership, and
  remove duplicated explanations.
- Run the documentation checks the repository defines. Look in `AGENTS.md`,
  the `Makefile`, `.pre-commit-config.yaml`, and `package.json` for
  markdownlint, link checks, generated docs, or a site build.
- When the repository builds a docs site, validate it, and preview changes to
  layout or navigation. For a docmd site, use the `docmd-skills` skill when
  it is installed; the rules here take precedence over the generic defaults in
  `docmd-writer`.

Report any checks that could not run.

## Improving this skill

This is an installed copy of a shared skill, and local edits are overwritten
on the next update. When you learn something that would improve it, do not
edit this file. Open a pull request against `skills/documentation-writer/` in
the repository named in `metadata.source`, and say what you learned and in
which repository. If you cannot open one, tell the user what should change.
A rule that applies to one repository only belongs in that repository's
`AGENTS.md`.
