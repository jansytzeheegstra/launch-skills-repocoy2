---
name: indexnow
description: Tell Bing and other search engines about new and changed pages the same day with IndexNow. Use when the user says "IndexNow", "get Bing to index my pages", "submit my sitemap to Bing", "notify search engines when I publish", or wants new pages discovered faster.
---

# IndexNow

## What this does

Sets up IndexNow for the user's own site: a key, a key file, and a small submit script or deploy hook.
Submits the current sitemap URLs once, then only pages that really changed. It speeds up discovery. It does not promise ranking.

## Ask the user first

1. What is the site host, exactly (for example `www.example.com` or `example.com`)? Is this their own site?
2. Where is the sitemap? (Usually `/sitemap.xml`.)
3. What is the stack and host? (Static site, Next.js, Astro, Cloudflare Workers or Pages, Vercel, Netlify, WordPress, other.)
4. How do they deploy? (Git push with CI, a deploy command, a dashboard button.)
5. Do they have Bing Webmaster Tools set up for the site?

## Steps

1. **Generate a key.** 32 random hex characters is fine. The protocol allows 8 to 128 characters: `a-z`, `A-Z`, `0-9` and `-`. Example command: `openssl rand -hex 16` or `node -e "console.log(require('crypto').randomBytes(16).toString('hex'))"`.
2. **Add the key file.** Create `<key>.txt` in the folder served at the site root (often `public/`). The file contains only the key, UTF-8. Root is best: a key file in a subfolder only covers URLs under that folder.
3. **Ask the user to deploy**, then fetch `https://<host>/<key>.txt` and confirm it returns the key. If you cannot fetch, ask the user to open it and paste the result.
4. **Write the submit script** for their stack. It reads a list of URLs and sends one POST:

```bash
curl -s -o /dev/null -w "%{http_code}\n" -X POST "https://api.indexnow.org/indexnow" \
  -H "Content-Type: application/json; charset=utf-8" \
  -d '{"host":"www.example.com","key":"<key>","keyLocation":"https://www.example.com/<key>.txt","urlList":["https://www.example.com/","https://www.example.com/pricing"]}'
```

   A Node or Python version is fine too. Up to 10,000 URLs per request. Split larger lists.
5. **First submit.** Read the sitemap, keep only URLs on the user's host, show the count, and ask before sending. Send once.
6. **Ongoing hook.** Propose one of these and let the user choose:
   - A post-deploy step that submits only URLs whose `<lastmod>` changed since the last run (store the last run time in a small file or CI variable).
   - A command the user runs after publishing a page: `npm run indexnow -- <url>`.
   - A CMS plugin or the host's built-in IndexNow option, if one exists. Ask the user to check their host's settings.
7. **Verify in Bing Webmaster Tools.** The user signs in. Then: open the site, go to the IndexNow report (under the reports section), and check the submitted URLs show up. If the site is not verified there, the user adds it first.

## Output format

Show this after each submit:

| Field | Value |
|-------|-------|
| Host | www.example.com |
| Key file | https://www.example.com/abcd... .txt (200 OK) |
| URLs sent | 42 |
| Response | 200 |
| Meaning | Received. Not a promise to crawl or index. |

Response codes:

| Code | Meaning | What to do |
|------|---------|------------|
| 200 | Received | Nothing |
| 202 | Received, key check pending | Check again later in Bing Webmaster Tools |
| 400 | Bad format | Fix the JSON |
| 403 | Key not valid or key file not found | Check the key file URL and content |
| 422 | URLs not on this host, or key does not match | Remove other hosts, check http vs https |
| 429 | Too many requests | Stop. Wait at least 10 minutes. Send fewer, only changed URLs |

## Rules

- Only submit URLs on the user's own host, the one the key file lives on.
- Only submit when content really changed: added, updated or deleted. Never resubmit unchanged pages on a timer.
- No promises. IndexNow tells engines a page changed. Each engine decides if and when to crawl, index and rank it.
- Google does not take part. It is not on the IndexNow list of participating engines. For Google, the sitemap and Search Console still apply.
- Draft and propose. The user approves the first submit, approves any deploy hook, and deploys. Stop and ask at sign-ins, email codes, captchas, payments, and before anything is pushed or deployed.
- The key is not a secret in the usual sense (it is public in the key file), but do not reuse it as a password or API key for anything else.
- If you have no shell or web access, give the user the exact files and commands and ask them to paste the output.

## Note on AI search

Bing's index also feeds some AI products. Microsoft documents that Microsoft Copilot and Copilot Chat send search queries to Bing to ground answers in web data. Faster discovery in Bing can help those products see a new page sooner. This skill does not claim which other AI products use Bing, and does not promise any AI tool will mention the app.

## Checked

Outside facts used above, checked on 12 December 2026:

- Key rules (8 to 128 chars, a-z A-Z 0-9 and dash), key file `/{key}.txt` at root or `keyLocation`, POST to `/indexnow` with `host`, `key`, `keyLocation`, `urlList`, up to 10,000 URLs, response codes 200, 202, 400, 403, 422, 429. https://www.indexnow.org/documentation
- Participating engines listed: Bing, Yandex, Seznam, Naver, Yep, Internet Archive, Amazonbot. Google is not listed. https://www.indexnow.org/searchengines.json
- Submissions are shared with all IndexNow engines; do not resubmit unchanged URLs; no guarantee of indexing; wait at least 10 minutes after a 429. https://www.indexnow.org/faq
- Bing: submit only URLs that changed; IndexNow does not guarantee crawling or indexing; verify in Bing Webmaster Tools. https://www.bing.com/indexnow/getstarted
- Microsoft Copilot and Copilot Chat ground answers with queries sent to Bing. https://learn.microsoft.com/copilot/microsoft-365/manage-public-web-access
