# Morning Briefing

A two-layer Make.com automation that delivers a personalized strategic briefing to Telegram every morning at 08:00.

## Problem

Every morning I was doing the same routine: check the weather, open my calendar, scan three news sites for AI updates relevant to my brands, and try to remember what I shipped yesterday. It took 10-20 minutes before I started working. The worst part was not the time. It was that I had no system connecting what happened yesterday to what I should do today. I was context-switching before my day even started.

## Stack

Two connected Make.com scenarios power the system. A feeder bot called Claude Sessions Sync ran every hour (it's paused for now), pulling session logs from Notion, iterating through entries, and logging them into Google Sheets. The Morning Briefing scenario runs once daily at 08:00, pulling from that same sheet plus a weather API, Google Calendar, and three RSS feeds. Claude API synthesizes everything into a single structured Telegram message.

**Services used:** Make.com, Claude API, Notion API, Google Sheets, Google Calendar, Weather API, RSS, Telegram Bot API

## Flow diagram

### Layer 1: Claude Sessions Sync (every hour, paused for now)

Notion (API call) → Iterator → Google Sheets (add row) → Notion (API call)

This keeps Google Sheets updated with my latest work sessions so the briefing always knows what I shipped yesterday.

![Claude Sessions Sync flow](./assets/flow-sessions-sync.png)

### Layer 2: Morning Briefing (runs daily at 08:00)

1. Google Sheets — pull yesterday's session logs from the sync bot
2. Text Aggregator — merge sheet data into one block
3. Weather API — fetch today's forecast for Netanya
4. Google Calendar — pull today's events
5. RSS Feed 1 — fetch latest AI news
6. RSS Feed 2 — fetch latest AI news
7. RSS Feed 3 — fetch latest AI news
8. Set Variable — combine all data into one payload
9. Claude API — synthesize into a structured strategic briefing
10. Telegram — send the final message

Total execution: ~21 seconds, 10 operations.

![Morning Briefing flow](./assets/flow-morning-briefing.png)

### Output structure

The briefing is not a summary. It is a strategic briefing with six sections:

- **TLDR:** What matters today in one paragraph
- **WEATHER:** Local forecast with actionable advice
- **YESTERDAY:** Recap of what I shipped, pulled from session logs
- **AI SIGNAL:** Relevant AI news tied to my brand positioning
- **CONTENT NUDGE:** A specific content suggestion with platform, angle, and hook
- **CALENDAR:** Today's events

![Telegram briefing output](./assets/output-telegram-briefing.png)

## Prompt iterations

The first Claude prompt produced a wall of text. No sections, no structure, no strategic thinking. It read like a generic news digest.

I rewrote it in three rounds. First, I added explicit section headers so the output had a predictable shape every morning. Second, I changed the tone from corporate report to direct and conversational, the way I would brief myself. Third, and this was the biggest change, I gave Claude context about my brands and goals so it could connect news to my positioning. That turned the AI SIGNAL section from "here is what happened in AI" into "here is what this means for ElleMentys." The CONTENT NUDGE section came from the same shift: once Claude understood my brands, it started suggesting specific content angles tied to what I shipped the day before.

## Failures fixed

Three things broke during development:

1. **Silent failures.** The scenario would fail and I would get no briefing. No error, no notification. I learned Make.com's error handling system and added error routes that send me a Telegram alert when something breaks instead of failing silently.

2. **Partial output.** Sometimes the briefing arrived with a title and nothing else. The cause was special characters in Google Sheets data that triggered parsing errors downstream. I added a text cleaning step after the sheet pull to strip problematic characters before they reached the aggregator.

3. **Error handling complexity.** Make.com's error handling is not intuitive. Configuring retry logic, fallback routes, and break/continue behavior took multiple iterations to get stable.

## Result

The briefing runs every single day at 08:00 with zero manual input. It takes under 2 minutes to read. What used to be 10-20 minutes of scattered tab-hopping is now a single Telegram message connecting yesterday's work to today's priorities. The scenario uses about 133 Make.com credits per week and the briefing still runs in production every day; the hourly sessions feeder is paused for now.

---

Full write-up with visuals on the [portfolio site](https://michellesartorio.com/case-studies/morning-briefing).
