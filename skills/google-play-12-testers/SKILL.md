---
name: google-play-12-testers
description: Gets a new personal Google Play developer account through the closed test that Google asks for before production access, with real testers, a 14-day tracker and draft answers for the production application. Use when the user says "12 testers", "14 days closed test", "Google Play won't let me publish", "apply for production access" or "I need testers for Google Play".
---

# Get through Google Play's 12 testers rule

## What this does
You check whether Google's testing rule applies to the user, set out the closed test steps, and write the tester invite and opt-in steps.
You keep a 14-day tracker and draft answers for the production access application. The user does every step in Play Console.

## Ask the user first
1. Is the Play developer account personal or organization? If unsure, they can check the account details in Play Console.
2. When was the account created?
3. Does the Play Console Dashboard show a closed test step and an "Apply for production" step?
4. Is the app already in a closed test? If yes, how many testers are opted in today, and since when?
5. Who can the user ask to test: friends, family, coworkers, communities they are part of?

## Steps
1. Verify the rule. Open Google's page (see Checked) and read it again, since Google changes it. Tell the user the date you read it. If you cannot open it, ask the user to paste the page text.
2. Decide if it applies. Google's page names personal accounts created after 13 November 2023. It does not cover organization accounts. If the account is older or an organization, tell the user the Dashboard shows what Google asks of this account, and follow that.
3. Give the closed test steps, in this order, from Google's help page:
   1. In Play Console, select the app and go to Test and release, Testing, Closed testing.
   2. Click Manage track, then the Testers tab.
   3. Add testers as an email list or as a Google Group. A Google Group is easier to share.
   4. Add a feedback URL or email address.
   5. Copy the shareable opt-in link. Click Save changes.
   6. Create a release, then roll it out. The opt-in link works only once the app is published to the track.
4. If the user picks a Google Group: create it at groups.google.com, set who can join to "Anyone can join" and who can search to "Anyone on the web". Open the group link in a private window with another Google account and check that a Join group button shows. Work or school accounts may not offer "Anyone can join"; a personal Gmail account can.
5. Write the invite text (see Output format). Adapt it for each channel.
6. Start the tracker on the day the 12th tester opts in. Testers must stay opted in for 14 days in a row. A tester who opts out before 14 days does not count. Aim for a few more than 12 so one drop does not reset the count.
7. Each few days, the user counts opted-in testers in Play Console and gives you the number. Update the tracker.
8. When 12 or more testers have been opted in for 14 days in a row and are still opted in, draft the application answers. The user applies from the Dashboard with Apply for production.

## Where to find testers
- People you know: friends, family, coworkers, other builders. Ask them to use the app, not just install it.
- Communities where your users are, and communities of other Android builders who test each other's apps. Read each community's rules first.
- Social media accounts you already have.
- TestMyBuild (ours): you can list a closed test with its test link and Google Group link; it does not officially offer closed testing and does not promise any number of testers. https://testmybuild.app/?utm_source=github&utm_medium=repo&utm_campaign=launchskills

## Output format
Invite text:
```
Hi <name>, I built <app>, an Android app that <does what>. Google asks new developers
to run a closed test with real people for 14 days before the app can go public.
Would you try it and stay in the test for 14 days?
1. With the Google account on your Android phone, join the group: <group link>
2. Open this link and tap to become a tester: <opt-in link>
3. Install the app from Google Play and use it for a few minutes: <what to try>
4. Please stay opted in until <date>. Tell me what was confusing or broken.
```

Tracker:
```
| Day | Date | Opted in (Play Console count) | Joined | Left | Feedback received | Notes |
|---|---|---|---|---|---|---|
| 1 | <date> | 12 | 12 | 0 | 0 | 12th tester opted in |
| ... | | | | | | |
| 14 | <date> | | | | | Apply if 12 or more still opted in |
```

Application answers (draft from the user's real notes only):
```
About your closed test: how easy testers were to find, whether they used all features,
whether use matched how you expect people to use it, a summary of feedback and how you collected it.
About your app: who it is for, what value it gives, an honest first-year install estimate.
About production readiness: what you changed after the test, and how you decided it is ready.
```

## Rules
- Human in the loop. You draft. The user signs in to Play Console, sets up the test, invites people, applies and pays.
- Stop at passwords, email codes, captchas, payments, and before anything is sent or published.
- No fake testers, no extra accounts of your own, no paid tester farms, no swapping installs without using the app. Google asks about real use.
- Write application answers only from what really happened. Do not invent feedback or numbers.
- Do not promise approval. Google decides; its page says review usually takes seven days or less but can take longer.
- Count testers in Play Console, not in any outside tool.

## Checked
Checked on 12 December 2026.
- Personal accounts created after 13 November 2023 must run a closed test with at least 12 testers opted in continuously for at least 14 days before applying for production; the 14 days must be in a row; testers must be opted in when applying; the application has three parts (closed test, app, production readiness); apply from the Dashboard; review usually takes seven days or less; suggested places to find testers: https://support.google.com/googleplay/android-developer/answer/14151465
- Closed test setup steps and menu names, and that the opt-in link shows once the app is published: https://support.google.com/googleplay/android-developer/answer/9845334
- Google Group settings, private window check, work account limit, and that our site accepts closed test listings with no tester promise: https://testmybuild.app/docs/google-play-closed-testing
