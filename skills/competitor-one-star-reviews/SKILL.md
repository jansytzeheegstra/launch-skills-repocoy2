---
name: competitor-one-star-reviews
description: Reads the public 1-star and 2-star reviews of 2 to 5 competitor apps, groups the complaints into themes, and tells the user what to say in their listing and what to build next. Use when the user says "read my competitors' reviews", "what do people hate about <app>", "what should I build next", "find gaps in competitor apps" or "1-star reviews".
---

# Read your competitors' 1-star reviews and tell you what to build

## What this does
You read what unhappy users of competing apps say in public low-star reviews and group it into themes with counts and short quotes.
You then show which needs the user's app already meets, which to build next, and three short pitches for those unhappy users.

## Ask the user first
1. The user's app: link, or a few sentences on what it does.
2. 2 to 5 competitor apps, with links to their store or review pages if known.
3. Which review sources matter: App Store, Google Play, Chrome Web Store, G2, Trustpilot, Product Hunt, or others.
4. How far back to read. Default: the last 12 months.
5. Features the user has planned already, so you can mark them.

## Steps
1. Read the user's app page so you know what it does today. If you cannot open it, ask the user to paste it.
2. For each competitor, find its public review pages on the sources the user picked.
3. Read the 1-star and 2-star reviews, newest first, within the date range. Aim for about 20 to 50 per competitor if that many exist. Record the source link and date of each one you use.
4. If a page will not load, needs a sign-in, or hides reviews behind a script, do not try to get around it. Tell the user which page failed and ask them to paste the reviews, with the link and date.
5. Ignore reviews that are only about one bug fixed since, billing disputes about a single person's account, or are off topic. Note how many you skipped.
6. Group complaints into themes. A theme is one unmet need in plain words, for example "loses data when offline". Count how many reviews mention it, per competitor.
7. For each theme, pick one or two short quotes, under 15 words each, with the source link.
8. Compare the top themes to the user's app. Mark each as: Already solves, Partly solves, Not yet.
9. Write the output below. Show it to the user and ask what to change.

If you have no browser or web access: list for the user the review pages to open and ask them to paste 20 or more low-star reviews per competitor, with links and dates.

## Output format
Themes:
```
| Theme (unmet need) | <Competitor A> | <Competitor B> | Total | Example quote (under 15 words) | Source |
|---|---|---|---|---|---|
| <need> | 7 | 3 | 10 | "<short quote>" | <link> |
```

Reviews read: <number> across <sources>. Skipped: <number>, because <reason>. Date range: <from> to <to>.

Top 5 unmet needs:
```
| # | Need | Total mentions | Your app | What to do |
|---|---|---|---|---|
| 1 | <need> | <n> | Already solves | Say it in your listing: "<one line>" |
| 2 | <need> | <n> | Not yet | Build next: <smallest version that meets it> |
```

Say this in your listing: <the needs the app already meets, one line each, in plain words>.

Build next: <the needs it does not meet yet, in order of mentions, with the smallest useful version of each>.

Three one-line pitches for those unhappy users:
```
1. <names the pain, then what the app does about it>
2. <...>
3. <...>
```

## Rules
- Human in the loop. You read and draft. The user decides what to build, what to say, and where to post it.
- Never contact, reply to, or message a reviewer. Never post a review.
- Do not sign in, create accounts, solve captchas or pay to see reviews. Stop and ask the user.
- Quotes stay under 15 words, are copied exactly, and carry the source link. No reviewer names.
- Counts come only from reviews you or the user actually read. Do not estimate totals for a whole store.
- Say clearly when a sample is small, for example fewer than 10 reviews for a competitor.
- Pitches must be true for the user's app today. No claims about competitors that the reviews do not show, and no attacks by name.
- No hype words and no promises of results.

## Checked
Checked on 12 December 2026.
- This skill states no outside facts. Review pages, their content and what each site allows to be read change often, so the agent reads them live each time and records the link and date of every review it uses.
