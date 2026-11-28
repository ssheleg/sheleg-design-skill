---
report:
  id: sheleg-design-skill/2026-11-28-cosscom-ui
  title: "coss ui (cosscom/ui): what the design skill takes from it"
  kind: research
  project: sheleg-design-skill
  domains: [design-systems, accessibility, components]
  as_of: 2026-11-28
  status: active
  valid_until: 2027-05-27
  summary: >-
    coss ui is an MIT React component library on Base UI and Tailwind CSS v4, the Cal.com design
    system and the successor of Origin UI, served as a shadcn registry under @coss. The skill records
    it as the one other kit on the shadcn/ui contract, with when to pick it and when not, the token
    pairs a style pack must add, three patterns worth taking without the kit, and an untested mark
    until a mount trial against a pack passes.
  sources:
    - {name: "cosscom/ui repository at 106c20b", url: "https://github.com/cosscom/ui/tree/106c20b698cad8f7a3f549fd55747a641c8cfd40", read_at: 2026-11-28}
    - {name: "coss ui docs map for agents", url: "https://coss.com/ui/llms.txt", read_at: 2026-11-28}
    - {name: "shadcn registry index", url: "https://ui.shadcn.com/r/registries.json", read_at: 2026-11-28}
    - {name: "mui/base-ui repository", url: "https://github.com/mui/base-ui", read_at: 2026-11-28}
---

# coss ui (cosscom/ui): what the design skill takes from it

**Order.** The owner, Telegram 2026-11-28 13:27 UTC, relayed by the Fabric CEO (board request 6279898a,
thread 6f46690f): «Посмотри что есть тут полезного в нашем мозги по дизайну разработки туда положи», with a
GitHub Radar card for `cosscom/ui`. The forwarded image is kept in [`source/`](source/cosscom-ui-radar-20261128.jpg)
(SHA-256 `48a135090fea0171bb827d94d6240b168da90d172233dbd0ba72f4af3fc498db`); it shows a coss.com product page
built with the kit.

**Where it landed.** `plugins/sheleg-design/skills/sheleg-design/COMPONENT_LAYER.md`, section *Another kit on
the same contract: coss ui*; provenance rows 21 to 23 in `KNOWLEDGE_PROVENANCE.md`; a pointer in `SKILL.md`; release
1.68.1.

## What was read (commit `106c20b`, 2026-11-26)

| Question | Answer | Evidence |
|---|---|---|
| Licence | MIT, copyright coss.com and Origin UI | `LICENSE` (SHA-256 `c5fd4e7b…c02227`) |
| Primitives | Base UI, `@base-ui/react` 1.9.0; Radix only in the legacy `apps/origin` | `packages/ui/package.json`; `apps/origin/package.json` |
| Styling | Tailwind CSS v4 (peer `>=4.1.17 <5`), CSS variables, `@theme inline` | `packages/ui/package.json`; `packages/ui/src/styles/globals.css` |
| Stack | React 19, Next.js 16 for the docs app | `packages/ui/package.json` peers |
| Components | 56 in `packages/ui/src/components`; the registry lists 59 ui items, 532 blocks (531 particle files), 9 lib, 3 hooks, 3 fonts, 2 styles | `ls`; `apps/ui/registry.json` (608 items) |
| Distribution | shadcn registry, `npx shadcn@latest add @coss/<name>`; `@coss` is in shadcn's registry index, health 96.3, ranking 97.0, first observed 2026-08-24 | `components.json` (`$schema` shadcn); `registries.json` read 2026-11-28 |
| Tokens | shadcn names plus `--info`, `--success`, `--warning` (each with `-foreground`), `--destructive-foreground`, `--code`, `--code-foreground`, `--code-highlight`; one `--radius`, steps by `calc()` | `globals.css` lines 9 to 69 and 162 onward |
| Accessibility | Base UI supplies roles, focus and keyboard; buttons draw a focus ring on `focus-visible`; a 44 px hit area on coarse pointers through `::after` | `packages/ui/src/components/button.tsx` line 11 |
| Reduced motion | handled in 11 source files (tabs, chat, global CSS) | `grep -rl 'motion-reduce\|prefers-reduced-motion' packages/ui/src` |
| Agent surface | `llms.txt`; an MIT agent skill `apps/ui/skills/coss` that also covers the move from shadcn on Radix | `apps/ui/skills/coss/SKILL.md` |
| Maintenance | 11,237 stars, 585 forks, pushed 2026-11-26, 65 commits since 2026-08-28; top contributors pasqualevitiello (1,013), nrjdalal (35), Peer Richelsen of Cal.com (7) | `gh repo view`, `gh api …/contributors`, `…/commits?since=` |
| Base UI trust | `mui/base-ui`, MIT, 11,518 stars, pushed 2026-11-28 (the MUI team) | `gh repo view mui/base-ui` |
| Live registry | `https://coss.com/ui/r/button.json` answers 200; it depends on `@base-ui/react` and `@coss/spinner` and carries the coarse-pointer rule | `curl` 2026-11-28 |

## What the skill takes, and what it leaves

**Taken.** (1) coss ui as the one other kit on the `shadcn/ui` contract, with a choose and a do-not-choose list
and four cases. (2) The token pairs a pack must map beyond shadcn's names. (3) Three patterns usable with any
kit: the coarse-pointer hit area that keeps a dense look above the 44 px house level, `render` in place of
`asChild` with coss's migration guide as the prop map, and state in data attributes.

**Left.** No component code, no Cal Sans, no particles copied: the skill paraphrases (rows 21 to 23 are `derived`).
`shadcn/ui` stays the default; coss does not replace any style pack or brand pack, which keep deciding the
look.

**Versus shadcn/ui.** Same model (copy into the repo, own the code) and CLI. coss is Base UI native and
publishes a Radix migration; it ships primitives shadcn/ui lacks (number field, meter, segmented control,
autocomplete, toolbar) and a chat kit; OTP and hover preview exist in both (shadcn's `input-otp`, `hover-card`). It requires Tailwind v4 and React 19, and it
arrives in Cal.com's look, so it needs the full six-axis adapter.

## Tested or untested

**Untested in this skill.** Read from source and the live registry; not mounted against a style pack and
rendered. Backlog B-153 holds the mount trial (one pack, Button, Dialog, Select, OTP field at three widths,
the six-axis comparison read back from computed styles).
