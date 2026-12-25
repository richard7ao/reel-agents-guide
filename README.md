# Two AI agents make my reels. I say yes.

A rough guide to how my reels get made. There are two jobs, both done by AI agents: a strategist who writes and an editor who cuts. Smaller specialist agents help them, and two of those are in here too. Two reviewer agents have to pass a file before I see it. I'm an engineer in London, not an editor. The editing runs on my own laptop: Claude Code driving Python, Pillow and ffmpeg.

## Do it yourself, with Claude

You need two things: [Claude Code](https://code.claude.com/docs/en/setup) on a computer, which takes a paid Claude account, and an AI image generator that lets you put a photo in, for step 4.

The agents are files in this folder, and Claude Code can run them. Two make the video: [the strategist](.claude/agents/strategist.md) and [the editor](.claude/agents/editor.md). Two more finish it, if you want them: [the motion designer](.claude/agents/motion-designer.md), for pictures, and [the sound designer](.claude/agents/sound-designer.md). They're in a hidden folder called `.claude`, so don't worry if you can't see them.

**1. Get the folder.** Press the green Code button at the top of this page, then Download ZIP, and open it.

**2. Get a reel that did well, about the same thing as your week.** If you ran a race, find one about running. The strategist won't write from a reel about something else. On your phone, screen-record it with the sound on. Send the recording to your computer, and put it in the folder as `did-well.mp4`.

**3. Start the strategist.** Open the Terminal app, type `cd` and a space, drag the folder onto the window and press Enter. Then type:

```bash
claude --agent strategist
```

And then this, with your own things in the brackets:

```text
The reel: did-well.mp4
Link and views: [paste]
My week: [what you did]
Written down in: [where]
```

If your week is written down in a file, put that in the folder too. This folder is set so that Claude asks before it changes a file or runs most commands, so you'll press yes a few times. Then the strategist gets the words out of the reel (if it can't, it'll ask you for them), saves `script.md` with a source beside every line, and asks you what you think of it: yes or no.

**4. When it's a yes, start the editor.** Put three files in the folder first: `reel.mp4`, one reel whose look you love, recorded the same way; `me.jpg`, one clear photo of your face; and `voice.mp3`, you reading the script.

Type `/exit` to leave the strategist. Then:

```bash
claude --agent editor
```

```text
The script has my yes.
The look I love: reel.mp4
Me: me.jpg
My voice: voice.mp3
```

It writes the prompts for your image generator, and you bring the pictures back. Then it makes five seconds, next to five seconds of the reel you love, and asks you yes or no. It works in Python and ffmpeg, and tells you if you haven't got them.

**5. Pictures and sound, if you want them.** These two work on any video that's already cut, so you can start here with one of your own: do step 1, then open the Terminal in the folder, the way step 3 does it. If you're coming from the editor, type `/exit` first.

Pictures come first. Put two things in the folder: `cut.mp4`, the video (if the editor made it, type its own name instead), and `reel.mp4`, one reel whose pictures and sound you love, screen-recorded with the sound on, the way step 2 does it. Then:

```bash
claude --agent motion-designer
```

```text
The cut: cut.mp4
What I love: reel.mp4
```

It puts a picture on the word it's about, and leaves most sentences alone. It'll ask you for what only you have, like a screenshot of the page you're talking about. You see five seconds first. When the whole video is a yes, type `/exit`, and put one more thing in the folder: `sounds`, a folder with a whoosh, a pop and a click in it. YouTube's Audio Library has free ones, in YouTube Studio (you have to be signed in). Then:

```bash
claude --agent sound-designer
```

```text
The cut: [the file that got your yes]
What I love: reel.mp4
My sounds: sounds
```

It only makes a sound when something on the screen moves. It can't hear, so it measures, and you listen on your phone.

**6. Say no, and say why.** It goes into [`taste.md`](taste.md) in your own words, and every agent here reads that before it tries again.

This is the small version. Mine has more agents, and two of them only check.

No Claude Code? [Start with one agent](#start-with-one-agent) has a prompt for each.

## What I said no to

The setup exists because the first versions were bad. My own reviews, word for word:

> "I don't like this video" (4 December, my one answer to a board of the same few seconds cut in 11 styles)

> "bad pure ai slop" (4 December, on a designed carousel)

> "terrible script writing you making it up by yourself instead of doing research online and example of good one" (22 December, on a script written from scratch)

## The setup

Two jobs, three ways in and one rule. Each is there because of a review like those:

| Part | What it stops |
|---|---|
| **The Strategist** | Scripts made up from nothing |
| **The Editor** | One look, chosen for me |
| **Three ways in** | Running a step the reel doesn't need |
| **The one rule** | Anything going up that I haven't watched |

## The four parts in detail

### 1. The Strategist

**Write what happened, in the shape of a video that already worked.** It doesn't get to invent. Each script:

- starts from something that happened: what my other agents shipped that week, or something I did
- copies one published reel that did well: its opening, shots, timing and text
- keeps only the words and the facts as mine
- has no result, number or story that isn't written down somewhere I can check
- gets read through at speaking pace before I see it, because a list of points isn't a script

### 2. The Editor

**Match the reference first. Variations come after.** It shows me the source, then its closest one-to-one attempt, then anything it would change, in that order. Before any file reaches me it gets a clean-up pass: a 1080x1920 export at 30 frames a second, loudness at -14 LUFS, text inside the safe area, and a check that prints PASS or FAIL before upload.

I give notes the way a director would. Every note goes into a taste file, and the next edit reads that file first.

**The test:** put it next to the reel it copied. Which one would you watch?

### 3. Three ways in

Not every reel takes every step:

- **A new look.** The Editor cuts the same 3 to 5 seconds in every style it has, and I pick. Then a storyboard with timestamps, a short sample and the full cut.
- **A template.** The Strategist picks one published reel and writes my words in its shape. I film it, and filming is how I approve the script. There's no style board, because the reel being copied already chose the style.
- **Stop-motion, like some of my reels.** No filming at all: a cut-out of my face from a photo I sent, moving over paper sets, with a voiceover.

All three end the same way. Since 22 December, 2 reviewer agents have to pass that exact file, and 1 pass with 1 fail is a fail. Then it comes to me.

### 4. The one rule

**Nothing goes up unless I've approved that exact file.** A new export is a new file. If one caption moves after my yes, it needs another yes. They do the work, and the yes stays mine.

**The test:** can I name the file I said yes to?

## Start with one agent

You don't need both on day one.

**Option A: the Editor first.** You need an agent that can run video tools such as ffmpeg on your machine, one clip of yours, and one published reel you want it to look like, with its views or likes.

```
Here is my clip,
and here is the reel
I want it to look like,
with its views.
Take the same five seconds
of my clip.
First make the closest
match to that reel
you can.
Then make
two alternatives.
Give me three video files
I can play side by side,
not descriptions.
```

It has failed if you get descriptions, or if the first file doesn't look like the reel.

**Option B: the Strategist first.** This one is all text, so no video tools. You need notes on what you did this week, with where each thing is written down, and one published reel on your topic, with its views or likes and its words with times.

```
Here's what I did this
week and where each thing
is written down.
Here's a reel
that did well.
Write one script in that
reel's order, with a time
against every line.
Next to each claim, put
where it came from.
If you can't,
leave the claim out.
```

It has failed if a line has no source beside it, or if the order doesn't follow the reel.

Either way, start a taste file: three reels you love and one sentence on each, then every no you give, in your own words. Mine still has "bad pure ai slop" in it.

## The key idea

I said this to my agents on 21 December, after their first scripts:

> "show me the reference videos you are copying instead of making it yourself from scratch, great artists copy"

So every script and every cut now starts from one published reel. When the Editor asked which edits I liked, I had none of my own to point at, so I pointed at a creator whose videos I like and told it to pick her best ones.

## How to know it's working

- The first version looks like the reel it copied.
- When you say no, you can write down why, and you don't have to give the same note twice.
- You can name the file you approved.
- Nothing has gone up that you haven't watched.

## What it costs

This is slower than letting an agent post for you. One no to a board of 11 styles meant the Editor started again. I'd rather start again than post something I haven't watched.

## Credit

The cut-out method (faces from one photo, an outfit with no head, the head put on a bit too big) is from @grace.launches, who shows how she does it here: https://www.instagram.com/reel/DgutLExvw6q/

The layout of this page is borrowed from the Karpathy-inspired Claude Code guidelines: https://github.com/multica-ai/andrej-karpathy-skills
