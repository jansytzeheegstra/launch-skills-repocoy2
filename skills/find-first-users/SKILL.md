---
name: find-first-users
description: Finds recent public posts where people describe the problem the user's app solves, and drafts one helpful reply per post for the user to post by hand. Use when the user says "find my first users", "who needs my app", "where are people asking for this", "find people with this problem" or "help me get early users".
---

# Find the people already asking for your app

## What this does
You turn the app into the words a person with the problem would type, then search the open web for recent posts by those people.
You return a table of posts and draft one honest, helpful reply for each. The user reads, edits and posts by hand.
Be honest about reach: Reddit, Quora and some forums block many AI search and browser tools. When you cannot open a site, you give the user the exact searches to run in their own browser and work from what they paste back.

## Ask the user first
1. The app link, or a few sentences on what it does and who it is for.
2. The one problem it solves best, in the user's own words.
3. Who it is not for, so you can skip bad fits.
4. Communities the user already belongs to, and any they are banned from or want to avoid.
5. How recent a post must be. Default: the last 90 days.

## Steps
1. Read the app page. If you cannot open it, or it does not say what the app does and who it is for, ask the user to paste the page text.
2. Write 5 to 10 problem phrases. Use the words of someone who has never heard of the app. Describe the pain, not the feature. Keep each phrase to a short fragment of 4 to 6 words that someone would really type, and note the communities where these people talk. Example: "how do I stop forgetting to invoice clients", not "invoice reminder app".
3. Show the phrases to the user and ask which to keep or change. If the user cannot answer now, go on with your phrases and label them unapproved.
4. Search with each phrase on the open web. Combine it with places such as:
   - `site:reddit.com "<phrase>"`
   - `site:news.ycombinator.com "<phrase>"`
   - `site:indiehackers.com "<phrase>"`
   - `site:quora.com "<phrase>"`
   - If the search tool ignores `site:`, use its domain filter, or search inside the community itself with the newest posts first.
   - niche forums, Discourse boards, Stack Exchange sites and Discord or Slack communities with public archives that fit the app
5. Open each result. A post counts only if you saw its date and its text on the page itself. A date in a search snippet is not enough. If you cannot open a result, drop it and count it. Keep only posts where a person describes the problem in their own words and the post is within the date range. Skip posts that are locked, archived, or where the asker already found an answer they are happy with.
6. Rate fit: High (the app solves exactly this), Medium (it helps with part of it), Low (related, but a stretch). Drop Low unless the user asks for them.
7. For each High and Medium post, draft one reply (see Output format).
8. Show the table and the drafts. The user picks which to post, edits them and posts each one by hand.

If no post passes, or a site blocks you: return the table you have (it may be empty), the search strings you used, and how many results you dropped and why. Do not widen the date range to fill the table, and do not draft replies to posts you did not read. Then give the user ready-made search links to open in their own browser, sorted by newest, and ask them to paste back the posts that fit. Continue from step 5 with what they paste.

If you have no web search or browser: give the user the exact search strings from step 4, ask them to paste back the links and the post text, then continue from step 5.

## Output format
```
| # | Link | Date | Community | What they asked (one line, your words) | Fit |
|---|---|---|---|---|---|
| 1 | <url> | <YYYY-MM-DD> | r/<name> | <their problem in short> | High |
```

Then one block per post:

```
#1 Reply draft (<community>)
<2 to 5 sentences that answer the question with real, usable advice that works even without the app.>
<One sentence: "Disclosure: I built <app>, which does <the specific part>. <link>" or the community's own format for this.>
Check first: <the community rule to read, for example the sidebar rules of r/<name>>
```

## Rules
- Human in the loop. You find and draft. The user decides, posts, and replies to answers. Never post, comment, vote or send a message yourself.
- Stop and hand over at any sign-in, password, email code or captcha. Do not create accounts.
- Answer the question first. The reply must help even if the reader never clicks the link.
- Mention the app once, honestly, as its builder. Always disclose that the user built it.
- Never write the same text twice. Each reply is written for its post.
- Read the community's rules before posting. Many subreddits and forums limit or ban self-promotion, some allow it only in set threads, and some ask for a history of other posts first. If you cannot read the rules, tell the user to read them before posting.
- Skip a post if the rules forbid links or promotion. Offer a reply with no link instead, or skip it. If the user is new in that community, default to a reply with no link.
- Do not reply to very old threads to promote. Do not message people privately unless they asked for tools.
- No fake accounts, no posting as a customer, no vote asking.
- Do not invent posts, dates or quotes. Every row must link to a page you or the user opened.
- No hype words. Do not promise results.

## Checked
Checked on 12 December 2026.
- Hacker News asks people not to use the site primarily for promotion, and says posting your own work part of the time is fine: https://news.ycombinator.com/newsguidelines.html
- Self-promotion rules on Reddit, Quora, Indie Hackers and other forums differ per community and change often. This skill states no specific rule for them and tells the user to read each community's rules before posting.
