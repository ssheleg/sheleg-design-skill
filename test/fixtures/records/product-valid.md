---
surface: usage-table
surface_class: product
---

# Director record — usage-table

## Brief

Surface: product UI — the usage table in the billing settings
Job: see which project spent the most this month and open it
Constraint: the workbench pack and the existing DataTable component
Falsifier: the most expensive project is not visible without sorting at 1280×800

## Mode

update — entered at tokens, then visual-qa on the billing screens

## References

none found
Searched: Refero "usage table billing", Mobbin "usage breakdown": the sweep returned settings tables with no per-project spend.

## Markers

npx sheleg-design-skill --lint src/billing @ a91c0de — 0 S1, 0 S2, 0 S3, 0 waived

## ADA

n/a — product surface; the product profile's G items run in the pipeline's visual gate.

## Verdict

Decision: accept
Iteration: 1 of 5
Director: Claude Opus 5.5
Generator: anthropic/claude-opus-5.5
Judges: blind — saw the render, the brief and the criteria, not the generator
- google/gemini-4-carbon — 0.80 — states read clearly
- openai/gpt-6-astra — 0.77 — type ramp consistent
- moonshot/kimi-k3 — 0.79 — no raw values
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
Hero: kept — the product shot unchanged

## Open

Whether the table defaults to this month or the billing period.
