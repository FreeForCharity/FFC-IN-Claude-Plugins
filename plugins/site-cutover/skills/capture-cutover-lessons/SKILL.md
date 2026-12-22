---
name: capture-cutover-lessons
description: Runs a short review after a website move, DNS change or host shutdown and turns what went wrong into a changed step, check or template, so the same thing is not missed again. Use this after any cutover or migration, when someone says "we keep missing things", "let's do a retro", "write down what we learned", "why did this happen again?", or wants to start a lessons log or improve their runbook or skills.
---

# Capture cutover lessons

Writing a lesson down does not stop it happening again. A step in the list that people really follow does,
and a check that refuses to continue does it best. So the output of this skill is a **changed step**, not a
longer document.

Do it after **every** move, before the next one starts, even when nothing went wrong. It takes a few
minutes for one site. Left to the end of a project, half of it is forgotten.

## 1. Collect

Look at what really happened, not only at what people remember: the messages, the change history, the
failed runs, and what was fixed in the days after. For each item write one line:

> **What happened**, what it cost, and how it was found.

Ask four questions:

1. What did someone have to fix by hand?
2. What did a person find that a check had passed?
3. Where did the work wait, and on whom?
4. What was nearly missed?

## 2. Compare with what you already have

Search your existing log and checklists **before** you add anything.

- **New:** add it, and change the step that would have caught it.
- **Already there:** this is the important case. The words did not work, so don't add more words. Say where
  it was written, why it was not seen, and move it one level up this ladder:

| Level | Form | How well it holds |
|---|---|---|
| 1 | A note in a log or a chat | People read it once |
| 2 | A step in the checklist used at that moment | Good, if there is only one checklist |
| 3 | A fix in the template or tool | The fault can't be made again on new sites |
| 4 | A check that stops the work | Best for anything that takes a site down |

- **Fixed in a template?** Sites made before the fix still have the fault. List them and fix them too.

## 3. Write it so that it can be used

One row per lesson, in this form:

| Rule | What happened | Where it is enforced | Seen |
|---|---|---|---|
| The instruction, as something to do | One or two sentences, with a link to the evidence | The checklist step, template or check, by name, or "nowhere yet" | Dates, one per time |

- A lesson with no evidence is a rumour. Link the change, the run or the message.
- "Nowhere yet" is an honest answer and a task. Give it an owner.
- Leave out passwords, account numbers, server addresses and people's names. Write about the step, not the
  person.
- Keep **one** log and **one** checklist. Private lists are how the same fault gets through twice.

## 4. Close the loop

1. Update the checklist, runbook or skill in the same sitting. If changes need approval, prepare the change
   and say what it is waiting for.
2. Remove or correct old advice that the new lesson contradicts. Two rules that disagree are worse than
   none.
3. Read the changed step as someone who was not there. Could they follow it?
4. Tell the owner in a few lines: what was new, **what was missed again**, and what now prevents it.

If your organization shares its checklists with others, note for each lesson whether it is only yours (your
tools, your vendors, your approvals) or would help anyone, and add the general ones to the shared version in
words that hold without your context.
