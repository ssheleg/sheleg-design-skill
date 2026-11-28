# Knowledge provenance

Where the reviewed knowledge in this pack came from, and the rules that governed
taking it. This file exists because *"we learned it from an open repository"* is
not a licence, not a citation, and not a substitute for saying exactly which
bytes were read and what was done with them. Every adopted method carries its
receipt here: the commit, the source-relative path, the digest of the file
reviewed, a permalink, whether the result is **derived** (a method re-expressed
in our own words) or **adapted** (text carried over), and the date it was
verified.

**The controlling decision (XD-01).** No external assets are transferred into
this pack. Platform guidance (iOS, Android) is **paraphrased from the primary
platform documentation in our own words**, not copied from a third party, until
that third party's MIT notice has been verified and attached — so the rows below
are *evidence a method exists and works*, never instruction authority. Where a
row is `adapted`, text did come across, and its licence notice travels with it
in this file.

## Contents

- Adopted sources
- Sources without a commit to pin
- Transfer rules (apply the moment a row becomes `adapted`)
- Reconciliation with the installed motion tools
- Third-party notices
- What is NOT in the knowledge package

## Adopted sources

| # | Source (commit-pinned) | Path | SHA256 of reviewed file | Kind | Verified | Permalink |
|---|---|---|---|---|---|---|
| 1 | pbakaus/impeccable @ `12b25ae25848202ce7a9092442198ada5c4fd984` | `plugin/skills/impeccable/SKILL.md` | `104661e9af51d84dd3e2d620b83d4fb319e69fbaa3d4b10db32e02f85283286b` | derived | 2026-10-07 | https://github.com/pbakaus/impeccable/blob/12b25ae25848202ce7a9092442198ada5c4fd984/plugin/skills/impeccable/SKILL.md |
| 2 | pbakaus/impeccable @ `12b25ae25848202ce7a9092442198ada5c4fd984` | `plugin/skills/impeccable/reference/ios.md` | `40c87038b5f75147a5952a96237acf312a327bf70c1bcd8e0a5f064625ae9668` | derived | 2026-10-07 | https://github.com/pbakaus/impeccable/blob/12b25ae25848202ce7a9092442198ada5c4fd984/plugin/skills/impeccable/reference/ios.md |
| 3 | pbakaus/impeccable @ `12b25ae25848202ce7a9092442198ada5c4fd984` | `plugin/skills/impeccable/reference/android.md` | `058f81f256134841875fd3183e06b37a023de0c877fd2b9eecd97011640791fe` | derived | 2026-10-07 | https://github.com/pbakaus/impeccable/blob/12b25ae25848202ce7a9092442198ada5c4fd984/plugin/skills/impeccable/reference/android.md |
| 4 | pbakaus/impeccable @ `12b25ae25848202ce7a9092442198ada5c4fd984` | `plugin/skills/impeccable/reference/adapt.native.md` | `17c583cf8ad41266ea1e787b666b9d91fe13469d3d0f6af57c08e0146f9b17ac` | derived | 2026-10-07 | https://github.com/pbakaus/impeccable/blob/12b25ae25848202ce7a9092442198ada5c4fd984/plugin/skills/impeccable/reference/adapt.native.md |
| 5 | pbakaus/impeccable @ `12b25ae25848202ce7a9092442198ada5c4fd984` | `plugin/skills/impeccable/reference/audit.native.md` | `fe91fcf28638f95577af481a50edaf339d6c9a3ad3b9fa477bc81c116b8bc392` | derived | 2026-10-07 | https://github.com/pbakaus/impeccable/blob/12b25ae25848202ce7a9092442198ada5c4fd984/plugin/skills/impeccable/reference/audit.native.md |
| 6 | julianoczkowski/designer-skills @ `c259656c76d9758d7ead46b0d2f125cbe84f8665` | `frontend-design/SKILL.md` | `6a078fa3e5a5cef2656d621a90c8dff8191bd9d8a3724df1b98760262c88ef60` | derived | 2026-10-07 | https://github.com/julianoczkowski/designer-skills/blob/c259656c76d9758d7ead46b0d2f125cbe84f8665/frontend-design/SKILL.md |
| 7 | pbakaus/impeccable @ `12b25ae25848202ce7a9092442198ada5c4fd984` | `plugin/skills/impeccable/reference/typeset.md` | `da98692848aa2e9ea22c681522a082f2226cb5dbfdb704ac38903be1b4cffafd` | derived | 2026-10-07 | https://github.com/pbakaus/impeccable/blob/12b25ae25848202ce7a9092442198ada5c4fd984/plugin/skills/impeccable/reference/typeset.md |
| 8 | pbakaus/impeccable @ `12b25ae25848202ce7a9092442198ada5c4fd984` | `plugin/skills/impeccable/reference/layout.md` | `1d6d2658482b7e2df0c4d27b1b29c5195f0803b402278b96590598f4d3e57aa7` | derived | 2026-10-07 | https://github.com/pbakaus/impeccable/blob/12b25ae25848202ce7a9092442198ada5c4fd984/plugin/skills/impeccable/reference/layout.md |
| 9 | pbakaus/impeccable @ `12b25ae25848202ce7a9092442198ada5c4fd984` | `plugin/skills/impeccable/reference/degraded/finish-reviewer.md` | `275dd1b6e63bbd30d2713227c4f79b880a8bc4e01cc48d392068bb86939d3afa` | derived | 2026-10-07 | https://github.com/pbakaus/impeccable/blob/12b25ae25848202ce7a9092442198ada5c4fd984/plugin/skills/impeccable/reference/degraded/finish-reviewer.md |
| 10 | emilkowalski/skills @ `e8a175de22ae1e49370fc144c1f3bb9aeedf988d` | `skills/emil-design-eng/SKILL.md` | `ffbe68e6007fb42cb8149f089b400a1ca007d59ba23e8948e2be4476f3175939` | adapted | 2026-10-07 | https://github.com/emilkowalski/skills/blob/e8a175de22ae1e49370fc144c1f3bb9aeedf988d/skills/emil-design-eng/SKILL.md |
| 11 | emilkowalski/skills @ `e8a175de22ae1e49370fc144c1f3bb9aeedf988d` | `skills/review-animations/STANDARDS.md` | `e7d3605034acda54ca13e43aec9e64d65b53de20f75b11b8d694e373012fbe07` | derived | 2026-10-07 | https://github.com/emilkowalski/skills/blob/e8a175de22ae1e49370fc144c1f3bb9aeedf988d/skills/review-animations/STANDARDS.md |
| 12 | emilkowalski/skills @ `e8a175de22ae1e49370fc144c1f3bb9aeedf988d` | `skills/review-animations/SKILL.md` | `6ff590d29e436766135aa3d137be1fac2a867165c7257fc315b189361f1873af` | derived | 2026-10-07 | https://github.com/emilkowalski/skills/blob/e8a175de22ae1e49370fc144c1f3bb9aeedf988d/skills/review-animations/SKILL.md |
| 13 | emilkowalski/skills @ `e8a175de22ae1e49370fc144c1f3bb9aeedf988d` | `skills/apple-design/SKILL.md` | `77bb63b7043bb93aca2ff4ab040c249484eef35682bb6ff7163433c31d30adc7` | derived | 2026-10-07 | https://github.com/emilkowalski/skills/blob/e8a175de22ae1e49370fc144c1f3bb9aeedf988d/skills/apple-design/SKILL.md |
| 14 | emilkowalski/skills @ `e8a175de22ae1e49370fc144c1f3bb9aeedf988d` | `skills/mobile-native/SKILL.md` | `888b7651d66d66dbac4e72b7c554638eb19bd971d686d6cbdf030a5ef3788f55` | derived | 2026-10-07 | https://github.com/emilkowalski/skills/blob/e8a175de22ae1e49370fc144c1f3bb9aeedf988d/skills/mobile-native/SKILL.md |
| 15 | Leonxlnx/taste-skill @ `e3c92037548e3e49bea8e6b906c99a8549654e71` | `skills/taste-skill/SKILL.md` | `aa194351b246b8b4799099d4ed7b033d29eab6e6e3d58d8d2172978be7b3ec89` | adapted | 2026-10-07 | https://github.com/Leonxlnx/taste-skill/blob/e3c92037548e3e49bea8e6b906c99a8549654e71/skills/taste-skill/SKILL.md |
| 16 | anthropics/skills @ `2235be7c60b551f5de82ade908fd3816455afcda` | `skills/frontend-design/SKILL.md` | `1608ea77fbb6fc30d13a97d12cfa8ebf31358d40f0dd97beed24829d6b3f45dd` | adapted | 2026-10-07 | https://github.com/anthropics/skills/blob/2235be7c60b551f5de82ade908fd3816455afcda/skills/frontend-design/SKILL.md |
| 17 | pbakaus/impeccable @ `12b25ae25848202ce7a9092442198ada5c4fd984` | `crates/live/assets/antipatterns.json` | `3a5132b063fc3ba66a6bd6b0af72d96683c1237b674b365fac9524da806880ed` | derived | 2026-10-07 | https://github.com/pbakaus/impeccable/blob/12b25ae25848202ce7a9092442198ada5c4fd984/crates/live/assets/antipatterns.json |
| 18 | pbakaus/impeccable @ `12b25ae25848202ce7a9092442198ada5c4fd984` | `plugin/skills/impeccable/reference/craft-floor.md` | `96e2e6bd4fcf9a2c6da65fb029f96d9176308fae2efd9d8653d3b8d838960e07` | derived | 2026-10-07 | https://github.com/pbakaus/impeccable/blob/12b25ae25848202ce7a9092442198ada5c4fd984/plugin/skills/impeccable/reference/craft-floor.md |
| 19 | pbakaus/impeccable @ `12b25ae25848202ce7a9092442198ada5c4fd984` | `plugin/skills/impeccable/reference/animate.md` | `94b4ce6299fea93d9f256b2d25705961a76bc5ea940c56db4145686ebc99df1b` | derived | 2026-10-07 | https://github.com/pbakaus/impeccable/blob/12b25ae25848202ce7a9092442198ada5c4fd984/plugin/skills/impeccable/reference/animate.md |
| 20 | anthropics/skills @ `41bbe19d1a1a7eaab5e7bb9050a417e5c6cffc8f` | `skills/frontend-design/SKILL.md` | `d91970639e9f5c37682ac7ab60094d35f1c7c1f38d731bd56396563aee10c1d3` | derived | 2026-10-07 | https://github.com/anthropics/skills/blob/41bbe19d1a1a7eaab5e7bb9050a417e5c6cffc8f/skills/frontend-design/SKILL.md |
| 21 | cosscom/ui @ `106c20b698cad8f7a3f549fd55747a641c8cfd40` | `packages/ui/src/components/button.tsx` | `72d778f64be0b407ac771d8738dacd9dd477191580f6a5be098768fb2a559dc7` | derived | 2026-11-28 | https://github.com/cosscom/ui/blob/106c20b698cad8f7a3f549fd55747a641c8cfd40/packages/ui/src/components/button.tsx |
| 22 | cosscom/ui @ `106c20b698cad8f7a3f549fd55747a641c8cfd40` | `packages/ui/src/styles/globals.css` | `bfdc6c02403267b5a63c90c1358f822d21acdf2b1dcac34e4bec16df38bc45d3` | derived | 2026-11-28 | https://github.com/cosscom/ui/blob/106c20b698cad8f7a3f549fd55747a641c8cfd40/packages/ui/src/styles/globals.css |
| 23 | cosscom/ui @ `106c20b698cad8f7a3f549fd55747a641c8cfd40` | `apps/ui/content/docs/(root)/radix-migration.mdx` | `c95bd6029a059eb4ee11a6c55f6af1fc2c67710087a1a0948518be616a4975dd` | derived | 2026-11-28 | https://github.com/cosscom/ui/blob/106c20b698cad8f7a3f549fd55747a641c8cfd40/apps/ui/content/docs/(root)/radix-migration.mdx |

Rows 1–6 were first recorded on 2026-09-07 and re-verified on 2026-10-07: rows
1–5 moved from impeccable `4db7f6b` to `12b25ae` (only `SKILL.md` changed bytes;
the four platform references hash the same at both commits), and row 6 hashes
the same as when it was first read. Rows 7–16 were added on 2026-10-07 for
material that was already in this pack without a receipt, and rows 17–20 the
same day for the slop-marker catalogue, which is new material.

### What each row informed

A row without its destination cannot be checked against the text it claims to
explain, so each one names where it landed.

- **Row 1** — reading a surface by what it is for, and treating an existing
  visual system as evidence rather than a lock: the brief's Surface and Job
  lines and the mode table in [`CREATIVE_DIRECTOR.md`](./CREATIVE_DIRECTOR.md)
  Act 1.
- **Rows 2–5** — context of use beyond one breakpoint and a native branch that
  is captured separately: [`MOBILE_SURFACES.md`](./MOBILE_SURFACES.md) (platform
  target versus prototype renderer, the native state matrix) and the native
  evidence class in [`VISUAL_REVIEW.md`](./VISUAL_REVIEW.md). Impeccable's own
  `NOTICE.md` records that `ios.md` and `android.md` are distilled from
  `ehmo/platform-design-skills` (MIT). Under XD-01 this pack paraphrases the
  primary platform documentation instead, so no text from either reaches it.
- **Row 6** — named aesthetic directions used only as prompts for the open axes
  in [`VISUAL_EXPLORATION.md`](./VISUAL_EXPLORATION.md). **It is not the source
  of the three default looks** in [`SHELEG_DESIGN.md`](./SHELEG_DESIGN.md): that
  file has no `F4F1EA`, no terracotta and no broadsheet (checked 2026-10-07
  against the row's SHA). The paragraph is credited to row 16.
- **Rows 7–9** — the type, layout and finish-review comparison cited in
  `CREATIVE_DIRECTOR.md`, which now links the same commit as these rows.
- **Row 10** — [`MOTION_DOCTRINE.md`](./MOTION_DOCTRINE.md) §1–4: the frequency
  table and the Raycast example, the purpose list, the easing tree, the three
  named curves with their comments, the duration rows (reorganised into the
  `DUR-*` table), the two spring notations and the interruptibility paragraph.
  Close enough to the source to be `adapted`, so its notice is carried below.
- **Rows 11–14** — the reconciliation below: the `scale(0)` and `transition: all`
  bans (rows 11–12), the critically damped default spring (row 13) and the
  hero-versus-app-shell viewport split (row 14). Restated in this pack's words.
- **Row 15** — the three calibration dials in [`SKILL.md`](./SKILL.md): names,
  1–10 poles, the "reading them off the brief" rows and the "do not ask the user
  to edit a file" rule; and in `MOTION_DOCTRINE.md` "motion claimed is motion
  shown", one marquee per page, `start: "top top"` for a pin, and continuous
  input kept out of component state. This pack changed the baseline (`7 / 5 / 4`
  against the source's `8 / 6 / 4`), added the product-UI, trust-first and deck
  rows, required observable anchors, and softened the scroll-listener ban to a
  measured-defect rule. Table rows and sentences remain close, so `adapted`.
- **Row 16** — "Three looks that are defaults, not decisions" in
  `SHELEG_DESIGN.md`, adapted from the "For calibration" paragraph at `2235be7`,
  the version installed when the section was written. At the source's current
  commit (`41bbe19`, checked 2026-10-07) that paragraph lists five traits; the
  two new ones are not adopted here.

- **Rows 17–20** — [`SLOP_MARKERS.md`](./SLOP_MARKERS.md), every row paraphrased:
  impeccable's detector catalogue (row 17: the side stripe, gradient text, the
  violet palette, nested cards, the glow, the grid and stripe backgrounds, bounce
  curves, layout transitions, grey on colour, the eyebrow, numbered sections,
  status dots, the marquee), its craft floor (row 18: glass as decoration, emoji
  for icons, mono as a costume, placeholder data, the hero-metric template) and
  its motion reference (row 19: no bounce or elastic curve); `frontend-design` at
  `41bbe19` (row 20: the SaaS card kit, template chrome, the one-word headline
  accent, the fade-and-rise default, the hero-metric template). The same file
  also informs rows the catalogue draws on without new text: row 2 (the mobile
  markers V045–V048), row 11 (`transition: all` and `scale(0)`), row 15 (the
  taste-skill production-test tells behind V006, V024, V025, V029, V032, V033
  and V035; its em dash ban is **not** adopted, because in Russian the dash is
  normative) and row 16 (the three default looks, V012, V013 and V026). No rule
  text and no detector code was carried over, so all four new rows are `derived`.
  Impeccable's own detector is not run by this pack; the catalogue's linter is
  this pack's code.
- **Rows 21 to 23**: [`COMPONENT_LAYER.md`](./COMPONENT_LAYER.md), *Another kit on the
  same contract: coss ui*: the coarse-pointer 44 px hit area (row 21,
  `button.tsx`), the token pairs beyond shadcn's names (row 22, `globals.css`) and
  the `render`-for-`asChild` composition (row 23, the Radix migration guide). MIT
  (copyright coss.com and Origin UI); paraphrased, no code or text carried over,
  so `derived`. Trust: maintained by Cal.com, 11,237 stars and 585 forks, 65
  commits in the 90 days to 2026-11-28; its base, `mui/base-ui` (MIT), 11,518
  stars and pushed the same day. Report:
  https://github.com/ssheleg/sheleg-design-skill/tree/main/docs/reports/2026-11-28-cosscom-ui

**Kind.** *derived* — the method was read and re-expressed in this pack's own
words; no source text was carried over, so no source licence rides on it beyond
attribution. *adapted* — source text was carried over; a row of that kind
additionally requires the transfer rules below. Rows 10, 15 and 16 are of that
kind, and their notices are in [Third-party notices](#third-party-notices).

## Sources without a commit to pin

Some material came from pages and installed tools that have no git commit to
pin: Apple's award pages, research papers, and skills read from an installed
plugin. They cannot satisfy the table above, so they are recorded here with the
date they were read and — where a file was read from disk — its SHA256. Every
row is **derived**: no text was carried over, so no licence rides on it. These
rows are not numbered, so they never pass for adopted rows.

| Id | Source | Read | Kind | What it informed |
|---|---|---|---|---|
| W1 | Apple Developer, Apple Design Awards — https://developer.apple.com/design/awards/ ; the 2025 and 2024 winner pages under the same path | 2026-10-07 | derived | [`ADA_RUBRIC.md`](./ADA_RUBRIC.md): the six categories and their one-sentence criteria, quoted there and nowhere else. The 25 items are this pack's derivation; Apple publishes no rubric |
| W2 | Apple Newsroom, *Apple reveals winners of the 2026 Apple Design Awards* — https://www.apple.com/newsroom/2026/06/apple-reveals-winners-of-the-2026-apple-design-awards/ | 2026-10-07 | derived | `ADA_RUBRIC.md`: what the winners were named for (accessibility settings, platform adoption, system surfaces, one signature moment), read as the mechanisms behind R7, R12, R15, R21 and R24 |
| W3 | ArtifactsBench (arXiv 2507.04952), MLLM-as-a-Judge (arXiv 2402.04788), Anthropic *Harness design for long-running application development* | 2026-10-07 | derived | `ADA_RUBRIC.md`, the judge: per-task checklists, pairwise only against a reference in both orders, separate skeptical evaluators; [`CREATIVE_DIRECTOR.md`](./CREATIVE_DIRECTOR.md), first time right: the re-render budget and external feedback only |
| W4 | Figma plugin 2.2.120 (installed), `skills/figma-use-motion/SKILL.md` `d74fa8c9435a5260f8a61e3a8fbf11c068f940ae3423e9be2efde8b5e785d78c`, `skills/figma-implement-motion/SKILL.md` `2e26e67284d47c6a74aedf9dca7543f4c8817dafc59a11abb156d4f7feedb2c2`, `skills/figma-use/references/variable-patterns.md` `cab86c964d75e6e5a3ab80a59275de137828e92e989873852c9775a22a5584e3`, `skills/figma-use-motion/references/motion-easing.md` `bb687254ab222747d385e1604ead72a439a444dec8aa0a51ef8a2189a9f45637` | 2026-10-07 | derived | [`FIGMA_BRIDGE.md`](./FIGMA_BRIDGE.md) §3: TIMING and EASING variables, keyframes and animation styles, `get_motion_context` snippets, the per-account gate, `get_screenshot` showing the resting state only. Read from the documentation, not confirmed by a call on a file |
| W5 | heygen-com/hyperframes `skills/hyperframes-cli/SKILL.md` `f722ee03ba20a3a8c6d2ba200729230e0245827a3178a02ef56e8b4b92c92a4e` and `references/compare-and-batch.md` `d17fa5a16707d981fa6473b99a28aa45abf41bca0fd96c5157c632abd0bfc222` (installed copy) | 2026-10-07 | derived | [`MOTION_DOCTRINE.md`](./MOTION_DOCTRINE.md) §12: `snapshot --at` for frames and `compare … --at` for a before/after sheet, which the tool itself calls a review surface rather than a gate |
| W6 | Figma, *Claude Code for designers* — https://www.figma.com/resource-library/claude-code-for-designers/ ; Figma MCP server docs — https://developers.figma.com/docs/figma-mcp-server/structure-figma-file/ , https://developers.figma.com/docs/figma-mcp-server/add-custom-rules/ , https://developers.figma.com/docs/figma-mcp-server/code-to-canvas/ , https://developers.figma.com/docs/figma-mcp-server/code-connect-integration/ ; the server's own `generate_figma_design` and `get_design_context` tool descriptions | 2026-10-08 | derived | [`FIGMA_BRIDGE.md`](./FIGMA_BRIDGE.md) §4 (a capture binds the file's variables, so publish first) and §6 (Code Connect "Add instructions for MCP" reaching the snippet as user rules; "1:1 look and behavior", "design tokens from Figma" and "keeps notes between sessions", each answered); [`CREATIVE_DIRECTOR.md`](./CREATIVE_DIRECTOR.md) Act 1, the redesign capture (any seat writes drafts; Figma's workflow deletes a capture after a rebuild) |
| W7 | Figma plugin 2.2.127 (installed), `skills/figma-generate-library/SKILL.md` `b5277050191d1985f59e162e0acc82523a0a39a8cf614069a3d63753d5990f27` (rules 5–6, §8 token architecture), `skills/figma-generate-library/references/token-creation.md` `15b3d4c84d2c677ff6a340e232b8142b7553962ccaf9664226b4b2e64d7118f4` (§5 scopes table, §6 code syntax), `skills/figma-generate-design/SKILL.md` `7d85ad33118ae73f714ff9cb4250c40d6c1c179ea29343aabe17ea75ca8d640e` (placeholder images), `skills/figma-use/references/variable-patterns.md` `cab86c964d75e6e5a3ab80a59275de137828e92e989873852c9775a22a5584e3` (scope values, the local-variable read) | 2026-10-08 | derived | `FIGMA_BRIDGE.md` §1: [the two-tier model](./FIGMA_BRIDGE.md#token-tiers), WEB code syntax in `var()` form, scopes per family and never `ALL_SCOPES`; §4, the re-read; §6, the two silent fallbacks closed. Paraphrased with a source line; no text carried over. Read from the documentation, not confirmed by a call on a file |
| W8 | Apple Human Interface Guidelines: Accessibility (change log 2025-06-09), Buttons and Toolbars (2025-12-16), Tab bars (2026-06-08), Layout (2026-09-09), Materials (2025-09-09), Onboarding (2024-06-10), Playing audio (2023-06-21): https://developer.apple.com/design/human-interface-guidelines/ ; WWDC25 sessions 219 *Meet Liquid Glass*, 356 *Get to know the new design system*, 208 *Elevate the design of your iPad app* | 2026-11-23 | derived | [`MOBILE_SURFACES.md`](./MOBILE_SURFACES.md) *Control profiles and spacing* and *iPad and regular width*: 44 pt targets, about 12 pt padding around bezelled and 24 pt around unbezelled controls, one tinted primary, at most three toolbar groups, glass on the control layer only, iPadOS 26 resizable windows and the menu bar. Research report https://github.com/ssheleg/sheleg-design-skill/tree/main/docs/reports/2026-11-23-ui-guidelines sources A1 to A15 |
| W9 | Nielsen Norman Group: Aurora Harley, *Touch Targets on Touchscreens* (2019-05-05, updated 2023-04-11); Kelley Gordon, *Visual Hierarchy in UX* (2021-01-17, updated 2024-01-30); Jakob Nielsen, *Progressive Disclosure* (2006-12-04, updated 2022-07-15); Alita Kendrick, *Mobile Tutorials: Wasted Effort or Efficiency Boost?* (2020-03-08); Raluca Budiu, *Liquid Glass Is Cracked, and Usability Suffers in iOS 26* (2025-10-10): https://www.nngroup.com/articles/ | 2026-11-23 | derived | [`LAYOUT_CRAFT.md`](./LAYOUT_CRAFT.md) *Screen ceilings*: three text sizes, three emphasis levels, two big elements; [`MOBILE_SURFACES.md`](./MOBILE_SURFACES.md): the 1 cm physical floor behind the frequent profile; the super-ux action-map contract: two disclosure levels and no forced tutorials. Report sources N1, N2, N16, N20, N22 |
| W10 | Steven Hoober, *Design for Fingers, Touch, and People, Part 1*, UXmatters, 2017-03-06: https://www.uxmatters.com/mt/archives/2017/03/design-for-fingers-touch-and-people-part-1.php | 2026-11-23 | derived | `MOBILE_SURFACES.md`: corner targets need about 12 mm against about 7 mm at the centre, the base of the performance profile; the thumb-zone chart is not used as a layout law. Report source O2 |
| W11 | W3C WAI, *Understanding SC 2.5.8 Target Size (Minimum)* (updated 2026-11-02) and *Understanding SC 2.5.5 Target Size (Enhanced)*: https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html | 2026-11-23 | derived | [`ACCESSIBILITY_EVIDENCE.md`](./ACCESSIBILITY_EVIDENCE.md): 24 CSS px is the AA floor, 44 CSS px the house level for visible tiers on the web. Report sources W1, W2 |
| W12 | Google: *Expressive Design: Google's UX Research* (design.google) and Bentley, Schmidt, Sheehan, Gallardo, Wang, *Usability Hasn't Peaked*, CHI 2026; Android Developers, Compose Material 3 component docs: https://design.google/library/expressive-material-design-google-research | 2026-11-23 | derived | `MOBILE_SURFACES.md` *Materials and motion limits*: emphasis spent on the key action and the signature only, labels kept. Report sources G1 to G6 |

## Transfer rules (apply the moment a row becomes `adapted`)

1. **Carry the licence with the text.** Transferred text keeps its upstream
   notice — an Apache-2.0 source keeps its `LICENSE` and `NOTICE`, and each
   modified file is marked as modified per §4 of that licence. Text is not
   "ours" because it sits in our tree.
2. **Platform-derived material is verified before it is attached.** For anything
   traceable to a platform vendor, the original **MIT notice is checked and
   attached** before the text is used; until then the knowledge is paraphrased
   from the primary platform docs, not taken from the intermediary.
3. **A source path, a SHA and a permalink, or it is not adopted.** A method with
   no row here has no provenance and does not ship.

## Reconciliation with the installed motion tools

`emilkowalski/skills` at `e8a175d` is installed beside this skill as a set of
tools (`MOTION_DOCTRINE.md` §11, `MOBILE_SURFACES.md`, `VISUAL_REVIEW.md`). Its
doctrine is not copied in further; where its values and this pack's disagreed,
one value was decided per rule on 2026-10-07, and the doctrine states the reason
in place. A row reading *agree* was checked and needed no change.

| Rule | This pack before | The tool says | Decided | Why |
|---|---|---|---|---|
| RC-01 named curves | `0.23,1,0.32,1` · `0.77,0,0.175,1` · `0.32,0.72,0,1` | the same three (rows 10–11) | agree | one source |
| RC-02 `ease-in` on an exit | kept for an element leaving the screen entirely | never on UI; exits ride `ease-out` (row 11) | no exit exception | the doctrine's own tree already sent exits to `ease-out` |
| RC-03 modal and drawer | DUR-SPATIAL 200–300 ms; 500 only as DUR-SHEET-MOBILE | 200–500 ms (rows 10–11) | this pack's rows | the source's 500 contradicts its own under-300 rule |
| RC-04 UI ceiling | at or under 300 ms | under 300; escalate over 300 without a reason (row 12) | agree, 300 passes | both gates fail 301 |
| RC-05 default spring | `duration 0.5, bounce 0.2` preferred | `duration 0.5, bounce 0.2` (row 10); critically damped by default, bounce after a flick (row 13) | `duration 0.4, bounce 0` by default; `bounce 0.2` after a flick or drag release | a default with bounce contradicted "keep it out of most UI" |
| RC-06 `transition: all` | not addressed | first escalation trigger (row 12) | banned in §5 | it animates whatever changes next, layout included |
| RC-07 `scale(0)` | not addressed | never; start from 0.95, band 0.9–0.97 (rows 10–11) | banned in §5; enter from `scale(0.95)` | nothing real appears from a point |
| RC-08 reduced motion | collapse to static or instant | fewer and gentler, not zero; keep opacity and colour (rows 11, 13) | movement collapses; an opacity or colour change carrying state may stay | both remove movement; neither licenses a slower slide |
| RC-09 pure-fade entrance | allowed under reduced motion and where a pack prescribes it | escalation trigger (row 12) | allowed in those two cases | the fade is the reduced-motion answer, not an omission |
| RC-10 full-height viewport | `svh`, with `dvh` behind `@supports` | `100svh` for a hero, `100dvh` for an app shell (row 14) | the tool's split | `dvh` shifts a hero mid-scroll |
| RC-11 typeface | the pack names it | system font by default (row 13) | the pack's face | identity is the pack's; `MOTION_DOCTRINE.md` §8 names the swap as drift |

The installed tool files hash identically to the rows above (checked
2026-10-07 for `emil-design-eng`, `animate`, `animate-expo`, `review-animations`,
`improve-animations`, `find-animation-opportunities`, `animation-vocabulary`,
`apple-design`, `mobile-native` and `break-ui`). A newer tool commit reopens this
table rather than overriding it.

## Third-party notices

Rows 10, 15 and 16 carry source text, so the source's notice travels with it.
Each adapted passage also names its source where it sits: the opening of
`MOTION_DOCTRINE.md`, the dials in `SKILL.md`, the closing note of the
default-looks section in `SHELEG_DESIGN.md`, and the motion section of the
condensed Cursor rule that ships beside this skill.

### emilkowalski/skills (row 10)

```text
MIT License

Copyright (c) 2026 Emil Kowalski

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### Leonxlnx/taste-skill (row 15)

```text
MIT License

Copyright (c) 2026 Leonxlnx

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### anthropics/skills — frontend-design (row 16)

The "three default looks" section of `SHELEG_DESIGN.md` is adapted from
`skills/frontend-design/SKILL.md` in `anthropics/skills` at commit
`2235be7c60b551f5de82ade908fd3816455afcda`, licensed under the Apache License,
Version 2.0. You may obtain a copy of the License at
<http://www.apache.org/licenses/LICENSE-2.0> or read the copy shipped beside the
source at
<https://github.com/anthropics/skills/blob/2235be7c60b551f5de82ade908fd3816455afcda/skills/frontend-design/LICENSE.txt>.
Unless required by applicable law or agreed to in writing, software distributed
under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR
CONDITIONS OF ANY KIND, either express or implied. The source carries no
`NOTICE` file. Changes: reworded, restated as a numbered list, and answered with
this pack's rule that values come from a pack.

## What is NOT in the knowledge package

The knowledge package is doctrine and method only. It deliberately excludes:

- **the launcher** — installation machinery is not knowledge;
- **any foreign router or hook** — another pack's control flow is not adopted,
  only observed;
- **any API or font SERVICE** — a runtime dependency is not vendored knowledge;
- **images and fonts** — **no binary asset is vendored.** Cloning a repository
  under its licence does NOT automatically clear the third-party assets inside
  it, and this pack makes no such promise: an asset's own licence is a separate
  question, so assets are referenced by their upstream, never copied in.
