# Khizr's tasks
Format: - [ ] YYYY-MM-DD · task · goal it serves
Three sections only: Needle movers, Waiting on you, Admin. Dates Percy picked are suggestions.

## Needle movers
Work that puts something outside the business that day.
- [ ] 2026-12-16 · send the message to uncle (PwC partner) asking for intros to holiday home operators and, if he thinks it is time, advisers or investors. Draft in outreach/uncle-pwc-intro-request-2026-12-16.md. Khizr sends · Grow the business
- [ ] 2026-12-21 · send the first two operator emails (Cosmica, Aurora). Drafts ready in outreach/emails-cosmica-aurora-2026-12-15.md. Needs DKIM passing first (slipped from 17 Dec) · Grow the business (slipped from 18, 19 and 20 Dec)
- [ ] 2026-12-21 · send the next batch of operator emails once Percy has drafts and contact addresses (slipped from 17 Dec) · Grow the business (slipped from 18, 19 and 20 Dec)
- [ ] 2026-12-21 · check the GYST pricing page on startgyst.com (reminder set for 09:00) (slipped from 17 Dec) · Grow GYST (slipped from 18, 19 and 20 Dec)
- [ ] ongoing · GYST content published, and track paying users towards the target and how many connect Gmail · Grow GYST / personal brand

## Waiting on you
Decisions, and things blocked on someone else.
- [ ] undated · Cove Rotana trip delayed, no date. Ask uncle for a new date, then reschedule the executive conversation · Grow the business
- [ ] waiting on Chris · after he replies: decide whether to offer a December build with payment deferred until live · Grow the business
- [ ] waiting on Chris · after he replies: confirm he reviewed the agreement, and put setup fee and price hold in writing · Grow the business
- [ ] 2026-12-17 · decide whether the 37 interviews / 5 users stat and the testimonial on startgyst.com stay as written · Grow GYST
- [ ] 2026-12-17 · confirm whether the "Persept runs on Persept" numbers on persept.ai have a log, or edit them out · Grow the business
- [ ] 2026-12-17 · set the GYST ad budget cap and a stop rule · Grow GYST
- [ ] 2026-12-17 · decide whether Percy also fixes 4 more in-app strings that say "subscription or trial" (add-job-dialog, materials-panel, cv-generator/types, job-search-client line 271). Asked 16 Dec, no answer yet · Grow GYST

## Admin
- [x] 2026-12-15 · set up Percy phase 1
- [x] 2026-12-16 · review the morning brief
- [x] 2026-12-15 · add the SPF record for persept.ai · Grow the business
- [ ] 2026-12-21 · DKIM for persept.ai (slipped from 16 Dec): test on 16 Dec showed SPF pass, DKIM signed by Google's default domain (not persept.ai), DMARC fail. Khizr started authentication in Google Admin on 16 Dec. Re-test and look for d=persept.ai. Unblocks the first operator emails (slipped from 17 Dec) · Grow the business (slipped from 18, 19 and 20 Dec)
- [x] 2026-12-16 · fix stale 7-day trial copy in GYST onboarding (merged as PR #68) · Grow GYST
- [ ] 2026-12-16 · align GYST Terms (7-day free trial) with the site (free plan, 3 applications, no card, 12.99 GBP/month), and check Stripe matches. Other stale trial copy: welcome email, job search state and subscription manager fixed on branch percy/trial-copy-email-and-app (pushed 16 Dec, commit 3d04c17, PR to open). Still open: privacy page, trial-ending email (left alone on purpose, see src/lib/email.ts) · Grow GYST
- [ ] 2026-12-21 · find email addresses for Francesco Taiano (Cosmica) and David Sipos (Aurora). Gmail drafts for both are in khizr@persept.ai with no recipient (slipped from 16 Dec) (slipped from 17 Dec) · Grow the business (slipped from 18, 19 and 20 Dec)
- [ ] 2026-12-16 · phase 2: identity file, workspace to private GitHub repo, morning brief and end-of-day jobs, Claude Code on VPS · Percy build
- [ ] 2026-12-16 · update house style in Percy's identity (runbook 60 still has the old lowercase style) · Percy build
- [ ] 2026-12-21 · check API spend (day 3) · Percy build (slipped from 18, 19 and 20 Dec)
- [ ] 2026-12-21 · start GYST Google verification for Gmail access before the 100-user cap (not started; the verification Khizr did on 16 Dec was for DKIM) · Grow GYST (slipped from 18, 19 and 20 Dec)
- [ ] 2026-12-21 · finish the Whole 9 Yards design canvas, then hand to Claude Code · Other ventures (slipped from 19 and 20 Dec)
- [ ] 2026-12-22 · check API spend (day 7) · Percy build
- [ ] 2026-12-23 · move Hermes web app behind Tailscale, close ports 80 and 443, switch SSH to key · Percy build
- [ ] 2026-12-23 · set up separate outreach sending domain with DMARC (warm-up lead time before phase 3) · Percy build
