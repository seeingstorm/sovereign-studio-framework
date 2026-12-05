# _README: 14_TEMPLATES

Read this file first. It is the index for this folder. Fetch only the file you need.

This repository is folder `14_TEMPLATES` in the studio file system: the MSA, SOW, SOP and charter masters, kept as markdown. It is marked `[mcp]`, so AI tools and the mac mini MCP server may read it, read-only.

## What goes here

- Contract and governance masters: MSA, SOW, SOP, charter, guides.
- Markdown only. One file per document. The highest revision is the current one.

## What does not go here

- Signed or client-specific copies. Signed copies go to `11_LEGAL`. Client work goes to `23_CLIENTS` (Proton).
- Drafts in Google Docs. Those stay in Drive `10_ENTITY-DRAFTS` until signed.
- Images, PDFs, keys and anything personal. `.gitignore` blocks the common cases.
- Copies or aliases of another file. One file, one home.

## Index

phase = the double diamond phase the file was made in (`1-discover`, `2-define`, `3-develop`, `4-deliver`).

| file | kind | revision | phase | source | status | themes |
| --- | --- | --- | --- | --- | --- | --- |
| `CHARTER.md` | charter | v1.0 | 4-deliver | si | production | governance, license, counter-pattern |
| `MSA_Template_R3.8.md` | template | R3.8 | 4-deliver | si | production | msa, sovereign-ai, payment-gates |
| `SOW-000_Template_R3.1.md` | template | R3.1 | 4-deliver | si | production | sow, scope, phases |
| `VISUAL_ARCHITECTURE_GUIDE_R1.0.md` | guide | R1.0 | 4-deliver | si | production | visual-syntax, geometry, markup |
| `README.md` | public readme | v1.0 | 4-deliver | si | production | overview, license, contributing |
| `LICENSE` | license | CC-BY-SA 4.0 | n/a | ext | fixed | license |

Listed in `README.md` but not in this repo yet: `SOP_Intake_Checklist.md`, `STYLE_SYSTEM_SKETCH_LIGHT.pdf`, `AXONOMATIC_DRAFTER_PROMPTS.md`.

## Naming

- Existing templates keep `NAME_Template_R<rev>.md`. External links and the copyright deposit point at these names. Rename forward, not backward.
- A new revision is a new file with a higher `R` number. The old one moves to `90_ARCHIVE`, not into a subfolder here.
- Working files that are not templates follow `YYYYMMDD_phase_source_description_v01.md`. Use lowercase, no spaces and no `&`.
- No subfolders until 10 or more files share one purpose.

## Keeping this index current

Update the index table in the same commit that adds, renames or removes a file. Check it on the friday sweep.
