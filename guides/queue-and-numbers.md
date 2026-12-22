# Queue and numbers

This is the last part of the loop: how an approved reel gets posted, and how the results come back to shape the next scripts. Overview: [content-system-overview.md](content-system-overview.md). Before it: [overnight-edit.md](overnight-edit.md). Next batch: [ideas-to-scripts.md](ideas-to-scripts.md).

## What it does

When I approve a reel, it takes the next free posting slot. The slot times are set in the Worker's config, a few a day. The video waits in storage until its time, then the Worker publishes it to my own Instagram account through the official Graph API, as a trial reel. Every six hours the Worker saves a snapshot of each reel's numbers. Claude reads those snapshots when it writes the next batch.

## What a day looks like

1. I press Approve on a reel. It is given the next free slot, or I name a time myself.
2. A timer in the Worker checks every minute for posts that are due. A reel is handed to Instagram shortly before its time and goes out as a trial reel. A reel that is more than three hours late is closed, never posted late.
3. If a post fails, the card shows a problem, keeps the video, and has a Try again button.
4. After a reel is out, the Worker saves a snapshot every six hours: views, reach, likes, comments, saves, shares, reposts, skip rate, and average watch time.
5. I do not judge a reel in the first hours. I read the numbers after a day or two.
6. When I ask for a new batch, Claude reads the numbers per reel, matches each reel to its script by its code, and tells me what it sees before writing.
7. I decide which trial reels to share more widely, in the Instagram app myself.

## What it is built from

- A Cloudflare Worker with a D1 database for the queue and the snapshots, and cron triggers for the minute check and the six hour snapshot.
- A Cloudflare R2 bucket that holds each video until it is posted, then deletes it.
- Instagram's Graph API, Content Publishing and Insights, used with a token for my own professional account. No scraper and no unofficial tools.
- Claude Code and a command line tool that reads the snapshots and the script log.

## What stays human

- Approval. A reel is only queued after I say yes, and I can move it, post it now, or send it back to review.
- Posting decisions. I choose what to share wider and when to stop a format.
- Judging results. One reel is a hint. Two similar reels are a result. I decide what to do with that.

## What it does not do

- It does not post without my approval, and only to my own account with my own recordings.
- The API cannot tell me whether a reel is in trial mode, and it cannot promote one. I check and promote in the app.
- Instagram refuses most songs through the API, so I mix my own songs into the video file instead.
- It does not post other people's content, and it does not invent numbers. If a reel cannot be linked to a script, it says so.
- Meta limits how many calls you can make. Heavy use can block publishing for an hour.
- The numbers are only as good as Instagram's data. They do not say why a reel worked.

## Build your own

Paste this into Claude Code in an empty folder.

```
Help me build a minimal posting queue and results log for short videos on my own Instagram professional account. Start by asking questions: do I have a professional account, a Meta developer app and token, a place to host a small service, and how many posts a day I want.

Step 1, smallest piece: a queue.json file. Each entry has a video path, a caption, a status (review, approved, posted) and a time. A command shows the queue. Nothing posts yet.

Step 2: an approve command that I run myself. It gives the entry the next free slot from a list of times I set.

Step 3: read the official Instagram Content Publishing documentation, then build publishing for my own account only. Test with one video that I approve by hand. Explain every permission it needs.

Step 4: every six hours, save views, reach, saves, shares, comments, skip rate and average watch time per post to a table.

Step 5: before writing new scripts, summarize those numbers for me. Use official APIs only, never post without my approval, and tell me what is unproven.
```
