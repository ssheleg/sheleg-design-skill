---
surface_class: internal
---

## Brief

Surface: internal admin — the job queue
Job: find a stuck job and retry it
Constraint: the existing admin shell
Falsifier: a stuck job is not distinguishable from a running one without opening it

## Mode

audit — a11y, verify, visual-qa, speed

## Markers

npx sheleg-design-skill --lint admin @ 0c1d2e3 — 0 S1, 1 S2, 0 S3, 0 waived

## Verdict

Decision: accept
Iteration: 1 of 5
Director: Claude Opus 5.5
Generator: anthropic/claude-opus-5.5
Judges: blind — saw the render, the brief and the criteria, not the generator
- google/gemini-4-carbon — 0.80 — density fits the task
- openai/gpt-6-astra — 0.77 — focus order sane
- moonshot/kimi-k3 — 0.79 — contrast holds
Disputed: none
Checklist:
- TTFB: pass — 240 ms
- FPS: pass — 60 on a mid phone
- Low-end: pass — no scene, static panels only
- Reduced motion: pass — captured, nothing moves
- Contrast: pass — 7.2:1 on the panel background
- Mobile: pass — the table scrolls inside its box at 390 px
- OG variants: n/a — internal tool behind sign-in, never shared as a link
- OG platforms: n/a — internal tool behind sign-in, never shared as a link
- SEO and AEO: n/a — internal tool behind sign-in, no crawler reaches it
- Tokens: pass — lint 0 S1, no raw values
Hero: kept — no hero on an internal screen, the header stays

## Open

Nothing on visuals; the retry policy is a backend decision.
