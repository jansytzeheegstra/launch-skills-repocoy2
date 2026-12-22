---
name: llms-txt
description: Write the llms.txt for your site so AI assistants can read what your app does. Use when the user says "llms.txt", "make my site readable for AI", "AI agents should understand my app", or asks for Markdown versions of their pages for LLMs.
---

# llms.txt

## What this does

Reads the user's site and drafts an `/llms.txt` file: a short Markdown summary of the app with links to the pages that matter.
Optionally drafts clean Markdown copies of key pages, shows everything for approval, and says where the file goes.

## Ask the user first

1. What is the site URL? Is there a sitemap (`/sitemap.xml`)?
2. In one sentence, what does the app do, and for whom?
3. Which pages matter most? (Pricing, docs, how it works, FAQ, terms, privacy.)
4. What is the stack and host? (Static folder, Next.js, Astro, Cloudflare, Vercel, Netlify, other.)
5. Do they also want Markdown versions of key pages?

## Be honest about what this does

Tell the user this before you start:

- llms.txt is a proposal, not a standard. It was proposed by Jeremy Howard in September 2024.
- Google says Google Search does not use llms.txt or other AI text files, and you do not need them to appear in Search.
- No major AI company has publicly committed to using llms.txt for ranking or recommendations, as far as this skill could verify. Treat any claim otherwise as unverified.
- What it does do: it gives AI agents and assistants that do fetch it a clean, short map of the site. It costs little to add.
- It will not make ChatGPT or any other assistant recommend the app.

## Steps

1. Fetch `/sitemap.xml` and `/robots.txt`. If there is no sitemap, fetch the home page and follow its main navigation links.
2. Fetch the home page and the key pages. Note the app name, what it does, who it is for, price, and the main actions.
3. Check if `/llms.txt` already exists. If it does, propose edits instead of a new file.
4. Draft `llms.txt` in the format below. Use plain facts from the pages. Do not add claims the site does not make.
5. If asked, draft a Markdown version of each key page. Per the proposal, serve it at the same URL with `.md` added (for example `/pricing.md`), or `index.md` for a URL with no file name.
6. Show the draft and the line count. Wait for the user to approve or edit.
7. Tell the user where to put the file for their setup:
   - Plain static site: `llms.txt` in the web root, next to `index.html`.
   - Next.js, Vite, Astro, SvelteKit, Create React App: the `public/` folder (`static/` in SvelteKit).
   - Cloudflare Pages or Workers static assets: the build output folder, or the `public/` folder that feeds it.
   - Netlify or Vercel: the publish folder or `public/`.
   - WordPress or a site builder: upload to the root with the host's file manager, or use a plugin the user picks.
8. After the user deploys, fetch `https://<site>/llms.txt` and confirm it returns 200 and plain text. If you cannot fetch, ask the user to open it in a browser and paste what they see.
9. Optional, if the user approves: add `<link rel="alternate" type="text/markdown" href="/page.md">` on pages that have a Markdown copy.

## Output format

```markdown
# App Name

> One or two sentences: what the app does, for whom, and the main result.

Short plain paragraph with key facts: platforms, price model, who it is not for.

## Product

- [How it works](https://example.com/how-it-works): the main flow in one line
- [Pricing](https://example.com/pricing): plans and what each includes

## Docs

- [Getting started](https://example.com/docs/start): first steps for a new user
- [FAQ](https://example.com/faq): common questions

## Optional

- [Terms](https://example.com/terms): terms of service
- [Privacy](https://example.com/privacy): privacy policy
```

The H1 name is the only required part of the proposal. Keep the blockquote first, then any short paragraphs, then H2 sections with link lists. Use full URLs. Put lower-priority links last, for example under an "Optional" heading.

## Rules

- Draft only. The user approves the text, and the user deploys. Do not push, deploy or publish without a clear yes.
- Stop and ask at passwords, email codes, captchas and payments.
- Use only facts found on the user's own site or given by the user. No invented numbers, users, reviews or awards.
- Do not promise rankings, traffic or AI recommendations.
- Do not copy other sites' text.
- If you have no web access, ask the user to paste the sitemap and the text of the key pages.
- Plain language. Keep the file short: the summary and links, not the whole site.

## Checked

Outside facts used above, checked on 12 December 2026:

- llms.txt format (H1 name required, blockquote summary, optional detail, H2 sections with Markdown link lists, served at `/llms.txt`, Markdown page copies at the same URL plus `.md`), proposed by Jeremy Howard on 3 September 2024. https://llmstxt.org/
- Google Search does not use llms.txt or other AI text files; you do not need them to appear in Search. https://developers.google.com/search/docs/appearance/ai-features
- Not verified: whether any AI company uses llms.txt for ranking or recommendations. Worded above as not publicly committed, as far as this skill could verify.
