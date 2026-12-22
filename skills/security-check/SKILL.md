---
name: security-check
description: Check your app for leaked keys and open doors before you launch. Use when the user says "security check", "is my app safe to launch", "did I leak any keys", "check my Supabase or Firebase rules", or asks for a pre-launch security pass on their own project.
---

# Security check

## What this does

Runs a read-only first pass over the user's own project (and live site, if given) for leaked secrets and open doors.
Reports what it found in one table, then proposes fixes one at a time for the user to approve.

## Ask the user first

1. Where is the project folder? Is it a git repo?
2. What is the live URL, if the app is deployed?
3. What is the stack: framework, host, database (Supabase, Firebase, Postgres, other), auth provider?
4. Confirm: "This is your own app, and you are allowed to test it." Do not continue without a yes.

Tell the user up front: this is a first pass, not a professional security audit or penetration test.

## Steps

Work in this order. Read only. Change nothing until the user approves a fix.

1. **Secrets in the code.** Search the project for key patterns: `sk_live_`, `sk_test_`, `AKIA`, `ghp_`, `xox`, `AIza`, `-----BEGIN`, `service_role`, `secret`, `password=`, `api_key`, long base64 or hex strings in config. Search source and config files first, and skip `node_modules`, logs and lockfiles. Look for real values, not variable names. Check that `.env`, `.dev.vars` and similar files are in `.gitignore`. Then check where the secrets really live (the host dashboard, `wrangler secret list`, CI secrets) and that none sit in plain config such as `vars` in `wrangler.toml` or `wrangler.jsonc`.
2. **Secrets in git history.** Run `git log --all --full-history -- "*.env*"` and `git log --all --oneline -S "<pattern>"` for each pattern. Count the hits. Open a hit only to confirm it, and show only the first 4 characters. A key that was ever committed is leaked, even if a later commit removed it.
3. **Secrets in the client bundle.** Look for server keys in front-end code and in public env vars (`NEXT_PUBLIC_`, `VITE_`, `REACT_APP_`, `EXPO_PUBLIC_`). Anything with these prefixes ships to the browser.
4. **Secrets on the live site.** If no URL was given, write "skipped: no URL". If one was given, fetch the home page, list its script URLs, fetch each JS file and search it for the same patterns. If you cannot fetch, ask the user to open DevTools, Sources tab, and search the loaded JS for `sk_`, `secret` and `service_role`.
5. **Database rules.**
   - Supabase: every table in an exposed schema (usually `public`) needs row level security on, with policies. Ask the user to run `select tablename, rowsecurity from pg_tables where schemaname = 'public';` if you cannot. The secret or `service_role` key must never be in the browser.
   - Firebase: look for `allow read, write: if true;`, `".read": true`, or a catch-all storage rule `match /{allPaths=**}` with open access.
   - Cloudflare D1, R2 and KV: check that nothing is reachable without an auth check in the Worker, and that R2 buckets have no public access or public custom domain unless that is meant.
   - Storage buckets: list any bucket marked public and ask if each one is meant to be public.
6. **Auth on every API route.** List every server route or function. For each, note if it checks the session and if it checks that the user owns the record it reads or writes.
7. **Admin routes.** Find `/admin`, `/dashboard`, internal tools. Check they need an admin role on the server, not just a hidden link.
8. **CORS.** Flag `Access-Control-Allow-Origin: *` on routes that use cookies or tokens.
9. **Debug endpoints and source maps.** Look for `/debug`, `/test`, `/api/seed`, verbose error pages, and `.map` files served in production.
10. **Rate limits.** Check sign-up, login, admin key login, sign-in callbacks, password reset and any email or SMS sending route for a rate limit or captcha.
11. **Dependencies.** This step and step 12 make network requests. If you may not use the network, ask the user to run them. Run `npm audit` (or `pnpm audit`, `yarn npm audit`, `pip-audit`, `bundle audit`). If you have no shell, ask the user to run it and paste the summary. Never run `npm audit fix --force` without approval: it can install major versions that break the app.
12. **Security headers.** Fetch the live URL headers (`curl -sI <url>`). Note if these are missing: `Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options`, `X-Frame-Options` or `frame-ancestors`, `Referrer-Policy`.

## Output format

Print one table, sorted high to low:

| # | Finding | Where | Severity | How to fix |
|---|---------|-------|----------|------------|
| 1 | Stripe secret key in git history | commit a1b2c3, `.env` | High | Rotate key at Stripe first, then purge history |
| 2 | RLS off on `profiles` | Supabase, public schema | High | Enable RLS, add owner-only policy |
| 3 | No rate limit on `/api/login` | `app/api/login/route.ts` | Medium | Add per-IP limit |

Severity: **High** = data or money at risk now. **Medium** = a real gap that needs a second mistake to hurt, such as no rate limit on login. **Low** = hardening, such as a missing header or a debug route that still needs a login.

Explain any term a beginner may not know in a few words, the first time you use it: rotate (make a new key and switch the old one off), purge history (remove it from every past commit), RLS (row level security: rules for who can read each row).

Then say: "Here is fix 1. Shall I apply it?" Show the exact change. Wait for a yes. Move to fix 2 only after fix 1 is approved or skipped.

## Rules

- Read only until the user approves each fix. One fix at a time.
- Never print a full secret. Show the first 4 characters and the file, for example `sk_l... in .env.production`.
- If a real secret is found, tell the user to rotate it at the provider first. Removing it from the code does not un-leak it. Purging git history comes after rotation, and only with approval.
- Only test the user's own app, on hosts they confirmed they own.
- No attacks, no exploit attempts, no fuzzing, no load tests, no brute force. Reading public responses is fine. Do not try to log in as another user.
- The human signs in, deploys and pays. Stop and ask at passwords, email codes, captchas, payments, and before anything is changed, pushed or deployed.
- If you have no shell, browser or web access, give the user the exact command or click path and ask them to paste the result.
- Say clearly at the start and the end: this is a first pass, not a professional audit. A clean table does not mean the app is secure.

## Checked

Outside facts used above, checked on 12 December 2026:

- Supabase: a table in an exposed schema without RLS is readable and writable by any role with a grant; never use a secret key in the browser. https://supabase.com/docs/guides/database/postgres/row-level-security
- Firebase insecure rules patterns (`if true`, open `.read`/`.write`, open storage catch-all). https://firebase.google.com/docs/rules/insecure-rules
- `npm audit` reports known vulnerabilities; `npm audit fix --force` can install SemVer-major changes. https://docs.npmjs.com/cli/v10/commands/npm-audit
