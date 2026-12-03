---
surface: spring-promo-story
surface_class: ad
---

## Brief

Surface: vertical story ad, 1080×1920
Job: a thumb-scrolling reader understands the offer in the first second
Constraint: the brand teal and the logo lockup
Falsifier: with the sound off, the offer is not readable before 1.0 s

## Mode

new — entered at references

## Taste

Take: receipt-paper texture from the subject; one large figure for the price
Ban: confetti bursts; floating phone mockups tilted at 30°

## References

- Monzo — https://monzo.com/ — take: the single-figure frame
- Revolut — https://www.revolut.com/ — take: product UI as the hero, not a mockup
- Cash App — https://cash.app/ — take: one colour field per frame
- Wise — https://wise.com/ — take: the price written as a sentence
- Mercury — https://mercury.com/ — take: restraint in the end card

## Markers

npx sheleg-design-skill --lint story @ 77aa001 — 0 S1, 0 S2, 1 S3, 0 waived

## Signature

What: the receipt prints the discount line
Where: frame two, 0.6–1.2 s
Why: the product prints receipts

## ADA

Profile: ad
Targets: Visuals and Graphics, Delight and Fun
G: 4 PASS / 0 FAIL / 0 N/A
J: NOT_ASSESSED — no labelled set yet
Safe zones: Stories top 250px and bottom 340px kept clear — checked on the placement overlay

## Verdict

Decision: accept
Iteration: 1 of 5
Director: Claude Opus 5.5
Generator: anthropic/claude-opus-5.5
Judges: blind — saw the render, the brief and the criteria, not the generator
- google/gemini-4-carbon — 0.80 — the product reads in one second
- openai/gpt-6-astra — 0.77 — safe zones respected
- moonshot/kimi-k3 — 0.79 — logo legible
Disputed: none
Checklist:
- TTFB: pass — 380 ms
- FPS: pass — 60 on a mid phone
- Low-end: pass — the scene drops to one layer
- Reduced motion: pass — captured, fades only
- Contrast: pass — 5.4:1 on the busiest band of the background
- Mobile: pass — action and contacts in screen 1
- OG variants: pass — 2
- OG platforms: pass — both read at 320 px
- SEO and AEO: pass — JSON-LD and the answer in served HTML
- Tokens: pass — lint 0 S1, no raw values
Hero: kept — the key visual unchanged

## Open

Whether the end card carries the store badge.
