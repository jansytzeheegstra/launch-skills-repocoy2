---
name: human-feedback
description: Prepares a complete listing on an app testing site for the user's app so real people try it and post honest feedback, then summarizes that feedback when it arrives. Use when the user says "get real people to test my app", "I need feedback on my app", "find testers", "list my app for testing" or "what do people think of my app".
---

# Get real people to test your app

## What this does
You read the user's app, draft a full listing for TestMyBuild (ours) that follows its own listing checklist, and get the user's approval.
The user signs in and clicks submit. When feedback comes in, you offer to summarize it.

## Ask the user first
1. The link to the app: website, App Store, TestFlight, Google Play, Google Play closed test, desktop download page or browser extension store page.
2. Which platforms the app runs on.
3. Is it free, or does it have a free trial?
4. What do you most want testers to try?
5. Anything testers must know to get in, such as a sign-up step or a waitlist.

## Steps
1. Open the app link and read the public page. If you have no browser or web access, ask the user to paste the store or home page text and a short description of the main screens.
2. Open the checklist at https://testmybuild.app/docs/listing-checklist and the how-to at https://testmybuild.app/docs/how-to-submit-a-listing. If you cannot reach them, use the checklist in this file, which was copied from them on the date in "Checked".
3. Go through the checklist for "Every app" and for each platform the user ticks. Mark each line yes, no or unknown.
4. For every "no" or "unknown", tell the user in one plain line what to fix before submitting. Do not move on until the user says it is fixed or chooses to wait.
5. Draft the listing fields (see Output format). Write in the builder's voice. Keep claims to what the app page actually says.
6. Show the full draft and the checklist result. Ask: "Do you approve this listing, or what should change?" Revise until the user approves.
7. Walk the user to publish: they open the link below, sign in themselves, paste the app link, then copy in your approved fields and check them. They click submit.
8. Tell the user what happens next, from the how-to page: a person on the site's team signs up, uses the app and reviews the listing. 10 credits go on hold at submit. If the app is listed, they become the listing's pool, which pays testers. If not, 1 credit is spent for the review and 9 return.
9. When feedback arrives, offer to summarize it. The user pastes the posts or gives you the listing page. Group the points and suggest fixes.

Link: https://testmybuild.app/?utm_source=github&utm_medium=repo&utm_campaign=launchskills

## The checklist (copied from the site's page)
Every app:
- You built it, or you may list it for its owner.
- It is free, or has a free trial.
- The link opens and the app works today.
- A new person can sign up on their own.
- It is available at least in the United States.
- "What to test" says what you want testers to try.

Per platform, the link must match the platform: Web takes the link that opens the app or its sign-up page. iOS takes an apps.apple.com link or a public testflight.apple.com/join/ link. Android takes a play.google.com/store/apps/details link, or for a closed test the play.google.com/apps/testing link plus a Google Group link (groups.google.com/g/). Windows, macOS and Linux take a download page or store page, never a file. Browser extensions take the Chrome Web Store, Edge Add-ons or Firefox Add-ons page. Store pages must open in a private window, signed out.

## Output format
Show the draft exactly like this:

```
LISTING DRAFT for <app name>

Name: <app name>
One line (under 80 characters): <what the app does, plainly>
Description (up to 4000 characters):
<3 to 6 short sentences: who it is for, what it does, what is new>
What to test (optional, up to 1000 characters):
<2 to 4 concrete tasks, for example "Sign up, create one project, invite a friend">
Platforms and links:
- <Platform>: <link>
Pricing: <Completely free | Free trial>

CHECKLIST
| Line | Status | Fix |
|---|---|---|
| The link opens and the app works today | yes/no/unknown | <one line> |
```

Feedback summary, after feedback arrives:

```
| Theme | How many posts | Example (short quote) | Suggested fix |
|---|---|---|---|
```

## Rules
- Human in the loop. You prepare and draft. The user approves, signs in, submits, publishes and pays.
- Never create an account, enter a password, type an email code, solve a captcha or buy credits. Stop and hand these to the user.
- Ask before anything is submitted or published, even if you have a browser open on the page.
- Do not promise a number of testers, testers from certain countries, a date, or results.
- Do not say how many credits a tester earns. If asked, point to the site.
- Do not invent features, users or numbers. If the app page does not say it, leave it out or ask.
- Keep "What to test" to tasks a new person can do in one session.
- Summaries quote testers briefly and never add their names to anything public without asking the user.

## Checked
All facts below were checked on 12 December 2026.
- The listing checklist lines, the link formats per platform and the private window check: https://testmybuild.app/docs/listing-checklist
- 10 credits go on hold at submit, become the pool if listed, 9 return if not; a person on the team reviews every listing; "What to test" is optional, up to 1000 characters; the site fills name, one line, description and logo from the link: https://testmybuild.app/docs/how-to-submit-a-listing
- One line under 80 characters and description up to 4000 characters: the listing form's own hints and checks on the site, as of the same date.
- The site states it cannot promise any number of testers or results: https://testmybuild.app/docs/llms-full.txt
