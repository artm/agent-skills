# agent-skills

Skills for AI coding agents (Claude Code, Codex, claude.ai and others that read the
[Agent Skills](https://agentskills.io) format). They are written in English but follow
the user's language, and they assume no particular knowledge base: each setup says
what the shared terms mean for it.

## Skills

| Skill | Use when | Requires |
| --- | --- | --- |
| [`one-by-one`](skills/one-by-one/SKILL.md) | A big topic with many interrelated decisions: decide them with the user one at a time, log each one immediately, then plan. Say "serialise" or "one by one". | T3 Code for the rendered progress bar (a text bar elsewhere) |

## Install

Clone the repository, then link each skill where your tool looks for skills:

- **Claude Code:** `ln -s "$PWD/skills/one-by-one" ~/.claude/skills/one-by-one`
  (or into a repository's `.claude/skills/` for that project only).
- **Codex:** `ln -s "$PWD/skills/one-by-one" ~/.agents/skills/one-by-one`
  (or into a repository's `.agents/skills/`).
- **claude.ai:** zip the skill folder (`cd skills && zip -r one-by-one.zip one-by-one`)
  and upload it under Settings → Capabilities → Skills.

`git pull` updates the linked skills; claude.ai needs a new upload.

## Setup: what the terms mean for you

Skills use a few neutral terms. Define them once in your `AGENTS.md` (Claude Code
reads it when `CLAUDE.md` contains `@AGENTS.md`), in a section the skills read first:

| Term | Meaning |
| --- | --- |
| knowledge base | where documentation and decisions are kept |
| page | one document in it |
| decision log | the page a skill writes decisions to |
| link | how pages refer to each other |
| user's language | the language to talk and write in |

Example for a repository that keeps Markdown docs:

```markdown
## Agent skills setup

- Knowledge base: the `docs/` folder of this repository.
- Page: a Markdown file; decision logs go in `docs/decisions/`, named `<topic> decisions.md`.
- Link: relative Markdown links.
- User's language: follow the user; docs in English.
```

Example for a wiki:

```markdown
## Agent skills setup

- Knowledge base: the team's wiki space (through the wiki connector).
- Page: a wiki page; a decision log is a child page of the project page.
- Link: wiki page links.
- User's language: follow the user; pages in the team's language.
```

When a term is missing, a skill asks once and suggests the line to add.

## Conventions

- **Language:** skills are written in English but talk in the user's language and
  write in the knowledge base's language. Any short yes counts as approval; no skill
  asks for a specific word.
- **Dependencies are visible:** anything a skill needs beyond reading and writing
  files (a host such as T3 Code, a connector, a CLI tool) is named in three places:
  the `compatibility` field of its `SKILL.md` frontmatter, a `Requires:` line at the
  top of its text (with what happens without it), and the Requires column above.
- **No personal data:** no names, addresses, paths of a particular machine, or
  details of anyone's life or employer. Examples are generic.

## Licence

[MIT](LICENSE)
