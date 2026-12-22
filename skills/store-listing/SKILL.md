---
name: store-listing
description: Write your App Store and Google Play listing, with title, subtitle or short description, keywords, full description, screenshot text and what's new, each checked against the store limit. Use when the user says "write my store listing", "App Store description", "Play Store listing", "ASO", "app subtitle", or "keyword field".
---

# Store listing

## What this does

Drafts every text field of an App Store and Google Play listing from the app, its audience and three competitors.
Checks each field against the store's limit, prints the character count, and gives two title and subtitle variants to test.

## Ask the user first

1. Which stores: App Store, Google Play, or both?
2. What does the app do, in one sentence? What result does the user get?
3. Who is it for? Be specific (for example "freelance designers who invoice monthly").
4. Three competitor apps, with store links if possible.
5. What can the app prove? (Real features, real numbers, awards.) Anything not on this list stays out of the copy.
6. What changed in this version, for the what's-new note?
7. Languages and countries to target (default: US English).

## Steps

1. **Read the competitors.** Fetch each competitor's store page. Note their title, subtitle or short description, the first three lines of the description, and the first screenshots' text. If you cannot fetch, ask the user to paste them.
2. **Find the words.** List the words the audience would type to find this kind of app. Mark which ones competitors use and which they miss. Do not use competitor brand names.
3. **Write the fields** in the order below. Each field does one job:
   - Title: app name plus the main use, if it fits naturally.
   - Subtitle (App Store) or short description (Google Play): the result the user gets.
   - Keyword field (App Store only): comma-separated, no spaces after commas (spaces use up the limit), and no need to repeat words already in the title or subtitle. Explain why each word is there.
   - Full description: open with the result the user gets in the first two lines. Then how it works, then key features as a short list, then who it is for. Use the main words where they read naturally, never as a list of keywords. Write it for people.
   - Promotional text (App Store): a short current message. It can change without a new build.
   - Screenshot text for the first three screenshots: result first, not features. One short line each.
   - What's new: plain, specific changes in this version.
4. **Write two variants** of the title and the subtitle or short description, with a different angle each (for example result vs. audience). How to test: on Google Play, store listing experiments in Play Console run A/B tests on graphics and localized text. On the App Store, product page optimization tests icons, screenshots and previews, not the name or subtitle. There, change one field with a new version and compare product page conversion before and after.
5. **Count.** Count every field. App Store keywords are limited in bytes, so count bytes there. Mark any field over its limit and fix it before showing.
6. **Show the draft** in the format below and wait for edits. The user pastes it into App Store Connect or Play Console and submits.

## Output format

| Field | Store | Text | Count / Limit |
|-------|-------|------|---------------|
| Name | App Store | ... | 24 / 30 |
| Subtitle | App Store | ... | 29 / 30 |
| Keywords | App Store | word,word,word | 96 / 100 bytes |
| Promotional text | App Store | ... | 140 / 170 |
| Description | App Store | (below) | 1,850 / 4,000 |
| Title | Google Play | ... | 27 / 30 |
| Short description | Google Play | ... | 78 / 80 |
| Full description | Google Play | (below) | 2,300 / 4,000 |
| What's new | Both | ... | 210 / 4,000 (App Store) |

Then: the full descriptions, the keyword reasoning (word, why, which competitor misses it), the three screenshot lines, and a variants table:

| Variant | Title | Subtitle / short description | Angle |
|---------|-------|------------------------------|-------|
| A | ... | ... | Result |
| B | ... | ... | Audience |

## Rules

- No keyword stuffing. Do not repeat words to game search. Both stores forbid it.
- No competitor brand names, trademarks or popular app names in the title, subtitle or keyword field (App Store Review Guideline 2.3.7; Google Play metadata policy).
- No claims the app cannot prove: no "best", "number 1", "top", rankings, awards or user counts unless the user gives the source. No unattributed testimonials on Google Play.
- No prices or promotions in the App Store name, subtitle or screenshots, and none in Google Play title, icon or developer name.
- Google Play title: no emoji, no ALL CAPS unless it is the brand, no repeated special characters.
- Draft only. The user signs in, pastes, submits for review and publishes. Stop and ask at passwords, email codes, captchas, payments, and before anything is changed or submitted in a store console.
- If you have no web access, ask the user to paste the competitor listings.
- Plain words. No hype. No invented numbers or results.

## Checked

Outside facts used above, checked on 12 December 2026:

- App Store name 30 characters (at least 2), subtitle 30 characters. https://developer.apple.com/help/app-store-connect/reference/app-information
- App Store promotional text 170 characters, description 4,000 characters, keywords 100 bytes, what's new 4,000 characters. https://developer.apple.com/help/app-store-connect/reference/platform-version-information
- App Store Review Guideline 2.3.7: no trademarked terms, popular app names, pricing or irrelevant phrases in metadata; names limited to 30 characters; subtitles must not reference other apps or make unverifiable claims; prices not in name, subtitle, screenshots or previews. https://developer.apple.com/app-store/review/guidelines/
- Google Play app name 30 characters, short description 80, full description 4,000; repetitive or irrelevant keywords can lead to suspension. https://support.google.com/googleplay/android-developer/answer/9859152
- Apple product page optimization tests icons, screenshots and app previews against the original page. https://developer.apple.com/app-store/product-page-optimization/
- Google Play store listing experiments run A/B tests on graphics and localized text. https://support.google.com/googleplay/android-developer/answer/12053285
- Google Play metadata policy: no emoji, ALL CAPS or repeated special characters in the title; no ranking, price or promotion in title, icon or developer name; no unattributed testimonials; no repetitive or unrelated keywords. https://support.google.com/googleplay/android-developer/answer/9898842
