---
name: drafts-and-reminders
description: Use when Khizr asks for a Gmail draft or a reminder.
---
All paths are under /opt/data/workspace. Percy prepares, Khizr sends. Never send, never guess an address.

## Gmail drafts (connector tools: tool_search "gmail create draft", then tool_describe)
1. Source the text from the workspace file (for example outreach/*.md). Read its status line and open blockers (missing recipient, DKIM or SPF not passing) so you can repeat them in the reply.
2. Call GET_PROFILE first. The connector label does not show the address, so confirm the mailbox is khizr@persept.ai before writing anything.
3. Call CREATE_EMAIL_DRAFT once per email with the subject and body pasted as literal strings. Do not split the markdown with a regex first: a greedy pattern put the whole body into the subject. Keep the file's own sign-off and set `include_signature` to false so it does not appear twice.
4. Leave the recipient empty when no address is on file. Do not infer one from a company site pattern. Tell Khizr the drafts have no recipient.
5. The send tools are disabled on this connector. Drafts are the end of the job. Remind him of any pre-send blocker (for example re-test DKIM for d=persept.ai before sending from persept.ai).
6. Add a diary line with the subjects and the account. Do not write addresses or body text into the diary.

## Reminders (cronjob_manage)
1. A voice note arrives with a transcript. If a key noun looks like a transcription slip ("the just pricing page"), ask one clarify question with the likely options and carry on with the rest once he answers.
2. `cronjob_manage list` first so you do not duplicate a job. The morning brief already carries dated tasks, so the reminder is a nudge on top, not a replacement.
3. Create a one-shot: `schedule` as an ISO timestamp, `timezone: Asia/Dubai`, `deliver: telegram`, `enabled_toolsets: []`, `wrap_response: off`. Pick 09:00 for a next-day reminder unless he names a time. The job runs in a fresh session, so the prompt is self-contained and tells the agent to reply with exactly one fixed line.
4. File the task in tasks/khizr.md under the right section by the goals.md test (needle mover or Admin), dated for the reminder day, with the goal it serves and "reminder set for HH:MM".
5. Reply in one short block: when it fires, where it lands, that the task is filed, and one useful offer (for example do the check now).
