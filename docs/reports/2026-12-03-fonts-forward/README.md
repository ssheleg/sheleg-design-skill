report: 2026-12-03-fonts-forward · project sheleg-design · kind decision record

# Owner forward: "agents default to the same fonts", OpenMono and Allo

Source: board request 4e5edaf1-2535-4f5f-94aa-19fc5d1181c0 (thread 46698dfe-a9d9-4572-8126-9e018bc311fd),
owner Telegram message f00be714-a02b-5cb1-9a9c-f5151b896495, 2026-12-03. Attachment copied to
[source/tips-ai-post.jpg](source/tips-ai-post.jpg) (sha256 b4f4b9eebd32d8bcb243bb2af1b9df111090595d6a61587baab1b8ae0c2d1436).

## Facts checked (2026-12-03, project sites)

| Font | Licence | Cyrillic | Axes / styles | Source |
|---|---|---|---|---|
| OpenMono | SIL OFL 1.1 ("personal, open source and commercial work alike") | yes, one of six scripts; 3,527 characters | not variable: 90 static files, 9 weights (100–900) × 5 widths × upright/italic | https://openmono.com/, https://github.com/anomalyco/openmono (OFL.txt) |
| Allo | SIL OFL | yes: Russian, Ukrainian, Belarusian, Bulgarian, Macedonian | variable: `wght` 100–900, `ROND` 0–100, `opsz` 9–32 | https://allo.joshpuckett.me/, https://github.com/joshpuckett/allo |

Licence and glyph claims are read from the project pages, not from the font files; the
glyph test in TYPE_CRAFT.md ("Missing glyphs: test the actual character set") still applies
before either face ships.

## Decisions

| Claim | State | Reason |
|---|---|---|
| "Agents default to the same fonts" needs a rule | already covered | SLOP_MARKERS.md V015 (S2, `lint:default-font`): Inter, Roboto, Arial or the system stack shown with no declared reason is a finding. No new rule. |
| Name OpenMono as a typography candidate | experiment | OFL and Cyrillic pass. Try it as the mono face in the next pack or product UI that needs one (terminal, code, data cells); promote to a named candidate after one shipped surface passes the glyph test. |
| Name Allo as a typography candidate | experiment | OFL, Cyrillic, and the `ROND` axis is a real differentiator against default sans. Same promotion condition as OpenMono. |
| Add a fixed "approved font list" to the skill | rejected | A list becomes the next default and recreates the problem V015 targets. Reopen if V015 findings show agents still landing on the same faces after this. |

No skill text changes in this record.
