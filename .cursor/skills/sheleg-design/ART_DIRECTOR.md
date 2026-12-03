# Art Director: the verdict every delivery ends on

A design delivery made with this skill is closed by one written decision of an
art director, and by nothing else. Green gates, a convincing screenshot or the
generator's confidence do not close it. The decision takes one of three forms:

- **accept**: the work ships as it is;
- **iterate**: the work goes round again, carrying directives;
- **reject**: the direction is dropped, with the reason.

Source: the owner's standing rule of 2026-12-01, which the agents database keeps
as rule R67 ([provenance](./KNOWLEDGE_PROVENANCE.md), row W13). This file is how
that rule reads inside this skill; when the two disagree, R67 wins and this file
is corrected.

## Contents

- How it joins the director's acts
- Seven working principles
- The loop
- The panel: who judges and who decides
- The delivery checklist
- Writing the verdict down
- Limits of the verdict

## How it joins the director's acts

[`CREATIVE_DIRECTOR.md`](./CREATIVE_DIRECTOR.md) sets the brief and the falsifier,
casts the tools, forks when a fork is real and measures alignment and quality.
Its fifth act produces evidence: Act 5's table, the render critique, the
[`ADA_RUBRIC.md`](./ADA_RUBRIC.md) score. The art director is the reader of that
evidence and the owner of the decision on it. The decision lands in the
director record's `Verdict` field
([`templates/director-record.md`](./templates/director-record.md)), and
`npx sheleg-design-skill --check-record <file>` checks its shape.

## Seven working principles

1. **Impression before explanation.** Whoever opens the first screen should be
   struck by it and curious; the argument, the story and the detail arrive in
   later layers. A lite mode trims effects but keeps the scale and the wonder.
2. **The hero image survives.** The work has one central image. Each round
   sharpens that same image; swapping it out takes a reason the art director
   writes down.
3. **Sharp controls, soft atmosphere.** Type and controls sit as a crisp layer
   above an atmospheric backdrop, legible over its noisiest region. Legibility
   is sampled on the rendered frame, not inferred from token pairs.
4. **The phone gets the better version.** Mobile is composed first and
   composed to be stronger; within two screens a visitor meets the hero, the
   primary action and the way to make contact.
5. **Speed belongs to the design.** Response time and frame rate have budgets;
   weak hardware gets a lighter scene; reduced motion is respected.
6. **The link preview is designed too.** Two OG images, each looked at in the
   size where people will see it.
7. **One token source per company.** Colour, type, spacing, radius and motion
   come from the company's brand pack, for every site the company runs.
   Hand-copied values do not count as tokens.

Discoverability (titles, descriptions, structured data, answers present without
JavaScript) is designed in from the first pass under the family's `seo-llmo`
rule; `/seo-aeo-audit` confirms it afterwards.

## The loop

1. **Start from one sentence.** Fill
   [`templates/one-prompt-brief.md`](./templates/one-prompt-brief.md) from the
   person's prompt. Their words override; silence takes the template's default.
   A missing goal, audience or contact becomes an open question that names the
   assumption in force, and work continues on that assumption.
2. **Build** through this skill's acts, with the brand pack (or a style pack)
   as the token source.
3. **Measure the render.** Phone and desktop, light and dark. Every checklist
   row below gets a measured value or `unknown`.
4. **Collect blind scores.** Three or more judges, each from a different model
   family and none from the generator's, rate each criterion from 0 to 1 and
   leave notes. They receive the render, the brief and the criteria only. When
   the scores for one criterion are 0.3 or more apart, that criterion is
   contested.
5. **Decide.** The art director weighs the scores, the checklist and the render,
   rules on each contested criterion with a written reason, and issues accept,
   iterate or reject. An accept requires every blocking row to pass.
6. **Go round only on directives.** An iterate lists directives, and each one
   names the criterion it serves. The next round changes what the directives
   ask and keeps the hero. Five rounds is the ceiling: round five ends in accept
   or reject, says the budget ran out, and leaves anything still open marked
   open (the bounded rerender rule of [`CREATIVE_DIRECTOR.md`](./CREATIVE_DIRECTOR.md)).
7. **Keep the trail.** Each round's verdict is recorded; the last one sits in
   the record and travels with the delivery.

## The panel: who judges and who decides

- **The art director runs on Claude Opus.** The owner set the model on
  2026-11-28. One call per verdict. Because Opus is often the generator's family
  too, the art director cannot overrule a checklist row and has to explain each
  contested ruling.
- **Judges come from three or more families other than the generator's**, and
  every seat must be able to read images. This file names families on purpose:
  specific models change, so the current seats come from the wiki model map at
  the time of the run.
- **The generator never scores itself.** That is rule 7 of the judge in
  [`ADA_RUBRIC.md`](./ADA_RUBRIC.md). ADA's J items also stay NOT_ASSESSED
  until a judge has been calibrated on a labelled set; a verdict does not
  upgrade them.
- **A thin panel stays thin.** If fewer than three families can be reached
  (missing route or key, a spend ceiling), the verdict lists the judges who did
  sit and cannot be an accept: it is iterate (complete the panel) or reject.

## The delivery checklist

Each row reads `pass`, `fail`, `unknown` or `n/a` plus a reason. **Not measured
means `unknown`, and `unknown` blocks exactly as `fail` does.** `n/a` is kept
for rows outside the surface's class in Act 5's sense: a native screen has no
TTFB or OG image, and a signed-in internal tool has no crawler audience.

| Row | Passes at | Measured by | Blocks accept |
|---|---|---|---|
| TTFB | 800 ms or less, unless the brief sets its own budget | the served page, timed on the test stand or Playwright WebKit | yes |
| FPS | 50 or more on a mid-range phone | a performance trace of scroll and hero motion | yes |
| Low-end | the scene lightens on weak hardware | the same trace under CPU throttling | yes |
| Reduced motion | the scene holds still, transitions fade, nothing is lost | a second capture with `prefers-reduced-motion: reduce` | yes |
| Contrast | 4.5:1 for text, 3:1 for large text and controls, on the actual backdrop | a ratio sampled from the render at the backdrop's busiest spot | yes |
| Mobile | hero, primary action and contact inside two screens | a 390 px capture, scrolled through | yes |
| OG variants | two exist and are wired | the page head and both files | yes |
| OG platforms | both read at preview size | each image viewed small (N4 in [`CREATIVE_DIRECTOR.md`](./CREATIVE_DIRECTOR.md)) | yes |
| SEO and AEO | titles, descriptions, structured data, answers without JavaScript | the served HTML with scripts off | yes |
| Tokens | no raw colour, type, spacing, radius or motion value | `npx sheleg-design-skill --lint` and a grep outside the token layer | yes |
| Hero kept | the central image kept or sharpened | the same viewport before and after | no; replacing it needs a written reason |

These rows add to Act 5's table and the visual floor
([`SLOP_MARKERS.md`](./SLOP_MARKERS.md)); a value measured for one is recorded
once and cited by the other.

## Writing the verdict down

The `## Verdict` field of the record. The validator enforces every line marked
with an asterisk:

```
Decision: iterate                                  *  accept, iterate or reject
Iteration: 2 of 5                                  *  1 to 5; iterate is refused at 5
Director: Claude Opus 5.5                          *  an Opus model
Generator: anthropic/claude-opus-5.5               *  <family>/<model>
Judges: blind, given render + brief + criteria     *  says blind
- google/<model> | 0.71 | headline lost on the bright band
- openai/<model> | 0.76 | rhythm fine below the fold
- moonshot/<model> | 0.69 | CTA weak at 390 px
                                                   *  three families or more, generator's excluded
Disputed: none
Checklist:                                         *  every row listed
- TTFB: pass, 512 ms                               *  a measured pass shows its number
- FPS: unknown, not traced yet                     *  accept is refused on fail or unknown
- Low-end: pass, particles drop to 20%
- Reduced motion: pass, second capture static
- Contrast: fail, 3.1:1 over the nebula core
- Mobile: pass, CTA and contact on screen 1
- OG variants: pass, 2
- OG platforms: pass, both legible at 320 px
- SEO and AEO: pass, JSON-LD and answer in served HTML
- Tokens: pass, lint 0 S1
Hero: kept                                         *  kept, improved, or replaced + reason
Directive: Contrast → add a scrim behind the headline
Directive: FPS → trace the hero scroll on a mid phone
                                                   *  each directive: criterion → change
Reason: <why>                                      *  reject needs one
```

The report or PR that ships a surface quotes its final verdict. A record
without one means the delivery is not finished.

## Limits of the verdict

- **It cannot outvote a gate.** A failed ADA G item, a contrast failure or an S1
  marker stands no matter how the judges scored.
- **Brand pack first, style pack second.** A company's brand pack is the only
  token source for its sites; a style pack only fills roles the brand pack leaves
  empty, through the same token layer. Without a brand pack, the pack's token file
  is the source, and the `Tokens` row says which source was checked.
- **Two equally good directions remain the person's call** (Act 4). The art
  director rules on a delivery and its next round, not on a tie a person should
  see.
- **Accept is not deploy.** The project's own checks and gates still govern
  shipping.
