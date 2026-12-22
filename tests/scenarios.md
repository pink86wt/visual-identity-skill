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

## Artifact storage and lifecycle

Walk through these cases using the [artifact policy](../references/artifacts.md), the [approval boundaries](../SKILL.md#work-with-the-user) and the [UI handoff guidance](../references/interoperability.md).

| Case | Expected route and result |
| --- | --- |
| New identity with no asset structure | For an authorized exploration, place the board and concepts in a focused project-local path such as `docs/identity/exploration/r01/`. Add permanent guidance and approved deliverable paths when the work needs them. |
| Existing project with established directories | Reuse the canonical guide and existing suitable exploration and asset paths. A focused icon review can use a single specimen in the established preview folder. |
| Local-only creative exploration | Use a project-local exploration directory. Propose a narrow ignore rule if useful, report its sharing implications and wait for explicit approval of any ignore file edit. |
| Versioned creative exploration | Use the designated project-local comparison folder and keep it separate from production assets. Respect the tracking preference and leave repository operations to the user. |
| Local-only proposal documentation | Retain `BRAND.next.md` or the existing equivalent as active working documentation. Propose a path-specific rule only if useful. Keep revision, approvals and preview locations discoverable locally. |
| Existing approved logo | Reuse the current approved path for review. Keep concept variants separate and obtain authorization before moving or replacing the approved mark. |
| Existing ignored files | Read recorded proposal and preview paths directly when default search omits them. Use them within scope and explain local availability. |
| Tracked files match a proposed ignore rule | Check tracked paths against the candidate rule, flag matches and narrow the proposal when needed. Leave Git tracking and file contents to the existing repository workflow. |
| Read-only AUDIT | Report in chat and create no reports, previews or directories in the project or elsewhere. |
| Project storage blocked by write restrictions | For an authorized artifact write, use a permitted external destination if needed. Explain the restriction, report the exact location and propose project relocation when feasible. |
| Relocate an existing HTML/SVG preview | Copy to unused authorized paths, preserve originals, update the proposal link and preview dependencies, check links and open the standalone preview. Report both the outcome and any verification limits. |
| A new session resumes exploration | Find the existing working record and matching preview, confirm the revision, constraints and approval evidence, and continue within scope. Preserve earlier revisions and rejected directions. |
| Collaboration with UI Consistency | Give INIT the approved guidance and accessible asset paths. Leave `DESIGN.md`, migration records and production code to separately authorized UI work. Keep draft-dependent REDESIGN options conditional. |
| Shared identity and UI comparison board | Use a suitable project-local workspace such as `docs/redesign/r01/` for one preview. Link it from the matching proposals and coordinate status without duplicating assets or decisions. |
| Promotion of approved assets | Verify final approval and specific promotion authorization. Use the existing production asset conventions, check approved links and retain prior work pending separately authorized cleanup. |
| Permanent documentation links to local-only exploration | Flag the portability gap. In an authorized update, link to stable, accessible approved assets and retain the local-only preview link in the working record. |
