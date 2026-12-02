# Visual review — what a screenshot has to prove before it counts

A screenshot is evidence only when it is evidence of the RIGHT thing, freshly,
and rendered. A blank frame, a frame of the wrong route, or one captured before
the fonts loaded looks exactly like a pass to anyone reading a filename. This
file is the contract a visual claim clears before it is called a *visual-pass*
— and the line past which "I could not capture it" is stated as **unverified**
rather than dressed up as a reading.

## Contents

- The capture record
- Fitness — what disqualifies a frame
- Worst-case data before the capture
- Capture is tool-agnostic
- Engine order — WebKit (Safari) first
- Visual evidence is its own class — do not launder others into it
- Rendered copy — the design/copywriting seam

## The capture record

Every visual claim carries the record of what was actually captured. A
screenshot with no record is an image, not evidence:

| Field | What it pins |
|---|---|
| `revision` | the commit/tree the capture ran against — a proof identity, the same discipline the work-graph's `close` applies |
| `route` | the URL/screen actually loaded (not the one intended) |
| `scenario` | which product scenario this frame stands for (the source of truth super-ux owns) |
| `state` | empty / loading / error / populated — the state under test, not whichever happened to render |
| `viewport` | width×height and device-pixel-ratio |
| `locale` | the language the copy rendered in |
| `theme` | light / dark / the token theme applied |
| `motion` | reduced or full — a still of an animated surface says which |
| `captured-at` | ISO-8601 UTC, so staleness is computable |
| `source` | the capability that took it (see below) — never assumed |
| `engine` | the rendering engine behind it — WebKit, Chromium or Gecko; a frame from one engine says nothing about another |

## Fitness — what disqualifies a frame

A capture is **not** a visual-pass, and may not be promoted to one, when:

- **it is blank** — an all-one-colour or empty frame is a failed render, not a
  clean screen;
- **it is stale** — its `revision` is not the revision under review, or its
  `captured-at` predates the change it claims to show;
- **it is the wrong route/scenario/state** — a frame of `/` cannot pass a claim
  about `/pricing`, and a populated frame cannot pass an empty-state claim;
- **the wrong viewport** answered a viewport-specific claim;
- **the fonts had not rendered** — a frame captured before webfonts settle shows
  fallback metrics, which is a different layout than the one shipped;
- **it was judged only larger than it is shown (N4)**: a surface a person meets small is judged at that size
  too, a chat or social preview at 320 px wide, an icon at 32 px, a hero at phone width. A large render alone
  cannot pass a claim about how it reads where people meet it;
- **a social image came from a cache (N5)**: a changed share image is published under a new file name, and
  the check fetches the page the way a crawler does (its user agent, no cookies, the `og:image` URL it finds)
  and confirms the new URL and its bytes. A preview that still shows the old image means the URL was reused.
  Whether machines find the page at all belongs to `seo-llmo`.

When none of the above can be checked because **no runtime capture is
available**, the claim is recorded as **`unverified`**, not as a pass. Static
work continues — the contract never demands a mandatory tool install — it is
just honest that the visual half was not seen.

## Worst-case data before the capture

A populated frame of the happy path proves the happy path. Before capturing a
`populated` state, put the component through its worst data: long names,
unbreakable emails, one-letter names, missing fields, huge counts, zero items,
non-Latin text, emoji. Where **`break-ui`** is installed (from
`emilkowalski/skills`), it is the tool for this inside the sheleg-design route,
never a second entry point: it renders the component behind a demo-versus-worst
toggle and reports what broke, what it left for you to decide, and what held.
Absent, list the worst cases by hand. Either way the capture record's `state`
names which data the frame shows, and a demo-data frame never answers a claim
about overflow, truncation or wrapping.

## Capture is tool-agnostic

The capability that produces the frame is named in `source`, and **any working
browser capability qualifies** — Playwright MCP, a Chrome DevTools bridge, a
headless run, a screenshot MCP. **Playwright is not required**; a review does
not fail because one specific tool is absent, and it does not install a tool to
manufacture a pass. If no capability is present, that is the `unverified` case
above, stated plainly.

<a id="engine-order"></a>
## Engine order — WebKit (Safari) first

Which tool takes the frame is open; which engine renders it first is not.
**Check a rendered surface in WebKit first.** Its support envelope is the
narrowest of the three big engines, so a pass there is the stricter claim.

| Need | WebKit route (first) |
|---|---|
| a real browser, driven | Safari through `safaridriver` (WebDriver); enable remote automation once with `sudo safaridriver --enable` |
| automation and captures | Playwright's `webkit` — the `webkit` project, `--browser webkit`, installed with `npx playwright install webkit` |
| debugging a render | Safari Web Inspector |
| opening a page by hand on macOS | `open -a Safari <url>` — not the system default browser, which may be another engine |
| an automation library (browser-use and the like) | its WebKit/Safari backend, where it has one |

**Chromium is a stated fallback, never the default.** Use it only when the task
needs Chrome itself (a Chrome-only API, a Lighthouse audit through the
Lighthouse CLI, a CDP trace) and say which and why in the record. Run it in the Chrome Dev
build or in your own headless Chromium. When you launch your own Chrome or Chromium for a UI run,
give it a temporary profile (never the user's), record what you started, and
close every process you started before you finish.

A surface checked only in Chromium is reported as exactly that — `engine:
Chromium`, "checked only in Chromium" — never as "tested in a browser". Where
the claim is about cross-engine behaviour, both engines appear in the record.

## Visual evidence is its own class — do not launder others into it

Four kinds of evidence answer different questions, and one may not be relabelled
as another:

- **visual evidence** — a fit capture per this contract: what the pixels look
  like;
- **DOM / source reading** — what the markup or code SAYS; it can prove a class
  is applied, never that it rendered;
- **functional trace** — a log, a network call, a test run: what HAPPENED, not
  what it looked like;
- **native device evidence** — a capture from a real iOS/Android device or its
  simulator.

**A native mockup is not a verified native interface.** A web render styled to
look like a phone, or a design comp of an app screen, is a mockup — calling it a
verified native interface claims a device evidence class it does not hold.
Native readiness is claimed only from native device evidence, and its absence is
`unverified`, never inferred from a web capture that resembles the platform.


<a id="rendered-copy"></a>
## Rendered copy — the design/copywriting seam

During visual review, read what the user actually sees: hero eyebrows, headings,
line-break fragments, captions and labels, including text split across inline
markup. Compare each role with the **project policy** in the brand pack.
Copy rules belong to **copywriting** (AT-07 covers terminal full stops in titles
and labels); design catches mismatches between that policy and the rendered
composition. It does not invent a second punctuation linter. A project can
extend the default to hero supporting copy, but ordinary prose keeps its normal
sentence punctuation. Respect a documented intentional exception.

Keep a small review record: **selector**, role, **visible text**, **viewport**,
**revision**, policy reference, finding and disposition. Inspect the supported
narrow and wide layouts: a full sentence may become a misleading fragment when
split for visual emphasis. A corrected headline needs both the source/generated-copy
fix and a new capture. Where templates regenerate the text, fix their source too.

| Review probe | Expected review action |
|---|---|
| `<h1>Your agents.<br>Your tools.</h1>` under a no-title-period policy | Flag both display fragments, including an inline-styled final word. Check the rendered narrow and wide versions after correcting the source. |
| A hero paragraph ends in a period | Apply the project's rule for that role. Do not strip ordinary prose because a title rule exists. |
| `Ready?`, `Dr. Ada`, `v1.2.3`, `https://example.org`, or `Loading…` | Preserve meaningful punctuation in questions, abbreviations, version numbers, URLs and ellipses. Do not use a global replacement. |
| No runtime capture; the text extractor flattened all headings | Mark the visual claim **unverified**. Repair or report source-role coverage; inspect source provisionally and do not claim a rendered pass. |

A linter's **exit 0** proves only the rules and sources it actually checked.
Record its coverage and whether those sources preserve the roles above; a flat
copy export, skipped source glob or token/contrast pass does not demonstrate
that the visible headlines passed copy review. Route textual findings back
through copywriting, compare the resulting composition, and record unresolved
items explicitly. This is a review procedure, not evidence that a model followed it.
