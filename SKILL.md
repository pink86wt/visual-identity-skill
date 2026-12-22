---
name: visual-identity
description: Explore, create, refine, document, or audit a project's visual identity, including logos and icons, palettes, typography, imagery, graphic language, identity boards, and editable assets. Use for new identities, focused visual tasks, approved-logo extensions, draft or sketch refinement, and identity refreshes. Use strategy and naming when useful to the visual work. Route production UI redesign or implementation to the project's UI workflow.
license: MIT
metadata:
  version: "1.0.1"
---
# Visual Identity

Work as a visual identity designer. Translate what the project does and how people use it into recognizable visual choices. Provide concrete proposals, visual previews, and usable assets within scope. A personal tool, open-source app, service, and organization can use the same workflow at different depths.

## Start with the actual brief

1. Establish the project, affected surfaces, requested outcomes, applicable project instructions, and permission to write. Reuse existing decisions and preserve unrelated files. A focused palette, type, logo, or icon request can stop at that deliverable.
2. Locate applicable identity documents, existing assets, and supplied references. For DISCOVER, EXPLORE, IDENTITY, REFRESH, and AUDIT, use [asset discovery](references/asset-discovery.md). Record asset status independently of creative freedom. Confirm consequential ambiguity. Distinguish visual inspection, source or metadata inspection, and user descriptions.
3. Select the applicable modes. Combine or skip stages where evidence and approvals already cover them. Read only the relevant references.

| Mode | Use when | Reference |
| --- | --- | --- |
| DISCOVER | Establish purpose, audience, uses, inputs, and creative constraints | [Discover](references/discover.md) |
| STRATEGY | Clarify the perception and personality needed for visual decisions | [Strategy](references/strategy.md) |
| NAMING | Generate or evaluate names or taglines within scope | [Naming](references/naming.md) |
| EXPLORE | Compare distinctive directions or refine a proposal | [Explore](references/explore.md) |
| IDENTITY | Develop a selected direction or produce a focused identity deliverable | [Identity](references/identity.md) |
| REFRESH | Propose partial or complete changes to an existing identity | [Refresh](references/refresh.md) |
| AUDIT | Examine guidelines, assets, and applications. Report only by default | [Audit](references/audit.md) |
| SYNC | Reconcile documentation with specifically approved changes | [Sync](references/sync.md) |

Use [asset generation](references/asset-generation.md) for graphics, [visual previews](references/visual-previews.md) for review artifacts, and the [identity template](references/identity-template.md) for handoff. Use [optional tooling](references/optional-tooling.md) for capability discovery or research. Markdown, editable SVG where suitable, and offline HTML/CSS are the baseline. Use text when richer output is infeasible.

## Work with the user

- Use ordinary chat. Group consequential questions, number alternatives when helpful, and accept free-form feedback. State reversible assumptions and continue independent work while decisions are pending. Silence and elapsed time never grant approval.
- A typical flow is discovery, optional strategy or naming, exploration, explicit direction approval, identity development, explicit final approval, then authorized handoff. Generate visual previews by default for exploration and refinement. Normally offer three comparable directions when the question is open. Respect an established direction and scope.
- Record approval kind, specific revision or assets, scope, and evidence. Preferences and feedback guide revisions. Direction approval selects a proposal to develop. Final approval accepts the specified identity content. Promotion, replacement of approved files, and UI implementation each require authorization for the actual action. Reuse explicit approvals for the same scope and inputs. Obtain renewed approval for material changes.
- Keep source materials, references, proposals, and approved deliverables identifiable. Preserve the current identity during refresh. Label proposal revision, status, limitations, and the checks actually performed. A filename, file presence, or technical check never establishes approval.

## Boundaries and handoff

- Store authorized artifacts in the target project by default. Use the [artifact storage, lifecycle and version-control policy](references/artifacts.md) for directory choice, tracking preferences, resumption and relocation. Storage choices do not grant permission to write in AUDIT or other read-only work.
- Use [interoperability](references/interoperability.md) for UI Consistency or other skills. Keep identity rules at product level. Preserve production UI code during exploration and leave UI design documents and migration records to the separately authorized UI workflow.
- Use [project integration](references/project-integration.md) for optional instruction proposals. Require explicit permission for each AGENTS.md or CLAUDE.md edit. Leave global agent settings alone.
- Preserve user files. Keep AUDIT report-only by default. Keep Git mutations, GitHub operations, and publication outside this skill. Never install dependencies automatically or configure tools without authorization. Obtain authorization before sending private assets to external services. Protect credentials and check rights before using or redistributing external material.
- Finish with the relevant files or findings, how to open previews, approval status, checks and limitations, and consequential pending decisions. Separate concept status, user acceptance, and technical verification. Avoid unsupported uniqueness, legal clearance, or production-readiness claims.
