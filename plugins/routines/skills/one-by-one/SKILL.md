---
name: one-by-one
description: Work through a big, complex topic (a review's findings, a design space, a migration, a messy backlog) with the user one decision at a time, logging every decision as it is made, then turn the decisions into a dependency-ordered plan. Use when there are many interrelated choices the user wants to understand and decide personally, or when the user asks to "serialise" or "serialize" a task or project, to go "one by one", "walk through" it or "decide together", or makes the same request in another language. Not for data serialization (JSON, bytes, objects).
license: MIT
compatibility: The rendered progress bar needs T3 Code (its html_render tool). Elsewhere a text bar is shown instead. Everything else works in any agent that can read and write the knowledge base.
---

# One by one

**Requires:** T3 Code for the rendered progress bar (`html_render`); without it, a text
bar. A question dialog (for example Claude Code's question tool) is used when the host has one.

The user stays the decision-maker; the agent serialises a large structure into
small, well-prepared decisions, so nothing has to be held in the head. Nothing is
implemented during the walk-through.

## 0. Setup and language

- Read the project's `AGENTS.md` (or `CLAUDE.md`) first, in particular its
  **`## Agent skills setup`** section. It says what the terms below mean here.
  If a term you need is missing, ask once, use the answer, and suggest the line
  to add to that section.

  | Term | Meaning |
  | --- | --- |
  | knowledge base | where the project keeps its documentation and decisions |
  | page | one document in the knowledge base |
  | decision log | the page this skill writes decisions to |
  | link | how pages refer to each other there |
  | user's language | the language to talk and write in |

- Talk in the user's language, and write the decision log in the knowledge
  base's language. Any short yes counts as approval; never ask for a specific
  word or remind the user how to approve. The user's own notes and words stay in the language they were written in.

## 1. Set up the log

- Name the source material (e.g. a review page) and create a decision log next
  to it in the knowledge base (a page named like "`<topic>` decisions", in the
  knowledge base's language). Put a **Progress** section at the top (phase,
  decided, next, remaining) so a new session can resume from the log.
- Do not change code while walking through. Small doc or config changes happen
  only when the user approves them explicitly.

## 2. Triage

- List every item, numbered: a one-line description, an honest severity, and
  which items it relates to or depends on.
- Suggest merges and an order, then stop. The user reorders, merges or skips.
- Record the agreed order (the **Agenda**) in the log. Group it in sections if
  that helps (e.g. structure before bugs); new items found later are added there.
- If the user wants to go slower, take fewer items now and park the rest in a
  **Backlog** section of the log.

## 3. One item at a time

For each item, in the agreed order:

1. **Say where we are:** topic, item, what is already decided.
2. **Re-check against the code and data.** Say plainly when the source
   overstated something, was wrong, missed something, or it is already fixed.
   Use counts and structure, never private content.
3. **Explain the problem** with references (files, functions, pages).
4. **Explain why it matters:** concrete consequences, not generic warnings.
5. **Lay out the realistic options** with trade-offs, always including "write it
   ourselves" where a dependency is involved (and the project's dependency
   policy, if it has one).
6. **Recommend one** and say why, so that a short yes is a complete answer.
   Point out where the user might reasonably differ.
7. **Ask only questions whose answer changes the next step**, then stop and wait.

Ask the decision with the host's question dialog when there is one: the
recommended option first with "(Recommended)" in its label, up to three
alternatives, and the free-text answer for anything else. Without one, the same
as a numbered list in plain chat.

Possible decisions: do it (as proposed or modified), defer, drop, needs
investigation. Accept the user's reframing: if they reject your options, explain
the remaining ones in more depth instead of defending.

### Progress bar

Show where the user is in the Agenda, between what was just done and what comes
next: first a one-line "done" message, then the bar, then the next item.

- **In T3 Code:** render the bar with `html_render` (snippet and colours in
  [references/progress-bar.md](references/progress-bar.md)), and send the "done"
  line before it so it appears above the bar. A question dialog then carries no
  bar of its own.
- **Elsewhere:** a text bar at the start of the item, e.g. `▓▓▓░░░░░░░ 3/10`.

## 4. Log every decision immediately

The walk-through must survive being dropped at any moment (time, distraction,
boredom) and resumed later from the log. Right after each decision, add an entry
to the log, never in batches:

- item and title, status (decided / deferred / dropped / needs investigation)
- the decision and any modifications the user asked for
- reasoning, including what the user's questions and context contributed
- re-check findings, dated
- follow-ups and open questions; items it absorbs; dependencies

Update the Progress section in the same edit. If you assumed a default the user
did not answer, log it as an assumption they may change. When the user states a
preference or principle along the way, record it in their words.

Before writing a page that others (people, other agents, an editor) may also
change, re-read it and add to it rather than rewriting it.

Move on only when the user says so. Keep replies short: one line confirming what
was logged, then the next item.

## 5. Plan

When every item is decided, write the plan (in the log or on its own page, as
the knowledge base prefers):

- group accepted items into steps by what blocks what
- for each step: items covered, scope, prerequisites, risks, how to verify it is
  done, rough size (S about one session, M two to four, L five to ten)
- a recommended order with reasoning, what can run in parallel (a Mermaid graph
  helps if the knowledge base renders it), and items intentionally not scheduled

Then fine-tune the plan with the user before any implementation starts.

## 6. Close the phase

When a phase ends (the walk-through, the plan, or a step of work with follow-ups),
the final report says three things, so the user can let go of it:

- **Where** the next steps are written: the pages and tasks, as links.
- **When** the user will be reminded: a dated reminder in their task manager, a
  routine that looks at the project (say what it does; a review that only lets the
  user pick a focus is not a reminder of this step), or plainly that nothing will
  remind them, with an offer to add a reminder. Check the reminder actually exists
  before naming it.
- **How to start** the next step alone: which project, thread or page to open and
  what to say.
