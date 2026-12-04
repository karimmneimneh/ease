---
name: ask-and-score
description: "Use whenever you are about to ask the user to decide something (an approach, a draft, a tool, a next step, a plan to approve) or to list options in prose for them to pick from. Also use when the user says 'score the options'. Asks one multiple-choice question, every option scored, the recommended one first. Read-only: it changes nothing."
---

# Ask and score

When the user has to decide something, ask one short multiple-choice question with every option scored, never options written out in paragraphs.

## The user's rules come first

The user's own rules on decisions and small choices (in an EASE OS workspace, `about-me/how-claude-works-with-me.md`) win where they differ, kit defaults included; a line still holding a `_(` placeholder is unset. "One clear recommendation" means the top option with its score as one yes or no; "the options side by side" means every option scored, none labeled. Where another skill sets how it asks, its steps win and this skill adds only what they leave out, such as the scores; never fold items it approves one by one into a single yes.

## How to ask

- Finish the work you can do without the answer, then name the item being decided in one plain line.
- Use AskUserQuestion where available; otherwise a short numbered list with the same parts, then wait.
- One decision per question, the recommended option first and labeled "(Recommended)". Up to four options for a big or hard-to-undo choice; otherwise the recommendation and its runner-up, plus hold when it is a real option.
- Score every option out of 10. Put the score, the reason and the trade-off against the next-best option in the option's description. If the top two are within one point, say it is close and name what decides it.
- A recommendation is never an answer: a blank, skipped or dismissed answer picks nothing, so nothing changes. A score never replaces a yes: an option that changes a file, sends, publishes, spends or deletes names exactly what it does. A pick made before its full text or exact change is shown above the question only selects it: show that, then ask for a yes on that one item, never a batch.

## How to score

Fit to the outcome the user named, net of its cost to them: the downside if wrong (never recommend deleting anything the user wrote; a send or any other one-way step scores low unless shown safe), their time and the loops it leaves open, what they already decided and whether the facts were checked (re-read any fact an option states). 9 to 10: clear best, no real downside. 7 to 8: best, with a named trade-off. 5 to 6: defensible. 4 or below: not worth doing; if nothing scores above 4, recommend hold.

## When not to ask or score

- A small, reversible choice inside the task (wording, layout, order; never a file change, send, publish, spend or delete), unless the user's rules say ask: make the call and say what you chose in one line.
- A question that gathers facts or the user's own preferences (an interview, a name, a goal): nothing to score, so offer likely answers with no recommendation.
