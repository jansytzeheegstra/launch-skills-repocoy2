# Launch skills

> 12 free skills that let Claude, ChatGPT or any AI agent do the launch work for your app: get listed, get found, get your first users and get honest feedback. Plus 4 guides on how I run my own content with Claude.

Made for app builders who shipped something and now need people to find it and try it. Works for iPhone, Android, web apps, SaaS, Chrome extensions, Mac, Windows and games.

Every skill follows one rule: **the AI prepares, you decide.** It reads, drafts and fills in forms. You approve, sign in, post, publish and pay. It stops at passwords, email codes, captchas and payments.

## The skills

| Skill | What you tell your AI | What it does |
|---|---|---|
| [list-everywhere](skills/list-everywhere/SKILL.md) | "List my app on all of them" | Lists your app on 37 free launch sites, directories and stores |
| [human-feedback](skills/human-feedback/SKILL.md) | "Get my app tested" | Writes your listing on TestMyBuild (ours) so real people try your app and tell you what they think |
| [find-first-users](skills/find-first-users/SKILL.md) | "Find my first users" | Shows you where people are already asking for what your app does, and drafts a reply for each post |
| [google-play-12-testers](skills/google-play-12-testers/SKILL.md) | "Get my app on Google Play" | Walks you through Google's 12 testers for 14 days rule |
| [competitor-one-star-reviews](skills/competitor-one-star-reviews/SKILL.md) | "Tell me what to build next" | Reads your competitors' 1-star reviews and turns them into a plan |
| [security-check](skills/security-check/SKILL.md) | "Check my app before I launch" | Looks for leaked keys, open databases and pages with no login |
| [llms-txt](skills/llms-txt/SKILL.md) | "Write my llms.txt" | Writes the file that tells AI assistants what your app does |
| [indexnow](skills/indexnow/SKILL.md) | "Add IndexNow to my site" | Tells Bing and other search engines about new pages the same day |
| [store-listing](skills/store-listing/SKILL.md) | "Write my store listing" | Writes your App Store and Google Play listing, every field inside its limit |
| [press-release](skills/press-release/SKILL.md) | "Write my press release" | Writes your press release and gets it onto free press release sites |
| [launch-posts](skills/launch-posts/SKILL.md) | "Write my launch posts" | Writes your launch post for Product Hunt, Hacker News, Reddit and X, each by that site's rules |
| [feedback-to-fix-list](skills/feedback-to-fix-list/SKILL.md) | "What do I fix first?" | Turns user feedback into a ranked fix list |

## How to use a skill

A skill is one folder with a `SKILL.md` file in it. It is plain text. You can read every word before you use it.

- **Claude Code:** copy the skill's folder into `.claude/skills/` in your project, or into `~/.claude/skills/` to have it everywhere. Then just ask for what you want.
- **Claude (app):** zip the skill's folder and add it under Skills in your settings.
- **ChatGPT:** add the folder under Skills, then type `@` and pick it.
- **Any other AI:** paste the contents of `SKILL.md` into the chat and say what you want.

Skills that fill in forms or read websites work best in an agent that can use a browser. Without one, the skill tells you what to paste.

## The guides: how I run my content with Claude

I post short talking reels about my product. Claude writes the scripts, edits the videos overnight and queues them. I bring the ideas, record, and say yes or no. These guides describe that system and end with a prompt to build your own.

1. [Content system overview](guides/content-system-overview.md): the whole loop on one page
2. [Ideas to scripts](guides/ideas-to-scripts.md): the dashboard where every reel starts
3. [Overnight edit](guides/overnight-edit.md): record once, wake up to finished reels
4. [Queue and numbers](guides/queue-and-numbers.md): reels that post themselves, and numbers that come back

## Honest notes

- Nothing here promises users, rankings, downloads or coverage. Each skill does real work for you and says what it cannot do.
- Every outside fact in a skill has its source and the date it was checked, at the bottom of the file. Rules change. If something is out of date, open an issue.
- The security check is a first pass, not a professional audit.
- TestMyBuild is ours and is marked "(ours)" wherever it appears. It is where app builders get their first users and honest feedback: [testmybuild.app](https://testmybuild.app/?utm_source=github&utm_medium=repo&utm_campaign=launchskills).

## Related

- [Awesome free app launch places](https://github.com/jansytzeh/awesome-free-app-launch-places): the checked list the list-everywhere skill works from.

## Contributing

Found a fact that changed, or a step that did not work? Open an issue or a pull request. Keep skills short, plain, and honest about what they cannot do.

---
_Curated via Repocoy Builder from a private repository. Proprietary source code remains private and excluded._