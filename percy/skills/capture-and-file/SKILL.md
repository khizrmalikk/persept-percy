---
name: capture-and-file
description: Use when Khizr shares a brief, doc, goal or update.
---
All paths are under /opt/data/workspace. Apply when he shares a document, states a target, or reports a change of fact.

1. Save the original under docs/ with a topical, dated name. Read PDFs with python (pypdf), globbing the file name inside python, because read_file can fail on accented file names. For a live web page, save a text snapshot by calling web_extract inside execute_code and writing the result straight to docs/<page>-snapshot-<date>.md, so the page text never has to pass through the chat.
2. Write a short summary into brain/ (business-context.md for status, pricing and rules, people.md for people). Append later updates under one "Updates" heading with the date. Edit a line in place when a fact changes. Do not stack contradicting lines.
3. Ideas and possible ventures go to brain/ideas.md, one line each with the reason it might matter. Do not move them into goals.md.
4. Sort tasks with the goals.md test: needle movers put something outside the business that day. Decisions go under "Waiting on you". Blocked on a third party is "waiting on <name>". Internal fixes go under Admin. Due dates you pick are suggestions, so say so. When he says to mark something done and wording is loose, match the single closest open task and name it in the reply.
5. Goals.md changes: edit only what Khizr stated or asked for, and say which lines changed. Re-read the file before editing. If something he asked to remove is not there, say so instead of reporting it removed. Convert a target into plain arithmetic (clients at a price, users per week, users needed given short subscriber lifetimes). If a unit is ambiguous (signed-up or paying, setup or monthly fee, which price), write the target as he said it and ask one clear question.
6. Compare every figure in a new document against what is on file (prices, unit counts, scope, dates). List the differences for Khizr and mark the older source as superseded only when he confirms. Never merge them silently.
7. For his own sites, a direct fetch can be blocked as an internal address. Retry the direct fetch once. If it is still blocked, use web_search for the page and say the read came from search snippets, then re-read directly later and fix any line that came from snippets only.
7a. When he shares his own live pages (site, landing pages, deck), audit them against the rules in brain/business-context.md and list the hits: numbers with no log behind them, outcome claims ("get hired", "interview by Monday"), agents or tools that no longer exist, prices that differ from other pages or offers, sample data that looks like a real client. Report them as questions for him. Never edit his pages and never decide which price is current.
7b. When a brief refers to a document you were not given (for example "the July research"), say that the only source is the brief's line and quote it. Do not call it a file or ask him to find it as if it exists. If he drops it, proceed with fresh work and do not raise it again.
8. Add a line to diary/<today>.md, then git commit in the workspace with a one-line message. Never push. Never store secrets.
9. Reply in short form: what was filed, what conflicts you found, what you need from him.
