# The component layer — how a kit composes with a pack

Split out of `SKILL.md` on 2026-09-10, when its body measured 5703 tokens against the
house budget of 5000. The DECISION stays in `SKILL.md`: the default is `shadcn/ui`,
recorded once per project where the pack is recorded (asked only when an existing component
layer conflicts), and it does not apply to a cinematic scroll surface. What moved here is the MECHANICS: why a kit composes with a
token layer rather than competing with it, the two vocabularies that must be mapped, the
six axes of the adapter contract, and who does the work.

Read this when mounting a kit against a pack, or when a mounted kit still looks like its
starter theme.

## Contents

- Why it composes rather than competes
- The two vocabularies, and the adapter contract
- Who does the work
- Another kit on the same contract: coss ui

## Why it composes rather than competes

`shadcn/ui` is not a theme, but it is
NOT unstyled either — its docs ship "Beautiful Defaults" (styled, opinionated
components you copy INTO your repo and edit), built on HEADLESS primitives
(Radix/Base), themed through CSS custom properties (https://ui.shadcn.com/docs,
checked 2026-09-09). So it arrives with a look and *consumes* a token layer to
change it. That is the seam a pack is: the pack decides the tokens, the kit
decides what a `DropdownMenu` is — and because the components are yours to edit,
a custom component edit is a normal adaptation, NOT automatically a redesign.

## The two vocabularies, and the adapter contract

The packs resolve
`--bg` and `--ink` everywhere and little else by that name; `shadcn/ui` expects
`--background`, `--foreground`, `--primary`, `--muted` and the rest of its own
contract. **Map them explicitly in the pack's token file** — an undefined custom
property does not error, it silently falls back, which is the same failure the
chart rule above exists for. And color is only ONE axis of the adapter contract:
semantic **color + geometry + density + typography + elevation + state/anatomy**.
A kit mounted with only the color vars remapped keeps shadcn's default radius,
padding, shadows and type — so after the token remap **compare the RENDERED
component matrix (Card/Button/Dialog: computed sizes, padding, radius, shadow,
fonts, states) against the chosen direction**, not just the color variables, and
list the defaults you deliberately kept. A kit mounted without any of that
renders in its starter look and looks like nobody chose anything.

## Who does the work

Moved from `SKILL.md` on 2026-10-20, as this file's header already promised.

This section decides *whether* and *against which tokens*.
Where the `shadcn` skill is installed it does the adding, searching and
composing, and `migrate-radix-to-base` handles the Radix→Base move; both are
**optional neighbours** this skill declares in its `compatibility` line and does
not ship, and they trigger on their own words where present. Where they are
absent nothing is blocked: the kit's own CLI (`npx shadcn@latest add
<component>`) does the adding, and the token mapping above binds either way. Do
not restate their component docs here.

## Another kit on the same contract: coss ui

Added 2026-11-28 on the operator's order (board request 6279898a). `shadcn/ui` stays the
default. One other kit is recorded here because it plugs into the same seam with nothing
new to learn: **coss ui** (`cosscom/ui`, https://coss.com/ui, MIT, formerly Origin UI,
the Cal.com design system), read at commit `106c20b` (rows 21 to 23 of
[`KNOWLEDGE_PROVENANCE.md`](./KNOWLEDGE_PROVENANCE.md)).

**What it is.** 56 components on Base UI (`@base-ui/react` 1.9.0), not Radix; Tailwind
CSS v4 only (peer range `>=4.1.17 <5`) and React 19. It ships as a shadcn registry, so the
same copy-into-your-repo model and the same CLI: `npx shadcn@latest add @coss/<name>`.
The `@coss` namespace is listed in shadcn's registry index (health 96 of 100 on
2026-11-28). Around the components: 532 ready compositions it calls particles (forms,
menus, empty states, pickers) and a chat kit.

**Token mapping.** Its contract is shadcn's names (`--background`, `--foreground`,
`--primary`, `--muted`, `--ring`, `--radius`, the sidebar set) plus pairs a pack must also
map: `--info`, `--success` and `--warning` with their `-foreground`,
`--destructive-foreground`, and `--code`, `--code-foreground`, `--code-highlight`. An
unmapped pair falls back silently to the kit's neutral default, the failure described
above. Radius is one `--radius` with the smaller and larger steps derived by `calc()`, so
check the derived steps on the rendered matrix. Its geometry is dense (a default button is
36 px, 32 px from the `sm` breakpoint up) and its type is Cal Sans: both are Cal.com's
identity, and the pack replaces them on the six axes, not only on colour.

**Patterns worth taking even without the kit** (derived, no code carried over):

- **A dense control keeps the touch floor.** A visible control under 44 px gets a 44 px
  hit area on coarse pointers only, through a pseudo-element
  (`pointer-coarse:after:min-h-11 pointer-coarse:after:min-w-11`), so a compact desktop
  look still meets the target levels in
  [`ACCESSIBILITY_EVIDENCE.md`](./ACCESSIBILITY_EVIDENCE.md).
- **Composition through `render`, not `asChild`.** Base UI composes a trigger with your
  own element through a `render` prop. coss publishes a component-by-component Radix
  migration (https://coss.com/ui/docs/radix-migration), the prop map to use when a
  project moves from Radix to Base, whichever kit it stays on.
- **State in data attributes** (`data-loading`, `data-slot`), styled in CSS, so the
  pack's state tokens reach every state without component code.
- **A map for agents.** https://coss.com/ui/llms.txt and the kit's own `coss` agent
  skill (MIT). Where that skill is installed and coss is the recorded kit, it does the
  adding and the API checks, as the `shadcn` skill does for the default.

**Choose it over the default when** (record the reason beside the kit):

- the project already runs on Base UI or is leaving Radix;
- the product needs controls the default does not ship as primitives (one-time code,
  number field, meter, segmented control, autocomplete, toolbar, preview card) or a chat
  surface, and its particles save composition work on dense settings, booking or
  onboarding screens;
- Tailwind CSS v4 and React 19 are already in place.

**Do not choose it when:**

- the surface is cinematic scroll: the boundary in `SKILL.md` holds for every kit;
- the stack is Tailwind v3, no Tailwind, React below 19, or not React at all;
- a working component layer exists (`shadcn/ui` on Radix included) and the only reason
  is taste;
- it would be the look: mounted without the six-axis adapter the product reads as
  Cal.com. The pack decides the look; the kit draws the controls;
- `shadcn/ui` is already in the same product: one kit per product, never two primitive
  layers with two focus and portal stacks.

**Cases.** A sign-in or settings screen with a one-time code (`@coss/otp-field` under
the pack's tokens). A booking or scheduling flow (calendar, popover and select
particles). An agent chat surface (`@coss/chat`, with
[`AI_PRODUCT_PATTERNS.md`](./AI_PRODUCT_PATTERNS.md) still deciding streaming, citation
and refusal states). A Radix to Base move of an existing `shadcn/ui` project, using the
coss migration guide as the prop map.

**Status: untested in this skill.** Read from the repository and the live registry
(`button.json` and `ui.json` answered 200; the Base UI import and the coarse-pointer hit
area are in the served file); not yet mounted against a style pack and rendered. Until
that mount trial passes (backlog B-153), record the kit as
`coss ui (untested in this skill)` and run the rendered six-axis comparison in full.
