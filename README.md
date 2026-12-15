# AI Business Strategist: starter kit

This is the kit from the DeepCrest newsletter guide on building your own AI business strategist. It holds the instructions the strategist runs on and an empty library for you to fill.

## What's inside

- `.claude/skills/strategist/`: the strategist. It reads your business records, finds what Alex Hormozi taught in the videos you've added, and gives you one move, the number and the risk.
- `.claude/skills/library-ingest/`: the skill that adds a video to your library.
- `library/`: the library's rules and formats, and an empty Alex Hormozi collection.
- `business/`: three blank records (profile, strategy, plan). The strategist fills them in when you ask it to save.

There are no videos, transcripts or cards in this kit. You add the videos you want.

## Set it up

You need the Claude desktop app on the Pro plan. Open a folder for your business in the Code tab, then paste this:

```
Set up my business strategist in this folder. Don't ask me anything.

1. Download the starter kit from https://github.com/DeepCrestAI/ai-business-strategist/archive/refs/heads/main.zip and unzip it somewhere temporary.
2. Copy its `.claude`, `library` and `business` folders into this folder. If a file with the same name is already here, keep mine and tell me which.
3. If this folder already has an `AGENTS.md` or an `INDEX.md`, follow its rules and add the new files to it.
4. Delete the download. Then tell me my strategist is ready, and name any file of mine you kept.
```

## Use it

Add a video:

```
/library-ingest Add this video: [a YouTube link]
```

Ask a question:

```
/strategist [your question]
```

## Good to know

- The strategist speaks as Alex Hormozi. It is an AI working from the videos you add. It is not him, and this kit is not affiliated with or endorsed by him.
- It only knows the videos in your library. When it has no case for your question, it says "not in the library".
- YouTube's captions mishear things. Before you act on a piece of advice, open the video at the minute it cites and listen.
