# Persept design style

Paste this whole file into every design brief. Taken from the live persept.ai CSS.

## Feel
Warm, calm, editorial. Paper and ink, not a grey admin panel. Generous space, few colours, one accent.

## Colour
- Page: #f7f2ea (warm bone). Alt surface: #efe8dc. Wells and chips: #e7ddcc.
- Text: #17140f (espresso). Secondary: #5c554a. Muted labels: #948b7c.
- Accent: #cf5a34 (clay). Small accent text on paper: #8f3a1f.
- Hairlines: rgba(23,20,15,0.13). Strong: rgba(23,20,15,0.28).
- Never pure white, pure black, blue buttons or grey backgrounds.
- GYST items use golden yellow #fdc91b, with #8a6400 for small text.

## Type
- Sans: "Neue Haas Grotesk Display", "Helvetica Neue", Helvetica, Arial, sans-serif. Weight 500 for headings, tight tracking (-0.01em), line height 1.05 to 1.2.
- Mono for small labels, dates and numbers: "Geist Mono", ui-monospace, "SF Mono", monospace. Uppercase, 0.72rem, letter-spacing 0.08em, muted colour.
- Body 1rem, line height 1.5.

## Shape
- Radius: cards 16px, large panels 24px, inputs 10px, buttons and chips fully round.
- Card: page-colour background, 1px border rgba(23,20,15,0.07), shadow 0 10px 26px -16px rgba(23,20,15,0.28). On hover it lifts 4px.
- Primary button: espresso pill with bone text. On hover it turns clay.
- Secondary button: transparent pill with a strong hairline border.
- Chip: #e7ddcc pill, 0.72rem, secondary text colour.

## Motifs
- A faint dot grid behind key areas, fading out from one focal point.
- Thin hairline rules between sections instead of boxes.
- A small clay dot for anything live or waiting.
- Motion: 180 to 320ms, cubic-bezier(0.22, 1, 0.36, 1). Move and fade only.

## Layout
- Max width 1344px, side padding 20 to 48px.
- One clear focal item per screen. Everything else is quieter.
