# Reel Transcriber Bot

A Telegram bot that turns any Instagram reel into a structured transcript and analysis in about 30 seconds.

## Problem

I consume a lot of short-form video content for research and learning. Watching every reel fully is slow, and rewatching to catch a specific detail is slower. I needed a way to turn any reel into text I could read, save, and reference later. Reading a transcript takes seconds. Watching a 90-second reel twice takes three minutes.

## Stack

Make.com orchestrates the entire pipeline. A RapidAPI service downloads the reel from Instagram. Gemini API processes the audio and generates a structured transcript with analysis. The bot only processes audio, not video frames. Input and output both happen through Telegram Bot API.

**Services used:** Make.com, RapidAPI (reel download), Gemini API (audio transcription and analysis), Telegram Bot API

## Flow diagram

The scenario has 7 steps, triggered instantly when a message arrives:

1. Webhook — receives the Telegram message with the Instagram reel link
2. HTTP — calls RapidAPI to download the reel
3. HTTP — processes the media and extracts the audio
4. HTTP — downloads the file (conditional filter: only continues if valid audio exists)
5. Resume — error handling and retry logic
6. HTTP — sends audio to Gemini API for transcription and analysis
7. HTTP — sends the structured result back to Telegram

Total execution: ~30 seconds per reel. Triggered immediately on message, no scheduling.

![Reel Transcriber Bot flow](./assets/flow-reel-transcriber.png)

### Output structure

The output is a structured "Reel Analysis" containing:

- **Transcript:** Full text of what was said
- **Summary:** Main points in brief
- **Tone and audience:** Speaker's style and intended viewer
- **Takeaways:** Key ideas worth saving

![Telegram reel transcript output](./assets/output-telegram-reel.png)

## Prompt iterations

The first Gemini prompt returned raw, unformatted text. No structure, no separation between transcript and analysis. I rewrote it across multiple rounds. First, I defined explicit output sections: transcript, summary, tone, audience, takeaways. Second, I tuned how Gemini handled overlapping audio, background music, and unclear speech so it would flag gaps instead of guessing. Getting the output format consistent across different reel styles (talking head, voiceover, interview) took the most iteration.

## Failures fixed

Two main issues during development:

1. **RapidAPI failures.** Instagram reel URLs do not always resolve cleanly. Some links would return empty responses or fail silently depending on the reel's privacy settings or regional availability. I added validation checks after the download step and a fallback error message to Telegram so the bot tells me when a reel could not be processed instead of failing silently.

2. **Timeout on longer reels.** Reels over 60 seconds would sometimes exceed Make.com's execution window. I adjusted the scenario timeout settings and added the Resume module as a checkpoint so the scenario can recover from partial failures without restarting from scratch.

## Result

I use the bot multiple times a day. Send a link, get a structured transcript in about 30 seconds. It replaced the cycle of watching, rewatching, and manual note-taking. The bot has been running in production on v2 with no interruptions.

---

Full write-up with visuals on the [portfolio site](https://michellesartorio-site.vercel.app/case-studies/reel-transcriber).
