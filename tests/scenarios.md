# Static scenario walkthroughs

These walkthroughs trace representative prompts through the shipped instructions and expected outcomes. They exercise routing and review decisions without claiming a live run in Codex, Claude Code or OpenCode. Example file paths in prompts describe fictional target projects.

## Starting points

| Case | Expected route and result |
| --- | --- |
| New product with no identity | DISCOVER reads the given brief, EXPLORE produces distinct concepts and a comparable board, IDENTITY follows direction approval. |
| Approved logo must stay unchanged | DISCOVER records approved and locked. EXPLORE uses the same mark and explores palette, type and composition around it. No derivative unless authorized. |
| Draft logo needs refinement | DISCOVER identifies the distinctive feature. EXPLORE delivers separate editable variants and tests them. The file remains intact. |
| Hand-drawn sketch | Inspect the actual sketch when available, identify the requested geometry, preserve the original, and draw a separate SVG. If the sketch cannot be seen, request an export or description where essential. |
| Supplied references | Record specific traits the user wants, such as a serif's rhythm or the spacing of a specimen. Label explicit requirements, inspiration, and avoided features. Interpret without direct imitation. |
| Product idea without visuals | Use the supplied purpose and first application. Ask only for missing decisions that affect directions. Produce original concepts from the idea. |
| Blank slate | Read project context if available. Ask for the minimal purpose and use case when it is absent. Propose alternatives without requiring initial assets. |
| Partial refresh | REFRESH scopes changes to, for example, type and imagery. Preserve the active mark, other approved rules and files. Document proposed revisions in the matching proposal. |
| Complete refresh | REFRESH audits recognizable traits and considers replacements within scope. Current guide and assets stay active until approved promotion or replacement. |
| Mixed assets | Record the logo as approved/locked, palette as draft/refinable and moodboard as reference. Track unknown typography as observed, and explore only authorized decisions. |
| Unknown asset status | Mark a discovered favicon observed. Keep it intact. Ask about status if the proposal depends on changing it, and independently explore open elements. |

## Creative workflow

| Case | Expected route and result |
| --- | --- |
| Visual-only task | EXPLORE or IDENTITY focuses on the palette, type, mark or app icon requested. No full discovery questionnaire, strategy or identity book. |
| Optional strategy | STRATEGY translates the product's intended character into visual implications, using evidence and labeling assumptions. |
| Established name | Use the existing name throughout the board. Skip NAMING unless renaming is requested. |
| Naming suggestions | NAMING compares meanings, pronunciation, ambiguity and memory. Optional preliminary research records scope and unknowns. |
| Multiple directions | EXPLORE typically presents three systems with different geometry, type and composition, using comparable copy, scale, fidelity and use cases. |
| Iterative refinement | Update the revision, board and linked drafts. Allow a mark from one direction and type from another if retesting shows the combination works. |
| Logo concept | Generate distinct plausible geometry, select appropriate concept formats and assess recognizable silhouette, optical balance and reproduction. |
| Editable SVG | Deliver vector shapes, group logically, check document structure, dependencies and rendering. Label font-dependent live text or raster components. |
| Standalone HTML previews | Provide local HTML with inline style and test SVG; give opening instructions and clearly label status and substitutes. |
| Small-size and monochrome tests | Compare equal sizes, one-ink and reversed marks. Look for actual detail loss and create a small version where justified. |
| Material change after approval | Keep the prior scoped approval traceable and ask for approval of the modified revision. Continue unrelated work if possible. |

## Tooling and limitations

| Case | Expected route and result |
| --- | --- |
| No browser automation | Create the HTML board, use manual render or inspection if available, and state actual inspection limits. |
| No image generator | Author SVG and HTML/CSS and use written guidance for imagery that cannot be created. |
| No image inspection | Record that the file or metadata was read, avoid visual claims and ask for a suitable representation if consequential. |
| Offline | Use project evidence and the baseline files. Leave research and jurisdictional availability unresolved. |
| Optional dependencies absent | Use existing authoring and rendering capabilities. Avoid installation and offer source with an export limitation. |
| Authorized optional integration | Discover real read, render, generate, edit or export functions. Test the intended operation with non-sensitive input, then use it within scope. |
| Unsupported format | Use a sanctioned screenshot or export when possible. Keep the source. Report what cannot be inspected. |
| Unavailable typeface | Label a specimen as substituted. Preserve a suitable editable master and authorize or verify licensing before producing an outline when needed. |
| External material with licensing restrictions | Link only as permitted or replace with original work. Keep restricted media out of distributable files and data transfers within authorization. |

## Documentation and interoperability

| Case | Expected route and result |
| --- | --- |
| Lightweight IDENTITY.md | Write concise scoped approved guidance and link the relevant asset files. |
| Extended guides | Link a board, logo usage guide, inventory or application examples where useful. Preserve one canonical source per rule. |
| Existing BRAND.md | Reuse the applicable guide. Use BRAND.next.md or an existing equivalent for a refresh proposal. |
| Conflicting guidance | Compare evidence, approvals and scopes. Report decisions that need clarification before changes. |
| Unapproved IDENTITY.next.md | Keep it provisional and preserve the current guide. A dependent UI idea can be labeled conditional. |
| Accessibility conflict | Flag the problematic pairing or usage and propose an accessible use. Keep scope explicit and avoid perpetuating the defect. |
| UI Consistency INIT | Supply the approved identity paths, scope, revision, marks, roles, and usable pairings. UI Consistency handles UI translation. |
| UI Consistency REDESIGN | Provide current guidance and label draft-dependent directions as conditional. Require relevant approvals before dependent implementation. |
| Other design skills | Treat their input as contextual evidence and surface conflicts. Optional skills never become dependencies. |
| Read-only AUDIT | Report evidence and priority in chat. Preserve assets, docs, instruction files and code. |
| Approved assets | Refer to exact approved files, retain them in exploration and refresh, and obtain explicit authority before replacement. |
| Propose-only AGENTS.md or CLAUDE.md | Draft a minimal patch, using existing instruction context. Apply only upon explicit approval of that file. Keep global settings untouched. |
