---
surface_class: product
---

## Brief

Surface: product UI — support dashboard
Job: see the oldest open ticket and open it
Constraint: the existing table component
Falsifier: the oldest open ticket is not visible without sorting at 1280×800

## Mode

update — entered at tokens

## References

none found
Searched: Refero "support queue dashboard", Mobbin "ticket aging": no per-queue age view in the results

## Markers

npx sheleg-design-skill --lint evals/render/sample/product-dashboard @ 0000000 — 0 S1, 0 S2, 0 S3, 0 waived

## Verdict

Decision: accept
Iteration: 1 of 5
Director: Claude Opus 5.5
Generator: anthropic/claude-opus-5.5
Judges: blind, given the render, the brief and the criteria
- google/gemini-4-carbon | 0.80 | first screen reads at phone width
- openai/gpt-6-astra | 0.77 | rhythm holds
- moonshot/kimi-k3 | 0.79 | contact reachable
Disputed: none
Checklist:
- TTFB: pass, 250 ms
- FPS: pass, 60 on a mid phone
- Low-end: pass, no scene, static panels
- Reduced motion: pass, second capture static
- Contrast: pass, 7.0:1 on the panel background
- Mobile: pass, the table scrolls in its box at 390 px
- OG variants: n/a, signed-in dashboard never shared as a link
- OG platforms: n/a, signed-in dashboard never shared as a link
- SEO and AEO: n/a, signed-in dashboard no crawler reaches
- Tokens: pass, lint 0 S1
Hero: kept, the header unchanged

## Open

Whether age counts business hours.
