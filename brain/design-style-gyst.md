# GYST design style

Paste this whole file into every GYST design brief. Taken from the GYST repo (/opt/data/repos/gyst), mainly `src/styles/globals.css`, `tailwind.config.ts`, `src/lib/fonts.ts` and `src/components/landing/*`. Read 16 Dec 2026.

GYST has two looks. The landing page is loud: cream paper, ink, big uppercase type, yellow blocks. The signed-in app is quieter: shadcn tokens, dark by default, one yellow accent. Use the landing look for anything public. Use the app look for product screens. Both share one yellow and one ink.

## Feel
Landing: bold, punchy, a bit cheeky. Uppercase headlines, tight type, full-width yellow bands, hairline rules. Paper and ink with one yellow.
App: calm and tidy. Dark by default, light available. Yellow only for the main action and focus.

## Colour
- Brand yellow: #FDC91B. Text on yellow: #14181A (app) or #0C0C0C (landing). Small yellow text on paper: #8A6400. Soft yellow wash: rgb(254 248 224).
- Landing page: #F5F4EF (warm cream). Results band: #ECEBE5. Image wells: #F2F1EC. Cards: white. Ink: #0C0C0C. Body greys: #3A3934, #55544D, #6A6961. Muted: #85847D.
- Landing lines: hairline rgba(23,20,15,0.13), outline rgba(23,20,15,0.25), button outline rgba(23,20,15,0.3).
- Landing greens: #2F6A1F for "Verified", #2FB45A for a live dot.
- App light: background #FBFBF9, text #14181A, border #E4E4E7, input border #D6D8DA, muted text rgb(100 104 102).
- App dark (the default): background #0C0F0D, card rgb(22 26 23), text #F4F4F5, border rgb(40 44 41), muted text rgb(158 163 160).
- Onboarding (dark): card #161A17 with border #282C29, input #0F1210, secondary text #A8ADAA, button hover #FFD84D.
- Auth pages: page #FAFAF7, ink #14181A, dark side panel #14181A, input border #DAD8CF.
- Status colours (app): destructive #DC2626, success #059669, warning #D97706, info #0284C7. Lighter versions in dark.
- Kanban stages: saved #9AA09C, materials #38BDF8, outreach #A78BFA, applied #FDC91B, interviewing #F59E0B, offer #34D399, rejected #F87171.
- No blue buttons. No gradients (none found in the repo).

## Type
- Sans: "Neue Haas Display" (local files in `public/fonts`), then -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif. Weights 100, 300, 400, 500, 700. App headings are weight 700, tracking -0.02em, line height 1.1.
- Landing headlines: Outfit, weights 800 and 900, UPPERCASE, line height 0.84 to 0.88, tracking -0.05em. Hero H1 `clamp(30px, 10vw, 128px)`. Section H2 `clamp(38px, 6.4vw, 72px)`.
- Mono for small labels and the one-time code input: Geist Mono, weights 400 and 500. Eyebrows are uppercase, 0.75rem, tracking 0.08em.
- Landing labels are written in brackets, for example "(How it works)", 12px, uppercase, tracking 0.08em.
- Landing body 17px, line height 1.5. App body line height 1.6.
- App scale: h1 `clamp(1.875rem, 1.35rem + 2vw, 2.5rem)`, h2 `clamp(1.5rem, 1.2rem + 1.2vw, 1.875rem)`, h3 1.25rem. Display text up to 4.5rem.

## Shape
- App radius base 10px. Cards 14px (shadcn `rounded-xl`), inputs and buttons 10px (auth and onboarding), dark auth panel 24px.
- Landing: buttons 6px, cards 14px, image wells 8px, pills fully round.
- Landing card: white, 1px hairline border, no shadow. The pricing card has a 1.5px #0C0C0C border.
- Landing primary button: yellow #FDC91B on ink, 13px, weight 700, uppercase, tracking 0.08em, padding 16px 24px. Hover drops opacity to 0.88.
- Nav button: ink pill with a small yellow dot, 12px uppercase.
- Landing chip: 11px, uppercase, tracking 0.06em, 1px border, fully round.
- App button: yellow fill, 14px text weight 500, heights 32, 36 and 40px. Variants: outline, secondary, ghost, link, destructive.
- App input: 40px high, 10px radius, 1px border, yellow focus ring.
- App shadows are soft and cool: small `0 1px 2px rgb(20 24 26 / 0.05)`, large `0 8px 10px -6px` plus `0 20px 32px -8px` at 0.12. Focus ring `0 0 0 3px rgb(253 201 27 / 0.35)`. Selection is yellow at 30%.

## Motifs
- Full-width yellow bands: the ticker and the control band.
- The "*" in "Sh*t" is a yellow asterisk drawn as a mark. It is the logo's key detail.
- Bracketed labels, uppercase, tight headlines.
- Big step numbers outlined in ink with a 1.5px text-shadow outline.
- A scrolling ticker with a small star separator.
- Product screens carry a faint woven grid and paper grain. Grid lines about 2% opacity, grain at 5% (9% in dark).
- Icons: Phosphor Icons, duotone, size 20. (`components.json` says lucide. The app uses Phosphor.)
- A small mascot appears in onboarding.
- A card turned -2.5 degrees as a "note" on the showreel.
- Motion: reveal is a fade plus 20px rise, 0.6s, cubic-bezier(0.22, 1, 0.36, 1), once. Onboarding steps 0.4s ease-out with an 8px move. Sticky bar 300ms. Hover 150ms. Ticker 42s linear. Respect reduced motion.

## Layout
- Landing max width 1320px, side padding 24px (16px in the hero). Section padding `clamp(72px, 10vw, 120px)` top and bottom. Mobile breakpoint 761px.
- Auth: form column max 400px, padding `clamp(20px, 4vw, 48px)`, dark panel from the large breakpoint up.
- Dashboard: sidebar from the medium breakpoint, fixed bottom nav on mobile. Standalone pages max 3xl.
- One clear focal item per screen. Yellow marks the one thing to do.

## Notes for the designer
- This is not the Persept look. Persept is warm bone with clay. GYST is cream with yellow and ink.
- Persept notes golden yellow #FDC91B with #8A6400 for small text on GYST items. That matches the repo.
- `docs/design-system.md` (225 lines) exists in the repo. It was not compared with the code.
- Not found: gradient tokens, a logo wall, and any Tailwind v4 config.
