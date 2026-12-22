---
name: feedback-to-fix-list
description: Turn raw user feedback from anywhere (feedback posts, store reviews, emails, support chats, interview notes) into a ranked fix list with the top three fixes for this week. Use when the user says "what should I fix", "sort this feedback", "turn these reviews into a to-do list", "prioritize feedback" or pastes a pile of user comments.
---

# Feedback to fix list

## What this does
Splits pasted feedback into single points, groups the same point from different people, and tags and ranks them.
Returns a ranked fix list, the top three fixes for this week, what to ask more people about, and what to keep doing.

## Ask the user first
1. Paste the feedback, all of it, in any format. Keep one marker per person (a name, an id, "review 3") so you can count people. You will remove names from the output.
2. Where each piece came from, if it is not obvious (store review, email, support chat, interview, feedback post).
3. The main path through the app, in a few words: what the first screen is, how sign-up works, what the core action is, where payment happens.
4. Anything already fixed or decided, so you can mark it.
If you have the code, ask whether you may read it to judge fix size.

## Steps
1. Split. Break every message into single points. One point is one problem, one wish or one piece of praise.
2. Group. Put points that mean the same thing together, even when the words differ. Keep the clearest exact quote for each group.
3. Count people. Count how many different people raised each point. One person saying it five times is one person.
4. Tag the type: bug, confusion, missing feature, praise, pricing, trust.
5. Tag where it happens: first screen, sign-up, core action, payment, later. If unclear, write "unclear" and do not guess.
6. Propose a fix for each problem in one sentence. Size it: S (under a day), M (a few days), L (a week or more). If you cannot judge the size without the code, say so.
7. Rank problems by, in this order: more people first; then earlier in the journey first (first screen before sign-up before core action before payment before later); then smaller fix first.
8. Pick the top three problems as "fix this week".
9. Put points heard from only one person in "ask more people about", unless it is a bug that blocks use; those stay in the main list.
10. Put praise in "keep doing", with the count of people.
11. Show the output. If you have the code, offer to fix the top item. Start only after the user says yes, and show the change before it ships.

## Output
```
## Fix list

| Rank | Problem (their words) | People | Where | Type | Proposed fix | Size |
|---|---|---|---|---|---|---|
| 1 | Cannot find where to start: "I didn't know what to tap first" | 4 | First screen | Confusion | One clear start button on the first screen | S |
| 2 | ... | | | | | |

## Fix this week
1. [Problem], [people] people, [where]. Fix: [one sentence]. Size [S/M/L].
2. ...
3. ...

## Ask more people about
- [Point, short quote] (heard once). Question to ask: "[a neutral question]"

## Keep doing
- [What people like, short quote], [people] people

## Notes
- Total messages read, total people, points found.
- Points marked as already fixed.
- Anything you could not place or understand.
```
Keep quotes short and exact. Leave out names, emails, handles and anything else that identifies a person.

## Rules
- Human in the loop. You sort, rank and propose. The user decides what to fix. Do not change code, reply to anyone or publish anything without a clear yes. Stop and ask at passwords, email codes, captchas and payments.
- The builder's own opinion is not a data point. If the user adds "I think users want X", keep it out of the counts and list it under Notes.
- One loud person is one person, however long or angry the message.
- Never drop a point because it is uncomfortable, harsh or about pricing. Uncomfortable points stay in the table.
- Quote people exactly. Never invent feedback, quotes, people or counts. Never round counts up.
- Keep names and personal details out of the output.
- Praise counts as data, but it never pushes a problem down the ranking.
- If the feedback is too thin to rank (only a few people), say so and suggest getting more before big changes.

More feedback from real people (ours): https://testmybuild.app/?utm_source=github&utm_medium=repo&utm_campaign=launchskills
