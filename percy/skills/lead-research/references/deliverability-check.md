# Deliverability check before the first outreach email

Gate: do not send any outreach until SPF passes and DKIM passes on the persept.ai domain itself.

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

## Order
SPF and DKIM first. DMARC (start with a monitoring policy) after both pass. A separate outreach domain for automated sending needs weeks of warm-up and is a later task.
