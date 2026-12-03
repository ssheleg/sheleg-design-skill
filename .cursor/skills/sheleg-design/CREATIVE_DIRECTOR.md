# Creative Director — the first act, before any pixel

This is what `/sheleg-design` opens with. Everything else in this bundle is a
craft reference; this is the decision layer that says **which craft, whose tools,
and how you will know it worked**.

It exists because the failure mode of an agent doing design is not ugliness. It
is *plausibility*: a page that looks like a design, answers no stated need, was
built with whatever skill happened to fire first, and cannot be argued with
because nobody wrote down what it was supposed to do. Five acts, in order. Act 1
and Act 5 are the two that are usually skipped, and they are the two that make
the middle three worth doing.

---

## Contents

- Focused visual work
- Act 1 — The brief, and the sentence that could falsify it
- Act 2 — Cast the tools, by measuring rather than recalling
- Act 3 — Fork, but only when the fork is real — and write the rubric first
- Act 4 — Judge, then graft, then record what the cast produced
- Act 5 — Validate: alignment first, then quality
- First time right — decisions before pixels
- The record the director owes

## Focused visual work

An update or a bounded fix (one token, one screen's type or spacing, a list of
known defects) needs only this section: reuse the existing brief and select the
relevant lens below. New work and redesigns go on to Act 1. These lenses are
modes inside this skill, not new global routers or an external command
dependency. Do not repeat direction selection for an already chosen direction,
or run every lens for a single local correction.

| Lens | Question and concrete work | Evidence to keep |
|---|---|---|
| **Type** | List the text roles and the faces/weights actually in use. Improve distinctions between those roles through size, weight, spacing and contrast. Keep a single family when it does the job. Check long labels, the target languages, zoom and fallback fonts. | Representative rendered roles; loaded/fallback font status; the specific reading or hierarchy defect fixed. A font name or a universal line-length target is not a quality verdict. |
| **Composition** | Establish the leading element, supporting elements and meaningful groups. Adjust proximity, rhythm and density to the task. Inspect the relevant supported sizes and content extremes; preserve a sensible reading and focus order. | Before/after of the same state and content; evidence of wrapping, overflow and order. Optical adjustments follow inspection rather than guessed pixel offsets. |
| **State adaptation** | Walk empty, long-content, error, pending, keyboard and recovery states relevant to the scenario. Separate browser prototype behavior from native platform expectations. | State/viewport identifiers, declared versus walked coverage and explicit simulations. No invented latency or claim that a browser preview proves native behavior. |
| **Finish** | Revisit the already identified defects and check what the changes introduced. Keep useful details that were already working. Stop when no actionable finding remains or the agreed budget is reached. | Each previous finding is resolved, partial or unresolved, with current captures and any regressions. The number of edits is not a success metric. |

At the copy/design seam, use the [rendered-copy review](VISUAL_REVIEW.md#rendered-copy)
for visible text roles, project policy, counterexamples and coverage receipts.

Before visual review, check that each capture belongs to the expected build,
screen, state, viewport and content. A stale screenshot or one taken before an
overlay opened cannot prove that overlay correct. If the capture cannot be
verified, mark the visual claim unverified and continue only the checks the
available evidence supports.

Judge the render against the brief before reading an explanation of how hard it
was to build. Separate observed defects from preferences and hypotheses. A fresh
reviewer is useful when available and authorized; an explicit separate review
pass by one agent is a valid fallback. Neither requires an external detector,
binary, service, API key, font download or new framework. Reuse local assets and
existing inspection tools; missing inspection remains NOT_RUN.

These local procedures were informed by a comparison of Impeccable's
[type](https://github.com/pbakaus/impeccable/blob/12b25ae25848202ce7a9092442198ada5c4fd984/plugin/skills/impeccable/reference/typeset.md),
[layout](https://github.com/pbakaus/impeccable/blob/12b25ae25848202ce7a9092442198ada5c4fd984/plugin/skills/impeccable/reference/layout.md)
and [finish-review methods](https://github.com/pbakaus/impeccable/blob/12b25ae25848202ce7a9092442198ada5c4fd984/plugin/skills/impeccable/reference/degraded/finish-reviewer.md) (Apache-2.0). They use this family's contracts; no
upstream runtime, assets or automatic workflow are included. The links record
provenance, not instructions to fetch during every run.

**Markers, not fixed bans (decided 2026-10-07).** This section used to refuse
impeccable's fixed style bans outright, and the refusal was right about one
thing: a ban that cannot lose an argument contradicts *an explicit user
requirement beats the baseline* ([`SKILL.md`](./SKILL.md), Calibration). What it
left was no floor at all, and generated defaults kept shipping through reviews
that had nothing to point at. The floor is now
[`SLOP_MARKERS.md`](./SLOP_MARKERS.md): each pattern is a marker with an id, a
severity, the reason it reads as a default, what to do instead and **the
exception under which it is not slop**. It holds with `Style pack: none`; a pack
may tighten it and may not loosen it; a brief that explicitly asks for a marked
pattern wins, once the record below carries the requirement on its `Brief` or
`Open` line with the marker id. The machine half runs as
`npx sheleg-design-skill --lint <dir>` and blocks only on S1; the `review` rows
belong to the render critique in Act 5. Material from impeccable and taste-skill
enters the catalogue paraphrased, with provenance rows, never as copied rule
text, and impeccable's detector stays an optional cross-check that is `NOT_RUN`
when absent.

---

## Act 1 — The brief, and the sentence that could falsify it

**Nothing is designed until this exists in writing.** Four lines, and the fourth
is the one that costs something:

| | |
|---|---|
| **Surface** | landing / hero, product UI, mobile screen, agent interface, deck-as-page |
| **Job** | what the person who lands here must be able to do, in their words |
| **Constraint** | the thing that is not negotiable — a brand, a stack, a deadline, an existing system |
| **Falsifier** | **what would prove this design failed**, stated so that it could actually happen |

A falsifier is not "it looks bad". It is *"a first-time visitor cannot say what
this product does after five seconds"*, *"the primary action is below the fold on
a 13-inch laptop"*, *"the dashboard's densest table needs horizontal scrolling at
1280px"*. If you cannot write one, the brief is a mood and the rest of this
document cannot help you.

**The taste profile is written beside the brief.** What this surface takes and
what it bans — materials, references, type, rhythm, the subject's own vernacular
— in words a second reader can check against the render, plus the markers it is
most at risk of and the three dials with their anchors. "Modern", "clean",
"minimal" and "sleek" alone are an empty profile: every product claims them. An
owner who keeps a standing profile of their own taste makes it the default input
here; the profile's content stays with the owner, and the record's `Taste` field
carries what this surface took from it.

**The standing profile is a never and keep register, and it grows the same day (N2, order 680).** Every "no"
the owner gives on a visual becomes, that same day, a named never-rule in the standing profile: an id, the rule,
the owner's words quoted, the date and the surface it came from. Every "yes, keep this" becomes a keep-rule in
the same shape. A rule that holds for every surface, not for one product, also becomes a row of
[`SLOP_MARKERS.md`](./SLOP_MARKERS.md) with its quote in the `why` column, so the floor carries it for everyone.
A thing said once stays true without being said again (the owner, 2026-12-02: «И всё это на уровне харнесса
должно быть сделано, а не я буду это говорить каждый раз»). Where the host runs a feedback loop that turns
praise and corrections into norms (in the PassionCode harness, `knowledge/feedback-protocol.md` section 4b of
fabric-workspace), the register entry is the norm that closes the case. Rules N1 to N6 of
[the character case](#the-character-case-2026-12-02) entered the canon this way.

**Where the brief comes from, in order of preference.** If `super-ux` is
installed and the project keeps a UX scenario base — `/ux` reports whether it
does and where — the Job line is **traced to a scenario id**, not invented, and a
design that answers no scenario is the first finding, before any visual work. No
scenario base: offer `/ux` once, then proceed with the brief written here and say
plainly that it is unvalidated.

**Mode changes where you enter, and it is not cosmetic.**

| Mode | Enters at | Why |
|---|---|---|
| **New design** | `references`, then `style` | there is nothing of yours to measure yet, but there is what has shipped: a direction is chosen against real products, then committed to |
| **Redesign** | `verify` + `visual-qa` + `a11y` **first** — with Figma connected, the shipped UI **captured** into the surface's recorded file as the baseline — then `references` → `style` | you are replacing something that works for somebody. Measure it before you take it away, or you will re-ship its defects and lose its accidents |
| **Update** | `tokens` (or the affected visual role), then `visual-qa` on the screens that read it | preserve the chosen identity; a targeted component, type or spacing correction does not automatically replace the design direction |
| **Audit** | `a11y` → `verify` → `visual-qa` → `speed`, within the stated scope | inspect before proposing changes; nothing is redrawn until all four have spoken, and an unavailable check is stated, not skipped |

The redesign row is the one people get wrong. **A redesign starts with a
measurement of the thing being replaced** — contrast, keyboard path, what the
current page actually does on the target viewport — because half of "the old one
was bad" turns out to be "the old one handled a case I have not thought about".

**Where Figma is in the session, the measurement includes a capture.** Capture the
shipped UI with `generate_figma_design` into the surface's **recorded** Figma file
— the one file per surface the project already keeps (App, Web or ASO;
[`FIGMA_BRIDGE.md`](./FIGMA_BRIDGE.md) §4) — onto its own page, named so it reads
as `captured` with the date and the build it came from. **Never a new file in
drafts:** a project with no recorded file for the surface is asked where it is,
because a baseline nobody can find is not a baseline. Publish the pack's variables
into that file before capturing; Figma binds the file's variables to matching
values in the captured layers, so **any value left unbound after the capture is a
raw value in the code, and each one is a finding** in the record's `Critique`. The
captured page is kept until the redesign ships — Figma's own screen-building
workflow deletes a capture once the screen is rebuilt from components, but a
baseline that is deleted cannot be compared against. The record's `Mode` line
names the file and the page.

---

## Act 2 — Cast the tools, by measuring rather than recalling

The director does not choose from memory. On a typical machine this pack is a
small fraction of what is installed, and most of it is invisible to a router that
only knows its own roster.

```bash
npx sshlg-skills pack design --lane <references|style|brand-surface|product-surface|motion|tokens|figma|critique|implement|mobile|verify|visual-qa|a11y|speed|handoff>
```

That prints, for the lane you named: what is **present** here, what is
**missing** with the exact install command, and which of them have been
**measured and declined**. It reports and never installs.

**Absent, nothing is blocked** — the umbrella is an optional sibling like every
other one this skill names. Two of the three things the command gives you have a
substitute and one does not, and the difference is worth knowing before you
proceed: the **lane table below is in this document**, so the question *whose
answer is this* is still answerable, and the agent's harness already puts every
installed skill's name and description in front of you, so *what do I have* is
answerable too — coarsely, by reading rather than by matching. What you lose is
the half no local reading can reconstruct: **what is MISSING and the command that
would install it**, and **what has already been measured and declined**, which is
the part that stops a plausible-looking recommendation from being taken twice.
Cast from the harness's list, and **say in the cast that the roster was not
measured** rather than presenting it as though it had been.

**The reference sweep is not optional for a new design, or for a redesign of a
brand or flagship surface.** Before `style`, look at what has shipped: at least
five real products, each with what this surface takes from it — a structural
trait, never its palette. Use whichever reference servers the session actually
exposes (Refero, and Mobbin where the account is authorized) and,
with none of them present, shipped products found on the open web, saying the
servers were absent. Structure crosses and identity does not
([`DESIGN_SYNC_BRIDGE.md`](./DESIGN_SYNC_BRIDGE.md) §4). **An empty sweep is a
result, not a skip:** it is recorded as `none found` with where you searched, in
the record's `References` field, and the validator refuses one without the
other. An update, an audit or a product screen inside a settled system owes no
sweep.

**Then print the cast before starting** — the skills you will use, one line each
saying what for, and the lane each serves. Not for approval; so the operator can
see the choice and correct it. A cast that is never printed cannot be corrected,
and an agent that silently reached for the first skill that fired has made a
decision nobody can audit.

**Of the lanes with no owner in this family, check these hardest** —
implementation, functional verification and **accessibility** (mobile and handoff
have no owner either; `visual-qa`, the look across states, viewports, themes and
text sizes, is this skill's own). Nothing here asks whether the
interface can be used at all; that lane is delegated, and delegation only works
if somebody actually casts for it.

**Ours versus theirs is not a loyalty question.** Where an outside skill answers
the lane better, cast it. The one rule that does not bend: **this skill decides
the route, and everything cast is a tool inside a lane — never a second entry
point.** Some of them advertise themselves as one; a broad `user-invocable`
design skill will fire on the same prompt you did. That is not a reason to avoid
it. It is a reason to say, out loud, which one is directing.

**Cast with a SCOPED brief, not a bare name.** A tool handed a prompt with no
boundary becomes a second end-to-end router — the thing the rule above forbids.
Each cast line states, for that tool: what is FIXED (may not change), what is
OPEN (it may explore), the DELIVERABLE expected back, and whose copy/
implementation instructions apply. Two worked scopes:

- **preserve-brand** — pass the palette and type invariants as FIXED; leave
  composition, layout and hierarchy OPEN. `frontend-design` here is cast for
  *concept hypotheses and visual critique within those bounds*, never to repaint
  the brand. Deliverable: composition options that keep every fixed token.
- **exact-Figma reproduction** — the design IS the spec; aesthetic risk is
  turned OFF. Nothing is open to invention; the deliverable is a faithful build,
  and a tool that proposes a "better" look has misread its scope.

A specific claim about a cast tool — a ban it enforces, a rule it applies — is
verified against the tool's REACHED descriptor before it is repeated, not copied
from a catalog line; the family's `npx sshlg-skills pack design` resolves the
claim against the file actually on this machine and records the digest it read.
A catalog that ascribes a ban the reached file does not contain is how a cast is
briefed on a capability that is not there.

**A brand character has one source (N1).** A character or mascot that stands for the brand is rendered from
one master, its code or its 3D file, in every picture: poster, card, icon, video still. An image model may
compose the scene around it; it never draws the character again for each picture, because every regeneration
is a new face and a viewer meets a different being each time. Cast the renderer of the master, never a prompt
for the character. Marker V050 holds the floor; source: [the character case](#the-character-case-2026-12-02).

---

## Act 3 — Fork, but only when the fork is real — and write the rubric first

Two variations built by two subagents with **different casts** is the strongest
move in this document and the easiest one to turn into theatre.

### Direction exploration is a separate experiment

Comparing tool casts does not compare artistic directions. When the visual
direction is unsettled, render two meaningfully different treatments even if
only one credible cast is available. Use the same agreed behavior and realistic
content; vary composition, typographic hierarchy, imagery/material and spatial
rhythm, not only accent colour or a chat-versus-services navigation choice.

Record **locked invariants** (brand, accessibility, approved behavior, platform)
and **open axes** before rendering. A locked brand does not freeze every
composition. Sketch with provisional semantic tokens inside those invariants;
after comparison, consolidate the chosen direction into the pack contract.
Do not require a fully authored style pack before the renders needed to choose
it exist. A token-only switch compares compatible skins, not the whole design space.

This exploration may be sequential within one agent; the disjoint-cast fork
below remains a separate, optional experiment. Preserve the operator's chosen
direction when it is already settled. Record the losing direction and why it
lost without adding an unnecessary approval round for a decision already made.

### The rule that makes it honest

**The rubric is written before either variation is made, and it is not touched
afterwards.** If you build two and then decide what you were comparing, you have
not run a comparison — you have picked the one you liked and written the
justification backwards. Three to five criteria, each one *checkable by someone
who did not build either variation*, and each one traceable to the brief's Job or
Falsifier.

A usable rubric line looks like *"the primary action is reachable without
scrolling at 1280×800"* or *"the type scale uses at most five distinct sizes"* —
not *"feels more premium"*.

The rubric goes into the record's `Rubric` field before either direction exists,
and `Fork: yes` names it; a fork whose record carries no rubric is refused by the
validator, because it compared nothing.

### When to fork

Fork when **all three** hold:

1. the lane has both a credible family answer and a credible outside one,
2. the brief is genuinely under-determined — two defensible directions exist,
3. the surface is worth it: a landing page, a hero, a product's main screen, a
   visual language being set for the first time.

### When NOT to fork

A token change. A spacing fix. A bug. A surface with a locked design system,
where the answer is *apply the system* and two variations are two ways of
disobeying it — but note WHICH lock that is: a locked BRAND is not a locked
composition. Under a preserve-the-brand brief the invariants hold and the
open axes still fork (`VISUAL_EXPLORATION.md`); an existing token file
alone never turns "explore" into "apply". Anything where the brief already determines the answer — forking
there does not explore a space, it manufactures a choice and then spends someone's
attention resolving it.

### How to run it

Two subagents, launched together, each given:

- the **same** brief from Act 1, verbatim,
- the **same** rubric, verbatim,
- **its own cast, declared and disjoint** — variation A on this pack's style pack
  and doctrine; variation B on the outside skills cast in Act 2,
- an instruction to produce a **working surface**, not a description of one,
- **no knowledge of the other variation.** They must not read each other's output,
  or the second one converges on the first and the comparison collapses.

Name the casts in the output. *"A: workbench + MOTION_DOCTRINE. B: impeccable
product mode + vercel-composition-patterns"* is a record that makes the next
casting decision better; *"two options"* is not.

---

## Act 4 — Judge, then graft, then record what the cast produced

Score both against the rubric written in Act 3. Then do the two things a bare
verdict skips:

**Graft.** Name the specific thing the losing variation did better and carry it
into the winner. A fork that discards half its own output wasted half its cost.
If the loser had nothing worth carrying, say so — that is a real finding about
the cast, not a formality.

**Record which tool produced which trait.** *"B's type scale was tighter and came
from its font-pairing data; A's motion degraded correctly and B's did not"* is
the sentence that makes the next run's Act 2 sharper. Without it, every fork
starts from the same ignorance as the first one.

**After the pick, one more decision.** Choosing a direction is not shipping it:
[`ART_DIRECTOR.md`](./ART_DIRECTOR.md) owns the call that closes the delivery.

**Where the two variations are equally defensible, say so and stop.** Two
credible directions is a decision for a person, and a director that manufactures
a preference to look decisive is worse than one that hands over a clean choice
with the trade-off named.

---

## Act 5 — Validate: alignment first, then quality

Two different questions, and passing one says nothing about the other.

### Alignment — does this answer the brief?

- Every element on the surface traces to the **Job**, or is deliberate decoration
  and named as such. An element that traces to neither is the first thing to cut.
- The **Falsifier** is checked, out loud. If it is now true, the design failed
  and no amount of craft in the middle acts changes that.
- Where scenarios exist, the surface is checked against them — `/ux-audit` does
  this with `file:line` evidence, and it is the only alignment check here that is
  mechanical.

### Quality — the measurable half

These are checks, not opinions. Each one produces a number or a yes/no that a
second reader can reproduce:

Each check carries an **applicability predicate** — the class of surface it is a
fact about. A check outside its class is reported **NOT_APPLICABLE with the
reason**, never PASS without running: a SwiftUI screen has no served HTML to
check, and an authenticated admin SPA has no crawler to serve it to. The
classes: **all** (any rendered surface), **web** (runs in a browser, public or
internal), **public-web** (a logged-out reader or crawler can reach it —
the same boundary the SEO router draws), **native** (platform semantics
instead of DOM ones).

| Check | Applies to | How it is measured |
|---|---|---|
| Contrast | all | every text/background pair against WCAG AA; body text ≥ 4.5:1, large ≥ 3:1 — a **computed ratio**, never a glance |
| Colour is not the only signal | all | every status, link and error state carries a second cue — shape, icon, weight, text |
| Keyboard path | web | every interactive element reachable and visibly focused, in DOM order; on **native**, the platform's focus/accessibility semantics stand in — VoiceOver order, not DOM order |
| One anchor per viewport | all | count what competes for first attention; more than one means none |
| Signature survives simplification (UIM-24) | all, `product` included | point to one element a stock template for this screen type would not have, tied to the screen's job; in a before and after pair it is still there. Simplifying never removes it |
| Unusual control with proof (UIM-25) | all | a non-standard control stays when the novice walk (task-pipeline design-tester) predicts what it does from visible text, and the action map has a standard path for the same action |
| Type scale | all | count the distinct font sizes actually rendered — an ad-hoc scale shows up as a long tail |
| Token discipline | all | `grep` for raw hex and raw px outside the token layer; a one-off value is a system leaking |
| Motion, and its absence | all | every duration inside the doctrine's bands, and the surface fully usable under reduced motion — `prefers-reduced-motion: reduce` on web, the platform's Reduce Motion on native — checked by turning it on, not by reading the CSS |
| Loading / error states | web | internal surfaces earn this INSTEAD of the crawler check: every fetch has a loading state and an honest error state |
| Renders without JS | public-web | the content is present in the served HTML — matters for the reader who is a crawler as much as for the one on a slow connection. An internal tool behind a login is N/A here (with that reason), not quietly PASSed — and a native screen has no served HTML at all |

**A flagship or ad surface is also scored on
[`ADA_RUBRIC.md`](./ADA_RUBRIC.md)** — 25 binary items derived from the Apple
Design Awards categories, typed as gates (G), judged (J) or human (H), with a
profile per surface class. The table above is its floor, not a substitute: every
G item passes, a judge never outvotes one, and a judged item stays NOT_ASSESSED
until the judge has been measured against a labelled set. The verdict goes into
the record's `ADA` field.

**Run them where the thing runs.** A screenshot in a browser at the target
viewport beats reading the diff, every time. WebKit first
([`VISUAL_REVIEW.md`](./VISUAL_REVIEW.md#engine-order)): Safari through
`safaridriver`, or Playwright's `webkit` under `webapp-testing`; the Chrome
DevTools tooling is the stated Chromium fallback when the task needs Chrome
itself. The `verify` lane in Act 2 casts them. A quality claim made from source
is a claim about source.

### Render critique — the soft half, made actionable

The measurable table is not the whole review, and "premium" / "generic" are not
findings — a phrase with no region attached is not acceptance (ADOPT-M-10). A
render critique is a separate pass AFTER the render, and each observation is a
**triple**: an image region (a crop or a coordinate on the observed render), the
**observable defect** there, and the **intended change** — followed by a second
render that applies it. Three such observations is the working shape; the lenses
are hierarchy, spacing rhythm, optical alignment, type treatment, platform feel,
and specificity to THIS product — applied by the brief, not all at once.

Four rules keep it honest:

- **A clean render is a valid result — there is no defect quota.** If the
  observed render has no observable defect, the critique says so and the loop
  STOPS. Manufacturing a third observation to fill a slot fabricates a defect on
  a clean render, which is the opposite of the pass's job.
- **Observed render, subjective judgment and source CSS are different evidence**
  and are labelled as such — a taste call is never dressed as a measurement, and
  a pseudo-precise score is never assigned to a preference. Show the LIMIT of the
  assessment instead.
- **Missing brand context is `NOT_ASSESSED`, not a P1.** Absent the brand pack,
  brand fit is not automatically the top defect — it is unassessed, and said to
  be.
- **The strict constraints gate BEFORE the soft winner.** Contrast and keyboard
  (the measurable table) are a gate: a render that fails them is out regardless
  of how it reads. Only among renders that pass the gate does the soft critique
  choose — and where two both pass every hard gate and read equally well, that
  is the person's decision (Act 4's rule), not a manufactured preference.

### The bounded rerender comparison

The second render (the one that applies the critique's changes) is judged on
the SAME matrix as the first — before/after on the SAME content and viewport
(nothing else may move, or the comparison compares two questions), scored
resolved / partial / unresolved per observation, and re-run against the hard
gates for regressions. Two bounds keep it from becoming endless polish:

- **A fixed budget, and its exhaustion leaves UNRESOLVED as unresolved.**
  When the budget is spent, an observation still open is reported `unresolved`
  — never renamed `ship`. Budget exhaustion is a state, not a pass.
- **Mechanical result is not craft result.** The presence of a PNG, tokens
  passing, or "all gates green" is a compliance/functional outcome; it never
  becomes a craft PASS on its own, and a token-clean render of the same dull
  composition is still a dull composition. An already-chosen direction gets a
  single critique pass here — no mandatory fork (that is Act 3's decision) —
  and a sequential independent pass is a valid substitute for a fresh subagent.

### The limit, stated rather than implied

For a new direction or substantive redesign, also run a visual critique loop:
compare rendered states at the same viewports and with the same content against
the brief and selected reference traits; name the specific weak hierarchy,
composition, typography, imagery or platform treatment; change it and render
again. This loop applies even when no cast fork ran. Keep the before/after
evidence and distinguish visual judgment from functional and mechanical checks.
Change a render only for an actionable finding. If the rubric yields none, stop.
Set a bounded iteration/time budget before the loop; at its end record unresolved
findings. Surface a material unresolved direction choice to the operator without
inventing another approval gate for an already selected direction.

Use anchored examples and a stated rubric for visual judgment; record the
reviewer, rationale and uncertainty. Passing contrast, token discipline or a
font-size count cannot be the acceptance criterion for visual craft by itself.
A flow mockup approves transitions; it does not automatically approve the art
direction. If browser/image inspection is unavailable, state that limitation
rather than claiming the rendered result was reviewed.

**Taste is not on that table, and this document will not pretend otherwise.**
These checks catch defects and enforce a system. They cannot tell you whether the
result is *good* — and a director that reports "all gates green" as if it meant
"this is good design" has substituted the measurable half for the whole. Say
which half you checked. Where two directions both pass, that is the moment a
person decides, and the honest output is the pair plus the trade-off, not a
manufactured winner.

---

## First time right — decisions before pixels

Every review round is expensive, and each one buys less than the one before. A
model asked to "look again and improve" its own render gains close to nothing;
what moves quality is constraint before generation and feedback from outside.
So the order of work for a new surface is fixed:

1. **Decisions before pixels, in one file.** The director record
   ([`templates/director-record.md`](./templates/director-record.md)) holds the
   brief, the taste profile, the references, the signature moment, the rubric
   and the state matrix before the first render. The generator gets it as
   context, not as inspiration.
2. **The forbidden list is in the prompt AND in the linter.**
   [`SLOP_MARKERS.md`](./SLOP_MARKERS.md) is loaded into context before
   generating, and `npx sheleg-design-skill --lint <dir>` runs on what was
   generated. A prompt without the linter is a wish; a linter without the prompt
   is an extra round of fixes.
3. **One key screen, in one state, first.** Render it, get the direction
   approved, and only then build the other states and screens. A wrong
   direction found on one screen costs one screen.
4. **Feedback is external and specific, or it is not feedback.** The linter's
   output, an audit violation, a diff against the approved baseline, a triple
   (region → defect → change). Never "take another look".
5. **The re-render budget is one, at most two.** After that the gain is inside
   the noise. A finding still open is recorded `unresolved` and goes to the
   person; it does not start another round. Keep every version: the last one is
   not always the best one.
6. **The generator is not the judge, and a pick is checked by another family (N3).** The agent that
   rendered the surface does not score it: a separate agent or a separate pass does
   ([`ADA_RUBRIC.md`](./ADA_RUBRIC.md), the judge). When variants were made, the agent picks one and writes
   its reason, then one call to a judge of another model family checks the pick; when the two disagree, a
   judge of a third family decides. Every verdict goes into the record's `Critique` field.
7. **Judge at the size it is shown (N4).** A frame is judged at the size a person meets it, besides any
   large render: a chat or social preview at 320 px wide, an icon at 32 px, a hero at phone width. A detail
   that reads only at full size does not exist for that person ([`VISUAL_REVIEW.md`](./VISUAL_REVIEW.md),
   *Fitness*).

### The character case, 2026-12-02

Six rules came out of one day's work on a brand character for a site and its desktop apps (the site's board
request 200cff5c; the agents base's case f4746626; 2026-12-02). Each now binds where the work happens:

| id | rule | where it binds | evidence |
|---|---|---|---|
| N1 | A brand character is rendered from one source (code or a 3D master), never regenerated by an image model for each picture. | Act 2, *A brand character has one source*; marker V050 | the case record |
| N2 | Every "no" on a visual becomes a named never-rule the same day, with its quote; every "keep this" a keep-rule. | Act 1, the taste profile | the case record; order 680 |
| N3 | Variants, the agent's pick with its reason, one judge of another model family; a third family on disagreement. | item 6 above | the case's storyboard judged by three families |
| N4 | Judge at the size it is shown: preview 320 px, icon 32 px, hero at phone width. | item 7 above; [`VISUAL_REVIEW.md`](./VISUAL_REVIEW.md), *Fitness* | the case record |
| N5 | A changed social image gets a new file name and is checked the way a crawler fetches it. | [`VISUAL_REVIEW.md`](./VISUAL_REVIEW.md), *Fitness*; marker V051 | previews keep a cached image by URL |
| N6 | No `backdrop-filter` over a live WebGL or canvas scene. | [`MOTION_DOCTRINE.md`](./MOTION_DOCTRINE.md), forbidden forms; marker V052 | Safari on a MacBook: 56 to 60 fps without a blur over the canvas, 17 with it |

## The record the director owes

One record, every time, whether the work took ten minutes or a day — a file in
the product repository, `docs/design/<surface>/director-record.md`, not prose in
a chat. Its shape is
[`templates/director-record.md`](./templates/director-record.md): a header with
`surface_class` (`flagship`, `product`, `internal` or `ad`) and one `## <Field>`
per decision — Brief, Mode, Taste, References, Cast, Fork, Rubric, Critique,
Markers, Alignment, Quality, Signature, Surfaces, Haptics, ADA, Verdict, Open. The class
decides which fields are owed: a flagship owes all of them, a product screen
Brief, Mode, References, Markers, Verdict and Open. The validator holds each field to its
rule, not just its presence:

```bash
npx sheleg-design-skill --check-record docs/design/<surface>/director-record.md
```

Exit 0 valid, 1 with the list of missing or empty fields, 2 usage. A taste
profile of "modern, clean" is empty; five references on placeholder hosts are
none; a `Fork: yes` that never names its rubric compared nothing; a `Markers`
field that cites no `--lint` run with its revision and counts is a claim. A
refusal is a record too: `Mode: declined` with the reason passes on its own.

**The record closes on `Verdict`.** [`ART_DIRECTOR.md`](./ART_DIRECTOR.md) says who writes it
and what it may say; `--check-record` checks its shape. New work can begin from
[`templates/one-prompt-brief.md`](./templates/one-prompt-brief.md).

**`Open` is not an admission of failure.** It is the line that separates a
director from a generator: the generator returns something finished-looking with
nothing left to decide, and every real design job has something left to decide.
