# Iterativetech LinkedIn Agent Team

Seven Claude agents. Each one owns a single step, from the first lead to the booked meeting.
**Nothing goes out until you have read it and approved it.**

| # | Agent | What it does | Writes to |
|---|-------|--------------|-----------|
| 1 | `prospector` | Finds people who match your ICP (Apollo + web) | `pipeline/leads.csv` |
| 2 | `signal-scout` | Scores who is ready to talk now (hiring, funding, launches, posts) | `pipeline/leads.csv` (signal + score columns) |
| 3 | `content-writer` | Writes 3 posts a week and 1 lead magnet a month | `content/` |
| 4 | `outreach-writer` | Drafts connection notes, first DMs and 2 follow-ups | `pipeline/approval-queue.md` |
| 5 | `reply-handler` | Sorts replies you paste in and drafts answers | `pipeline/approval-queue.md` |
| 6 | `meeting-booker` | Turns "yes" into a booked slot with your calendar link | `pipeline/meetings.md` |
| 7 | `reporter` | Weekly funnel report and what to change next week | `reports/` |

## Setup (10 minutes, once)
0. `cp -r pipeline-template pipeline` — your working data lives in `pipeline/`, which git ignores so prospect lists never reach this public repo.
1. Fill in `config/me.md`: your name, LinkedIn URL, calendar link, proof points.
2. Check `config/icp.md`: the segments are pre-filled from the Iterativetech playbook. Turn segments on or off.
3. Open this folder in Claude Code (`claude` in this directory). Connect Apollo.io (already connected in this account).
4. Optional: connect Google Calendar so `meeting-booker` can read free slots.

## Daily routine (about 20 minutes of your time)
```
/daily
```
Runs agents 1, 2, 4 and 5, then hands you `pipeline/approval-queue.md`.
For each item, change `[ ]` to `[x]` to approve, edit the text, or delete it.
Then send the approved items from LinkedIn yourself (copy and paste), and run:
```
/sent
```
to log what went out and schedule follow-ups.

Paste new LinkedIn replies into `pipeline/replies-inbox.md` at any time; `/daily` picks them up.

## Weekly
```
/content-week     # Monday: 3 posts + lead magnet check
/weekly-report    # Friday: funnel numbers + next week's plan
```

## Why you send, not the agents
LinkedIn has no public API for connection requests or DMs, and its User Agreement forbids bots
and browser automation for messaging. Accounts that use auto-senders get restricted. This system
does all the thinking and writing; the clicking stays human. That is also your approval gate.

Safe sending limits: up to 20 connection requests a day (about 100 a week), 30 to 40 DMs a day.
