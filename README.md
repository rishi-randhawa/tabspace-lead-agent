# TabSpace Lead Agent

Finds brands worth talking to, writes the outreach, and gets it ready for Rishi to send. Goal: a 30-minute meeting that starts on a positive note.

The agent never sends anything. Emails land in Gmail drafts. LinkedIn DMs and warm intros land in Slack for Rishi to paste.

## What's in here
- `CLAUDE.md`: the agent's instructions and the loop
- `knowledge/tabspace.md`: what we sell, what we never promise
- `knowledge/playbook.md`: company and contact scoring, pitches by role, hooks, channel choice, message rules, examples
- `knowledge/learnings.md`: what's working, updated by the agent
- `config/settings.json`: sheet, Slack channel, deck link, limits
- `.claude/commands/`: `/run-loop` and `/check-approvals`
- `prompts/daily-chrome-check.md`: the daily Claude in Chrome prompt, until the agent runs in the desktop app
- `.claude/settings.json`: blocks Gmail send, reply, forward and trash

## Setup
1. Open this folder in Claude Code (desktop app, so it can use Chrome on your computer).
2. Make sure these are connected: Slack, Google Sheets, Google Drive, Gmail, Claude in Chrome.
3. Log in to LinkedIn, Instagram and TikTok in Chrome.
4. Deck, booking and showreel links are set in `config/settings.json`. Add the outreach domain there once it is agreed.

## Using it
- `/run-loop` runs a full pass. Add a focus if you like: `/run-loop Penang F&B, CNY launches`
- `/check-approvals` handles approvals and replies only. Quick, no browsing.
- Steer any time by posting in #lead-generation or adding a row to the Steering tab.
- Approve a draft by replying "approve" in its Slack thread. Give edits in the thread, or say "skip".

## Running it on a schedule
Set `/run-loop` as a scheduled task in the Claude desktop app, once a weekday morning. It has to run on your computer, because Chrome browsing uses your logged-in sessions. `/check-approvals` can run more often.

## Safety
- Gmail send tools are denied in `.claude/settings.json`. If your connector shows up under a different tool name, add it there.
- Browsing is read-only and capped per site per run.
- No prices in outreach. No promises of filming on site or running social accounts.
