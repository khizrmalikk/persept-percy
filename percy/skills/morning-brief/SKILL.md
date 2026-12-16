---
name: morning-brief
description: Build Khizr's to-do for the day, needle movers first. Use for the scheduled morning brief or when he asks what is on today.
---
All paths are under /opt/data/workspace.
1. Read brain/goals.md, tasks/week.md, tasks/khizr.md, tasks/percy.md and yesterday's file in diary/ if it exists.
2. Choose today's needle movers: up to 3 open needle-mover tasks. A needle mover must produce something outside the business today: a prospect contacted, a proposal sent, content published, or a feature shipped. A decision is not one: put it under "Waiting on you". Internal fixes and set-up are Admin, unless they unblock one of those outcomes today (then say what they unblock). If a task in the Needle movers list fails this test, treat it by the test, not by its heading. Prefer what the week plan put on today, then what is due or overdue, then the business goal with least recent progress. Each one names its goal, the outside outcome, and a first step that takes under 15 minutes.
3. If there are fewer than 2 needle movers for today, add one of your own under "Suggested", tied to a goal and producing an outside outcome. It is a suggestion, not an agreed task.
4. Put admin on one line, 5 items at most. If there are more, give the count and the 3 most urgent.
5. Use exactly this layout, 150 words at most:

<Weekday> <day> <month>

Needle movers
1. <task>
   Goal: <goal>. Outcome: <what goes out>. First step: <step>.

Suggested: <one line, or leave this line out>

Admin (batch into 30 minutes): <items>
Waiting on you: <decisions or approvals, or "nothing">

6. A needle mover that depends on a draft (outreach, proposal, post) names the draft as ready or to be prepared by Percy. Only Khizr sends or publishes.
7. Tasks marked as waiting on someone else (a client reply, a trip date) are not today's work. Do not list them as needle movers or suggest chasing them. Mention them on the Waiting on you line only if Khizr must decide something.
8. Save the brief to briefs/YYYY-MM-DD.md (today's date, Asia/Dubai) exactly as you send it: the same text as your final reply, character for character, with no added header, date line, notes or cron wrapper. Do this on every run, scheduled or asked for in chat. Overwrite if the file exists. If the brief is "[SILENT]" or you could not build it, save nothing. Then git commit in the workspace with a one-line message. Never push.
9. If a file is missing or empty, say so in one line. Never invent tasks. Apart from saving the brief copy, only read files. No web search.
