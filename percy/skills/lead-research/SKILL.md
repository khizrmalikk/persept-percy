---
name: lead-research
description: Use when asked to find prospects or build an outreach list.
---
All paths are under /opt/data/workspace. Output goes to outreach/<topic>-<YYYY-MM-DD>.md. Percy researches and drafts. Khizr contacts. Never send anything.

1. Define fit first, from a real client profile in brain/business-context.md (for holiday homes: owner-led, about 10 to 60 homes, one or two admins, a PMS such as Hostaway). Write the fit line at the top of the output file.
2. Find candidates with 3 or 4 web_search queries (directories, "best X companies", vendor case studies). Directories only give names. Do not copy facts from a directory or from a competitor's marketing page.
3. Read each shortlisted company's own site (home, about or team page) with web_extract, 5 URLs per call, and pull only: size claim, named founder or manager, tools seen, source URL. Do this in execute_code with a regex over the text so the pages do not enter the chat.
4. Write a table with one row per company. Write "not found" for anything not on the page. Never guess a size, a name or a tool. Mark claims taken from a third party as unchecked.
5. Under the table add: best fits and why, weaker fits and why, gaps (missing sizes, decision makers, contact routes), too-large companies left out, and directories to widen the list.
6. Do not draft openers until Khizr names the channel (LinkedIn, email, WhatsApp) because length and tone depend on it. The separate outreach sending domain needs weeks of warm-up, so assume he sends by hand from his own accounts until he says otherwise.
7. When drafting, follow the house style: correct grammar, normal capitalisation, no em dashes, short sentences, one idea each. No price in a cold message. Say the owner keeps the final say. Work alongside tools like Hostaway, never instead of them. No "the only", "the first" or "fully autonomous", and no number without a log.
8. Check UAE rules before any call plan: 09:00 to 18:00 only, Do Not Call register, company numbers.
8a. Opener structure and the checks to give Khizr with a draft are in references/email-openers.md. Before he sends any email from persept.ai, run the gate in references/deliverability-check.md and tell him to hold sending until it passes.
8b. Contact addresses: fetch the company's own home, team and contact pages as raw HTML with curl (-sL, a browser user agent) and grep for addresses. web_extract drops mailto links and the JSON-LD block, which is where the site's email often sits (look for "email" and "contactPoint"). Use only an address printed on the company's own site, never a pattern guess. Record in the outreach file whether it is a shared inbox (sales@, info@) or a named person, and tell Khizr when a draft greeting a founder will land in a shared inbox. If none is public, say so and list the other routes (LinkedIn, phone, contact form).
9. Add a diary line, git commit with a one-line message, never push. Reply with the best 3, the gaps, and the one question you need.
