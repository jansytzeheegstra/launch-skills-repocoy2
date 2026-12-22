# Overnight edit

This is the middle of the loop: how a raw phone recording becomes a finished reel while I sleep. Overview: [content-system-overview.md](content-system-overview.md). Before it: [ideas-to-scripts.md](ideas-to-scripts.md). After it: [queue-and-numbers.md](queue-and-numbers.md).

## What it does

I record all my scripts in one session. I drop the phone clips, and a mic track if I used one, into an inbox folder. Claude Code takes it from there. It syncs the audio, transcribes the speech, plans the cut, builds captions, adds real screens of my product in phone frames, and renders a 1080x1920 MP4. Then it puts a card on my review board with a caption draft. I check it in the morning.

## What a day looks like

1. I record the whole batch in one go. I say each script in full, and I often say the opening twice.
2. I copy the files into the inbox, one folder per script. The folder name is the script's code, which keeps the script, the reel and its numbers linked.
3. I tell Claude Code to run the edit and leave the computer on overnight.
4. Overnight, per reel: the mic is synced to the phone video, speech is turned into text with word timings, and Claude writes a cut plan. It drops filler words, false starts, repeated takes and long pauses. It keeps my hook on the first frame.
5. Claude adds timed captions in my brand look, real screenshots or recordings of my product where I name something, and one of my own songs mixed under the voice.
6. It checks the build, renders the video, looks at a contact sheet of frames, and puts a card with a caption draft on the board. It also copies the file to my cloud drive as a backup.
7. In the morning I watch each card and choose Approve, Ask for changes, or Reject. A note on a change card is the instruction for the next pass.

## What it is built from

- Claude Code with an editing skill and a set of scripts in one folder.
- ffmpeg for cutting, scaling, and loudness.
- A Python script that syncs the mic track to the phone audio.
- A Whisper speech-to-text model (faster-whisper) running on the computer's CPU.
- HyperFrames, an open source HTML-to-video renderer, for captions, overlays and the render.
- Headless Chrome to take screenshots of my live product pages, read only.
- The same dashboard as before: a Cloudflare Worker with a D1 database, and a storage bucket for the video while it waits.

## What stays human

- Recording. I am on camera and I choose the takes by saying them.
- Review. I approve every reel, or I ask for changes. The edit never posts anything.
- Songs. They are my own files, chosen by mood in my words. Claude does not pick music by taste.
- Claims on camera. What I say is what I stand behind.

## What it does not do

- Claude cannot watch or hear the video. It works from the transcript, frames, and a contact sheet, so I judge delivery, energy and sound balance.
- Speech-to-text makes mistakes. It misspells names and can hide a restart inside one stretched word, so the edit re-checks the kept parts.
- Sync can fail when a take is repeated many times or the mic starts late. The edit reports stretches where it fell back to the phone's own sound.
- A render is slow on a normal computer. Running many jobs at once makes it slower.
- It does not make up product screens. Screens are real captures.

## Build your own

Paste this into Claude Code in an empty folder.

```
Help me build a minimal overnight video editor for talking reels. First ask me questions: my OS, whether ffmpeg and Python are installed, my phone's video format, whether I record a separate mic track, my brand colors and font, and where my recordings will go.

Step 1, smallest piece: a script that takes one video from an inbox folder, transcribes it with a Whisper model and word timings, and writes transcript.json. Run it on one clip and show me the text.

Step 2: write a cut plan in plan.json (keep ranges). Remove filler words, false starts, and long pauses. Show me the plan before cutting. Then cut with ffmpeg to 1080x1920.

Step 3: add timed captions, 2 to 4 words at a time, one accent word. Render and show me a few frames.

Step 4: put a card with the video and a caption draft in a review folder or page. I approve or ask for changes.

Never post anything. Be honest about what you cannot hear or see. Ask before each step.
```
