# Deliverability check before the first outreach email

Gate: the default is to hold outreach until SPF passes and DKIM passes on the persept.ai domain itself. It is a check, not a hard prerequisite: Khizr has ruled that DKIM does not block a handful of personal, hand-sent emails. When he says so, drop it from the send task, keep the re-test as a separate dated admin item before any larger batch, and state the spam-folder risk once in the reply (DMARC failure can land mail in spam). Do not keep treating it as a blocker after he overrides it.

## Read the public DNS (no login needed)
When dig and nslookup are not installed, query Cloudflare DNS over HTTPS from execute_code with urllib: GET https://cloudflare-dns.com/dns-query?name=<name>&type=<MX|TXT|CNAME> with header accept: application/dns-json. Read the Answer list.
- MX shows the mail provider (aspmx.l.google.com means Google Workspace).
- TXT on the bare domain shows SPF (Google: v=spf1 include:_spf.google.com ~all).
- TXT on <selector>._domainkey.<domain> shows DKIM (Google selector: google).
- TXT on _dmarc.<domain> shows DMARC. No answer means none published.
Do not write key values into any file. A published record only proves the DNS side.

## Prove signing with a real test
Khizr sends a test from khizr@persept.ai to a personal Gmail, opens Show original and reads the SPF, DKIM and DMARC lines.
- DKIM PASS with domain persept.ai is the goal.
- DKIM PASS with a domain ending gappssmtp.com is Google's default key. Custom signing is not on. In Google Admin: Apps, Google Workspace, Gmail, Authenticate email, pick the domain, Start authentication. It can take hours, up to 48. Then re-test.
- If DMARC still fails after that, ask for the Authentication-Results header lines from Download Original. Do not guess the cause from the summary alone.
- Tick the DKIM task only after he reports a clean pass.

## Gmail connector gate (drafts and send tools)
- List the connector's tools with tool_search and read manage_connections status. Do not run a tool just to learn what it does.
- Per-tool switching is done by Khizr in the connector settings, not through manage_connections. After he says it is done, confirm that disabledTools lists both send tools (SEND_EMAIL and SEND_DRAFT).
- Never run a send tool on your own. Only a draft tool (CREATE_EMAIL_DRAFT) may put a message in his Drafts folder, and only when he asks, once both send tools show as disabled.
- Putting drafts in his Drafts folder (when he asks): call GET_PROFILE first and confirm the address is the persept.ai mailbox, because the connector label is not the address. Then one CREATE_EMAIL_DRAFT per email with the subject and body copied literally from the outreach file (do not regex-split the file, subjects get mangled). Leave the recipient empty when no address has been found, and never guess one. Set include_signature to false when the body already has its own sign-off, or it prints twice. Add a diary line, and remind him that sending still waits for the DKIM pass.
- If he asks for a send test, make one call to his own address and report the exact error code and message. A failure is not proof of the cause. Say what the error does and does not show, and ask him to check his inbox, Sent and spam, because there is no tool to read the inbox.

## Order
SPF and DKIM first. DMARC (start with a monitoring policy) after both pass. A separate outreach domain for automated sending needs weeks of warm-up and is a later task.
