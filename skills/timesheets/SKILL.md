---
name: timesheets
description: Draft and fill in a weekly timesheet using calendar, email, chat and task tools. Use when the user asks to "do my timesheet", "fill in my hours" etc.
license: MIT
metadata:
  author: Radical Futures
  version: "0.1.0"
---

# Timesheets

Draft the user's timesheet for one week using their connected tools, ask about anything you can't work out, then write it where they log time.

## Config

Keep the user's setup somewhere that will still be there next time, and tell the user where. It holds:

- **Timesheet tool**: where hours are tracked (Minutedoc/other tracking software, Google Sheets, a local spreadsheet, ...) and how to submit (connector, or a file to import).
- **Working week**: days, expected hours per day, time zone.
- **Clients and projects**: for each project, its code and the clues that show a piece of work belongs to it (email domains, people, Slack channels, calendar keywords, repos, ticket prefixes), and whether it is billable.
- **Internal codes**: admin, internal meetings, holiday, sick.
- **Rules**: rounding, minimum entry length, anything else the agency requires.
- **Sources**: which connected tools to read.

If you can't find a config, run first-run setup. Otherwise run the weekly timesheet.

## First-run setup

1. Check which tools are connected for sources (calendar, email, meeting minutes, chat, shared drive, task tracker, code host). Tell the user what you can and can't see.
2. Ask where they log time and confirm you are able to write to it. Confirm how entries must look.
3. Read the last 2–4 weeks of activity and propose a list of clients and projects with their clues.
4. Ask the user to correct the list and add project codes.
5. Save the config, show it to the user, and tell them where it is.

## Weekly timesheet

1. **Pick the week.** Default to the current week. Confirm if it's unclear.
2. **Gather activity** from each source in the config: meetings, emails sent, messages, assets created, calendar events, tickets touched, commits etc.
3. **Match activity to projects** using the config.
4. **Build a draft** of hours per day per project.
5. **Ask about gaps and guesses**: unaccounted time, and entries you matched with low confidence. Ask short questions, a few at a time.
6. **Show the final draft** and get the user's OK.
7. **Submit** through the timesheet tool's connector, or produce a file in its import format.
8. **Update the config** with anything new you learned (a new client, a new clue).

## Rules

- Never invent hours. If you don't know, ask.
- Never submit without the user's OK.
- Keep client data out of anything except the user's own tools.
