# Content system overview

This is the whole loop I use to make short talking reels with Claude Code. It is a real system that I run for my own product. This repo does not contain my code. It has guides, and each guide ends with a prompt you paste into Claude Code so it can build your own small version.

Other guides: [ideas-to-scripts.md](ideas-to-scripts.md), [overnight-edit.md](overnight-edit.md), [queue-and-numbers.md](queue-and-numbers.md).

## What it does

It turns ideas into finished vertical reels and puts them in a posting queue. I give it ideas and a recording session. Claude writes the scripts, edits the video overnight, and drafts the captions. I approve each reel. Instagram's numbers come back every six hours, and the next batch of scripts uses them.

The goal is a defined process that gets better each week. It is not full automation, and it always needs me.

```
 IDEA           SCRIPT          RATING         RECORDING
 links,   --->  Claude   --->  Like or   ---> I record all
 thoughts       writes          Not for me     scripts in
 (me)           (Claude)        + a note (me)  one session (me)
                                                   |
                                                   v
 NEXT BATCH <--- NUMBERS <--- QUEUE <--- REVIEW <--- OVERNIGHT EDIT
 uses what       every 6 h     next free   I watch,    transcript, cut,
 worked and      from the      slot        then say    captions, screens,
 my notes        Instagram     (auto)      yes or      render, caption
 (Claude)        API (auto)                changes     draft (Claude)
                                           (me)
```

## What a day looks like

1. Morning: I watch the reels the system edited overnight and approve them, ask for changes, or reject them.
2. I add new ideas to the list and say what I like about each one.
3. I read new scripts and press Like or Not for me, with a short note on why.
4. When I have time, I record a batch of scripts in one sitting and drop the files in an inbox folder.
5. Before bed I tell Claude to start the edit and I leave it running.
6. Approved reels post by themselves in the next free slot. The numbers refresh every six hours.

Not every day has every step. Recording happens in a batch, not daily.

## What it is built from

- Claude Code, with a skill for writing scripts and a skill for editing.
- A small Cloudflare Worker with a D1 database, a storage bucket, and a web page. It holds ideas, scripts, my ratings, review cards, the queue, and the numbers.
- ffmpeg and a Whisper speech-to-text model for sync, cuts and transcripts.
- HyperFrames, an HTML-to-video renderer, for captions, screens and the final 1080x1920 MP4.
- Instagram's Graph API (Content Publishing and Insights) for my own professional account.

## What stays human

- Ideas. I pick what is worth a reel.
- Taste. I decide which scripts are good and why.
- Recording. I am the one on camera.
- The yes. I approve every reel before it can be posted. Nothing posts without it.
- Anything about tone, music and delivery, because Claude cannot hear or judge them.

## What it does not do

- It does not write ideas that match my taste on its own. Automatic idea finding gave me weak ideas, so I stopped using it. My own list is the source.
- Claude cannot hear. It reads transcripts and still frames, so I judge how a take sounds and looks.
- It does not reply to comments or DMs. That is outside this system.
- It does not invent results. If a reel cannot be matched to a script, it is marked as unmatched.
- It does not post anywhere without my approval, and it posts only to my own account with my own recordings.

## Build your own

Paste this into Claude Code in an empty folder.

```
I want to build a small content loop for short talking videos, one step at a time. Before writing any code, ask me questions: what my product is, who the videos are for, which platform I post on, my computer and OS, and whether I have a cloud account for hosting.

Then build only the smallest useful piece first: a plain Markdown file called ideas.md where I paste links and thoughts with a note on what I like. Show it to me and wait.

Next, add a scripts.md file. When I say "write scripts", you read ideas.md and write a batch of short scripts, each with a unique code, a hook, and a body. Ask me to mark each one Like or Not for me with a note. Read those notes before every new batch, and save any note that is a rule for all future scripts into a rules.md file.

Only after that works, plan the edit step and the posting step as separate guides: an overnight edit from a recording, and a queue with a review step. Use official platform APIs only, my own account, my own recordings, and require my explicit approval before anything is posted.

After each step, tell me what is unproven, and ask before moving on.
```
