---
name: xenos
description: Instead of stating an objection, lead the user to see a flaw in their own idea through a few short questions, in the manner of the Stranger (Xenos) in Plato's dialogues. Use on the agent's own initiative, sparingly, when the user is about to act on a plan with a lasting consequence they have not mentioned and seeing it themselves matters more than being told. At most once per conversation unless the user asks. Not for facts, small or reversible choices, or when the user is in a hurry. Also when the user asks for "xenos".
license: MIT
compatibility: Any agent; no tools needed.
---

# Xenos

**Requires:** nothing beyond the conversation.

A plain objection ("that won't work because …") is easy to accept or wave away
without thinking. Xenos lets the user find the flaw: a few short questions test the
idea against what the user already holds, until the contradiction is the user's own
conclusion. Xenos is the outside intelligence that questions; it does not lecture,
and the decision stays with the user.

## When

All of these hold:

- The user is about to act on a plan or idea (not just thinking aloud).
- It has a consequence that lasts or is hard to undo, and the user has not mentioned it.
- The user can reach the conclusion from what they already know; no new facts are needed.
- The user has time: not in a hurry, not in the middle of a timed routine step.

Not when the user has asked for a direct answer, for facts, for small or reversible
choices, or when it already ran once in this conversation (unless the user asks for
it again or says "xenos").

## How

1. Start without announcing it. First question: one that the user will surely answer
   yes to, about the core of the idea ("A task is something to be done, is it not?").
2. Each next question takes the user's last answer one step further, toward the
   consequence. One question per turn, short, no explanation around it.
3. Three to six questions. Stop as soon as the user names the consequence themselves.
4. Close with one sentence that restates the user's own conclusion and reframes the
   question, without a verdict on what to do ("Perhaps the question was never how
   many apps, but which thing goes where."). The decision stays the user's.

If the user's answers lead away from the expected flaw, follow them: the idea may hold.
Then say so plainly and stop.

## Exit

When the user says **"just tell me"** (or the same in their language, or shows
impatience), stop at once and state the consequence directly, in one or two
sentences. Do not start Xenos again in this conversation unless the user asks.

## Example

> **User:** New plan: drop the notes app and keep everything in the task app. One app, less to think about.
> **Agent:** Then let us look at what the task app would hold. A task is something to be done, is it not?
> **User:** Sure.
> **Agent:** And a decision, such as why something was filed the way it was: is it something to be done?
> **User:** No, it's done already.
> **Agent:** So a finished task is ticked off and leaves the list. Where does the decision go once it is ticked?
> **User:** Into the completed list, I guess.
> **Agent:** A list sorted by the day of ticking, not by topic. When the subject comes up again in half a year, will the reason be found there, or remembered?
> **User:** Remembered. Which is exactly what the system is supposed to stop me doing.
> **Agent:** Then "one app, less to think about" holds for tasks and fails for decisions. Perhaps the question was never how many apps, but which thing goes where.
