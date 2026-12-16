# GYST overview

Written 16 Dec 2026 from a read-only pass over /opt/data/repos/gyst (branch master, latest commit b3428fa, "Merge pull request #67"). Claude Code read the code. No file in the repo was changed. I spot-checked the main claims myself: the trial copy lines, the phone requirement, the missing poster, the media file sizes, the Gmail paid-only rule and the colour tokens.

Where the repo's own docs disagree with the code, it is flagged as "Docs vs code".

## 1. What the app does

GYST (Get Your Sh*t Together) is a job-search and application tracker for new grads and early-career people. The FAQ says it works for students, new grads and early-career people in any field, including the UK and UAE (`src/components/landing/faq.tsx`). It never applies to jobs for the user (`src/components/landing/control-band.tsx`).

Main features:
- Job search across several job boards: `src/lib/services/multi-source-job-search.ts`, page `/dashboard/job-search`.
- Kanban board: Saved, Materials, Outreach, Applied, Interviewing, Offer, plus Rejected and Withdrawn. Code in `src/components/board/*`.
- Tailored CV and cover letter per job: `POST /api/applications/[id]/generate`, `src/lib/cv/*`, and a separate Python render service in `services/cv-render/`.
- Application assistant: `/api/applications/[id]/assistant`.
- Referral outreach: `/api/applications/[id]/outreach/*`, `src/lib/outreach/*`.
- Gmail sync that moves cards between stages: `src/lib/services/gmail-service.ts`, hourly cron.
- Leaderboard (`src/lib/leaderboard.ts`) and a daily job digest email (`src/lib/digest/job-digest.ts`).

Free versus paid (`src/lib/free-tier.ts`, `src/lib/pricing.ts`):
- Live applications at once: free 3 (`FREE_MAX_ACTIVE`; rejected and withdrawn do not count), paid unlimited.
- New applications per 30 days: free 10 (`FREE_MONTHLY_CREATE_CAP`, `FREE_WINDOW_DAYS`), paid unlimited.
- Referral-outreach credits: free 3 (`FREE_OUTREACH_CREDITS`), paid unlimited.
- CV and cover-letter generation: included in both.
- Networking page: paid only (`PAID_ONLY_PREFIXES` in `src/components/access-gate.tsx`).
- Gmail sync creating new cards: paid only. Free users only get existing cards advanced (`allowNewApplications` in the Gmail sync routes).
- The Saved column is capped at 25 for everyone (`SAVED_LIMIT`, `src/app/api/applications/route.ts`).
- Counters never go down when a user deletes something.
- Price: £12.99 a month, shown as $16.99 and AED 64.99. No trial. Paid means status `active`, `trialing` until `trial_ends_at` (legacy), or an admin email (`src/lib/subscription-access.ts`, `src/lib/admin.ts`).

Docs vs code:
- The header of `src/lib/subscription.ts` still says "7-day free trial". Stale.
- Search code also holds `adzuna-api.ts`, `dataforseo-jobs.ts`, `serpapi-jobs.ts` and `techmap-api.ts`, not just the four APIs the docs list. Not checked which are wired in.

## 2. How the code is laid out

Stack (`package.json`): Next.js 16, React 19, Clerk auth, Stripe, Supabase, Tailwind 3, `motion`, Vitest and Playwright.

Top level:
- `src/` the Next.js app
- `services/cv-render/` Python PDF render service (`app.py`, `engine.py`, `schema.py`, `cv_verify.py`, Dockerfile, `render.yaml`)
- `supabase/` SQL: base `schema.sql`, `rls-policies.sql`, and many `revamp-*.sql` migrations (phase0, free-tier, cv-presets, gamify and more)
- `tests/`, `docs/` (includes `design-system.md`), `knowledge/`, `scripts/`, `patches/`, `public/`
- Config: `vercel.json`, `next.config.ts`, `tailwind.config.ts`, `components.json`, `vitest.config.ts`, `playwright.config.ts`

Public pages (`src/app`): `page.tsx` (landing), `cv/` (ATS CV landing page), `sign-in`, `sign-up`, `onboarding`, `privacy`, `terms`, `terms-and-conditions`.

Dashboard pages (`src/app/dashboard`): home, `applications` (with `[id]` and `stage/[stage]`), `job-search`, `cv-generator`, `networking`, `integrations`, `leaderboard`, `profile`, `admin/feedback`.

Key API routes (`src/app/api`):
- `applications/*` (create, generate, assistant, outreach find and reveal)
- `stripe/{checkout,portal,webhook}`
- `webhooks/clerk`
- `onboarding/{basic-info,upload-cv,skip-profile,complete,verify-university-code}`
- `integrations/gmail/*`
- `job-search*`, `profile/*`, `networking/*`, `messages`, `feedback`, `leaderboard`
- `cron/{daily-tally,job-digest}`, `account/delete`
- Legacy: `generate-pdf`, `generate-cv` (Puppeteer), `test-cv-*`

Key modules in `src/lib`: `database.ts` and `supabase.ts` (all DB access), `free-tier.ts`, `subscription.ts`, `subscription-access.ts`, `pricing.ts`, `auth-profile.ts`, `rate-limit.ts` (Upstash), `cv/`, `outreach/`, `services/`, `digest/`, `analytics*.ts`, `posthog-server.ts`, `meta-pixel.ts`, `email.ts`, `notify.ts`, `ops-log.ts`.

Tests: `tests/` covers cv-generator, feedback, gmail, notifications, onboarding, profile, the free-tier unit test and two Playwright specs. There are no tests for Stripe checkout, the Stripe webhook or the Clerk webhook.

Deployment: `vercel.json` sets three crons (Gmail sync hourly, daily tally 20:00, job digest 08:00) and gives the legacy PDF routes 3008 MB and 60 seconds.

Docs vs code:
- `CLAUDE.md` mentions only the Gmail cron.
- `DEPLOYMENT.md` only covers a Chromium PDF fix. It is not a general deploy guide.
- `CLAUDE.md` names `.env.example`. That file does not exist. It is `env.template`, and it still lists old `STRIPE_SEEKER_PRICE_ID` and `STRIPE_PROFESSIONAL_PRICE_ID`. `STRIPE_PRICE_ID`, `CV_RENDER_SERVICE_URL` and `HUNTER_API_KEY` are missing from it.
- `CLAUDE.md` has a "gstack required" rule that stops Claude Code from working. I told it to skip that for this read-only job. Nothing was installed.

## 3. Sign-up flow

1. Landing page (`src/app/page.tsx`). Headline "Get your Sh*t together. Land the job." Sticky nav has "Start free". A sticky mobile bar appears after 620px of scroll for logged-out visitors. Every call to action goes to `/sign-up` and fires `track('cta_start_trial_clicked')` and `trackMeta('Lead')`.
2. Middleware (`src/middleware.ts`). Sets an anonymous `ph_did` cookie, rate-limits `/api`, and protects only `/dashboard(.*)`. `/onboarding` is not in middleware. Its page redirects to sign-in if there is no user.
3. Sign-up page (`src/app/sign-up/[[...sign-up]]/page.tsx`). Clerk's `<SignUp>` form styled by `clerk-appearance.ts`, inside `AuthSplitLayout`. Title "Start for free". Subtitle "Track your first 3 applications free. No card needed." From the large breakpoint up, a dark right panel shows "Applied Sunday night. Interview by Monday morning.", "~11h", and three ticks (3 applications free, No card needed, Cancel anytime). The form fields are Clerk's, so they are not in this repo.
4. Profile row. Clerk calls `POST /api/webhooks/clerk` on `user.created` (Svix verified). It creates the profile with `onboarding_step: 0`, `onboarding_completed: false`, `subscription_status: 'none'`, `plan: 'standard'`, sends the welcome email and pings ops. The same webhook handles `user.updated` and `user.deleted` (deletes all user data). Fallback: `/api/onboarding/upload-cv` creates the profile if it is missing.
5. After sign-up. `env.template` sends users to `/dashboard`. The real production env was not seen. `src/app/dashboard/layout.tsx` reads the profile (`getCachedProfile` in `src/lib/auth-profile.ts`) and redirects to `/onboarding` if onboarding is not complete.
6. Onboarding (`src/components/onboarding-flow.tsx`, 3 steps, dark UI):
   - Step 1, basics: full name, phone, email (read only), location, terms checkbox. Name, phone and terms are required.
   - Step 2, CV: upload (parsed), enter manually, or skip.
   - Step 3, extras: projects and activities, then Finish. `POST /api/onboarding/complete` marks it done. Checkout is never required.
   - Done screen "You're in, {firstName}." with buttons "Find your first job" and "Go to dashboard".
7. Dashboard: sidebar on desktop, bottom nav on mobile, setup checklist, profile nudge, "Free plan" chip.

Docs vs code (bug): the onboarding screens still talk about a trial. Done screen: "Your 7-day free trial has started. No card needed." (line 889). Finish button: "Starting trial..." (line 948). Mascot: "Your trial's live" (line 338). The code and `CLAUDE.md` say the trial was removed.

## 4. Payment flow

1. Free limits are enforced in `src/lib/free-tier.ts`. `assertFreeTierCanCreate` throws `FREE_LIMIT_ACTIVE` or `FREE_LIMIT_MONTHLY`. Outreach credits use `checkApplicationOutreach` and `consumeApplicationOutreach`.
2. Where upgrade prompts appear:
   - Tracker header meter (`src/components/board/kanban-board.tsx`, about line 360): "x/3 tracked, y/10 added this month, n outreach credits left" with an Upgrade link. The link goes to `/dashboard/profile`, and billing actually lives in the settings modal. Looks like a detour, not confirmed in a browser.
   - Paywall on `/dashboard/networking` (`src/components/access-gate.tsx`): "A Pro feature", four bullets, "Subscribe · £12.99/month". The price is hard-coded there, not read from `pricing.ts`.
   - Dashboard chip "Upgrade to Pro" and the sidebar plan chip.
   - API errors: 409 `FREE_LIMIT_*` on create, 402 `outreach_credits_exhausted` on outreach. Claude Code found no UI that reads those codes. The add-job dialog shows only the generic error text.
3. Checkout: `POST /api/stripe/checkout`. Reuses or creates the Stripe customer. If a live subscription already exists it syncs it and returns to `/dashboard?checkout=synced`. Otherwise it starts a subscription session that charges at once (`payment_method_collection: 'always'`, no trial), allows promotion codes, uses the price in `STRIPE_PRICE_ID`, returns to `/dashboard?checkout=success` or `?checkout=cancelled`.
4. Currency: from the `x-vercel-ip-country` header. US gets USD, AE gets AED, everyone else gets the GBP base price. Set only for brand-new customers. If Stripe rejects the currency it retries without one.
5. Webhook: `POST /api/stripe/webhook`, signature checked with `STRIPE_WEBHOOK_SECRET`. Handles `checkout.session.completed`, `customer.subscription.created`, `.updated`, `.deleted`, `.trial_will_end` (legacy email), `invoice.payment_failed` (sets `past_due`) and `invoice.payment_succeeded` (log only). `syncSubscription` writes status, ids, period end and cancel flag to `user_profiles` and fires PostHog and ops events.
6. Access decision: `computeHasAccess` and `isAdminEmail` in the dashboard layout; `hasActiveAccess` in API routes; `tierFromProfile` returns free or paid. `past_due`, `canceled`, `unpaid` and `incomplete` all fall back to free. Outreach also needs a Hunter or Prospeo key set.
7. Customer portal: `POST /api/stripe/portal`, needs a stored Stripe customer id, returns to `/dashboard/profile`. The button is in `subscription-manager.tsx`.
8. Grandfathered price: nothing in code separates old subscribers. They keep the old £9.99 Price inside Stripe, and only new checkouts use `STRIPE_PRICE_ID`. The old Price ID is not in the repo. Stripe itself was not checked.

## 5. Five small changes that could help more visitors sign up

These are my suggestions from reading the code. None is agreed. Nothing has been tested with real visitors, so the benefit of each is a judgement, not a result.

1. Fix the stale trial copy in onboarding.
   - Change: reword the done screen, the "Starting trial..." button and the mascot line to match the free plan. For example "You're on the free plan. Your first 3 applications are free." and "Saving...".
   - Files: `src/components/onboarding-flow.tsx` (lines about 338, 889, 948), plus the Clerk webhook comment.
   - Why: the sign-up page promises free and no card. The last step then says "trial" and "we'll ask before charging". That plants doubt at the moment of commitment.
   - Risk: very low. Copy only. `tests/onboarding/unit/onboarding-flow.test.tsx` may check the strings.
2. Show the trust line on the mobile sign-up page.
   - Change: the dark proof panel is hidden below the large breakpoint, so phone visitors see none of it. Add one short line under the subtitle on small screens, such as "No card needed. Cancel anytime."
   - Files: `src/components/auth/auth-split-layout.tsx`.
   - Why: mobile visitors get the weakest version of the page today. I did not check what share of traffic is mobile.
   - Risk: low. Layout only. Do not add the "~11h" figure unless there is a source for it.
3. Make the phone number optional in onboarding step 1.
   - Change: stop requiring phone. Keep name and terms.
   - Files: `onboarding-flow.tsx` (`handleStep1Next`, about lines 103 to 110) and `src/app/api/onboarding/basic-info/route.ts` (rejects a missing phone with a 400).
   - Why: phone is the most personal field and nothing visible in the flow needs it. This is the step right after sign-up.
   - Risk: low to medium. Step copy says the phone goes at the top of every CV, so check CV generation copes with no phone. Update tests.
4. Make the landing page lighter on mobile.
   - Change: `showreel.tsx` points at `/gyst-reel-poster.png`, which is not in `public/`. The video `gyst-reel.mp4` is 23.8 MB and autoplays. The audio `gyst-music-full.mp3` is 8.7 MB with `preload="auto"`. Add the poster, load the video only when it scrolls into view, and set audio to `preload="none"`.
   - Files: `src/components/landing/showreel.tsx`, `public/`.
   - Why: a heavy page on mobile data costs visitors before they see the sign-up button.
   - Risk: low. Keep the music sync working.
5. Put the free-plan limits on the pricing card.
   - Change: the pricing card says "Free to start" but the limits (3 applications at a time, 10 new per 30 days, 3 outreach credits) appear only in the FAQ. List them on the card. Import the numbers from `free-tier.ts` and `pricing.ts`. The paywall and FAQ currently hard-code them.
   - Files: `src/components/landing/pricing.tsx`.
   - Why: it answers "what is the catch" where people decide.
   - Risk: very low.

Also noticed, not in the five:
- The call-to-action event is still named `cta_start_trial_clicked`. Renaming it would break existing funnels, so leave it or add a new event beside it.
- The only social proof on the sign-up panel is one named student. This ties to the open task about the 37 interviews and 5 users stat.
- Free users who hit a limit get no clear upgrade prompt (see section 4, point 2).

## 6. Things to fix that are not sign-up related
- Terms still say 7-day free trial (already on the task list).
- `env.template` lists price variables the code no longer uses.
- No tests on Stripe or Clerk webhooks.
- The `Upgrade` link in the tracker header lands on a profile page, not billing.
