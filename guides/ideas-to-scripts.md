# Ideas to scripts

This is the first half of the loop: where reel ideas live, how Claude turns them into scripts, and how my ratings make the next batch better. Overview: [content-system-overview.md](content-system-overview.md). Next: [overnight-edit.md](overnight-edit.md).

## What it does

I keep an Ideas list on a small dashboard. An idea can be a link, a blog post, a podcast, a recording, or just a thought, and I add a note on what I like about it. When I ask, Claude writes a batch of scripts from those ideas and from what worked on my own account. Every script gets a unique code and is logged. I press Like or Not for me with a note, and I mark which scripts I recorded. Claude reads all of that before the next batch.

## What a day looks like

1. I see something good, paste the link into the Ideas list, and write one line on what I like.
2. When I need material, I tell Claude Code to write scripts. A full batch is about ten scripts, so I can record them in one sitting.
3. Claude first reads my ratings, my notes, which scripts I recorded, and how the posted reels did. It tells me in a few lines what that shows.
4. For a link idea, Claude opens the page, reads the caption, and when I allow it, downloads the video to transcribe it so it knows what is really said. The video is deleted afterward and only the transcript stays. It takes the shape, never the other creator's words or footage.
5. Claude writes the scripts and logs them to the dashboard, each with its code.
6. I read them on the Scripts tab and press Like or Not for me, with a note.
7. When I record a script, I press Recorded and type where the file is.

## What it is built from

- Claude Code with a skill (a Markdown file of instructions) for writing scripts. It holds my method, such as a hook, a short body, and a closing line.
- A Cloudflare Worker with a D1 database. Tables hold ideas, scripts, ratings, and notes. A web page shows the tabs.
- A command line tool that Claude uses to read and write the dashboard, for example to list ratings or push a batch.
- yt-dlp to fetch a reference video I chose, and a Whisper speech-to-text model to read what is said in it.

## What stays human

- Finding ideas. I pick them. Automatic searching for outliers on other accounts gave me ideas that did not fit, so I switched it off.
- Taste. A script is only good when I say Like. A script I never record counts as a quiet no.
- My notes. When a note is a rule for every future script, Claude saves it in a guide file with the date and my words.
- Facts. Claude marks claims about other companies for checking, and I decide what I am willing to say on camera.

## What it does not do

- Claude cannot hear a reference reel. It reads the transcript, the caption, and a few frames. It cannot judge tone or delivery.
- It does not copy other creators. It does not reuse their wording, footage or numbers.
- It does not invent results, stories or named customers.
- A first version is not finished. The scripts get better only as I give notes.
- It does not decide what is funny or on brand. I do.

## Build your own

Paste this into Claude Code in an empty folder.

```
Help me build an ideas-to-scripts system for short talking videos. Start by asking me questions, one group at a time: what my product is, who the audience is, my speaking style, how long each video should be, and whether I want a local folder or a small web dashboard.

Step 1 (smallest piece): create ideas.md. Each idea has a number, a link or thought, and my note on what I like. Add three ideas with me and stop.

Step 2: create scripts.md. When I say "write scripts", read ideas.md and write ten short scripts. Give each a unique code (I1, I2...), a hook, a body, and a closing line. Never copy another creator's wording. Do not invent results or customer stories. Mark any outside fact "check".

Step 3: after I rate scripts (Like or Not for me, plus a note, plus recorded yes or no), read those first and summarize what they show before writing the next batch. Put repeated rules in rules.md with the date.

Step 4, only if I ask: move the same data into a small Cloudflare Worker with D1 and a web page for rating. Keep a human rating step. Tell me what is unproven after each step.
```
