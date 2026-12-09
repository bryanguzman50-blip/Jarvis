# AI Employees

Employees built with the AI Employee Engine (YouTube to Agent + last30days + the Employee Framework).
One folder per employee: one role, one teacher. Every rule carries a receipt like `[S2 4:12]`
(video and minute). A rule with no tag is the model's own idea, not the teacher's.

## Setup log
- Part 1: Python 3.13.18, git 2.43.0, Claude Code 2.1.340. Done.
- Part 2: YouTube to Agent 1.0.1 installed, `yt2agent doctor` all ok.
  - The cloud container hits YouTube's bot check, so the YouTube work runs on Bryan's iMac
    (`~/AI-Employees`, via Remote Control): yt2agent 1.0.1, mlx-whisper large-v3-turbo, test fetch OK.
  - The iMac's own Python is 3.9.6 (fine for yt2agent). last30days needs 3.12, so it runs in the cloud session.
- Part 2, step 3: first build, `four-pillars-prequal` (skill), from Brent Daniels' "Prequalify Like A PRO" (1 video, 10 min).
  `yt2agent check` PASSED (77 citations, 14 quotes verified), cold-tested, drift-reviewed. Installed in the Jarvis repo as a project skill.

## Employees

| Folder | Role | Teacher | Videos | Status |
|---|---|---|---|---|
| `four-pillars-prequal/` | Seller prequalification (acquisitions) | Brent Daniels, Wholesaling Inc | 1 | Installed as project skill `.claude/skills/four-pillars-prequal` |

## Part 3 log
- last30days 4.9.0 installed as a project plugin (`.claude/settings.json`: enabledPlugins + extraKnownMarketplaces).
- Setup run with browser cookies off. Sources: Reddit, YouTube, Hacker News, Polymarket, GitHub, podcasts.
- YouTube *search* works from the cloud; only video *downloads* hit the bot check (those run on the iMac).
- Each new cloud session needs yt-dlp on PATH: `ln -sf ~/.yt2agent/venv/bin/yt-dlp ~/.local/bin/yt-dlp` after installing yt2agent.
- Part 3 scout (2026-12-09), role: acquisitions. Reddit, Hacker News and Polymarket are blocked by the cloud network policy
  (an attempt to allow Reddit was rejected by the environment service), so last30days returned thin, off-topic YouTube results.
  Supplemented with a YouTube "this month, by views" search (65 videos) and web search. See `scouting/`.
  Shortlist: RJ Bates III (Seller Call Film Room), Flipping Mastery TV (Watch Me Wholesale), Brent Daniels.
