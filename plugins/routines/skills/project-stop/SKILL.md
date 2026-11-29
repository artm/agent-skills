---
name: project-stop
description: When the user stops work on a project while steps remain, end with a short report - where the next steps are written, when the user will be reminded of them, and how to start the next step alone. Use when the user says they are done for now ("done for now", "stop", "pause"; in Russian «на сегодня всё», «пока всё», «стоп», «пауза»; in Dutch "klaar voor nu", "stop", "pauze"; or the same in another language), or agrees when asked whether to stop here. Not for "what's next", which continues the project. The user decides when work stops, not the agent.
license: MIT
compatibility: Any agent. Reminders are checked in whatever task manager or routines the project uses.
---

# Project stop

A **project** is any piece of work that goes on beyond the current session: a plan,
a walk-through, a change with follow-ups.

The user decides when work on it stops. At a natural point (a walk-through or plan
is finished, a step is done) the agent may ask whether to stop here; it never stops
on its own. When the user stops and steps remain, they should be able to let go of
the work. The final report says three things:

- **Where** the next steps are written: the pages and tasks, as links.
- **When** the user will be reminded: a dated reminder in their task manager, a
  routine that looks at the project (say what it does; a review that only lets the
  user pick a focus is not a reminder of this step), or plainly that nothing will
  remind them, with an offer to add a reminder. Check that the reminder actually
  exists before naming it.
- **How to start** the next step alone: which project, thread or page to open and
  what to say.

Keep it short: three labelled lines, not a summary of the work. A project with
nothing left needs no report.
