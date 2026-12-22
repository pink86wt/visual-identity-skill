# Visual Identity

Version **1.0.1** · MIT · Mirella Cetronio

A reusable Agent Skill for designing, refining, documenting and maintaining visual identities. Use it for a personal project, an open-source app, a website, a mobile app, a product, a service or an organization. It supports a single app icon, palette or type decision as well as a complete identity. The baseline uses Markdown, editable SVG and standalone HTML/CSS, with zero mandatory external dependencies.

## Install from a local copy

Copy this whole folder, including its references and assets, into the applicable skill directory. Keep `SKILL.md` directly inside the destination. Choose one scope per agent and review an existing copy before replacing it.

| Agent | Project installation | Personal installation | Explicit invocation |
| --- | --- | --- | --- |
| Codex | `.agents/skills/visual-identity/` | `~/.agents/skills/visual-identity/` | `$visual-identity` |
| Claude Code | `.claude/skills/visual-identity/` | `~/.claude/skills/visual-identity/` | `/visual-identity` |
| OpenCode | `.opencode/skills/visual-identity/` | `~/.config/opencode/skills/visual-identity/` | Ask OpenCode to load `visual-identity` through its skill tool. Current OpenCode also documents `@visual-identity` |

For example, for a project-local Claude Code installation, run from the target project's root after substituting your source path. Use a fresh destination.

```sh
mkdir -p .claude/skills
cp -R "/absolute/path/to/visual-identity" .claude/skills/visual-identity
```

For personal installation, use the personal directory in the table. The same `SKILL.md` works across agents, with optional Codex UI metadata in `agents/openai.yaml`. Discovery and tool availability vary by client version and settings. If discovery fails, verify the folder name and scope, workspace trust, skill permissions and duplicate installations, then reload or start a fresh session. [Codex](https://learn.chatgpt.com/docs/build-skills), [Claude Code](https://code.claude.com/docs/en/skills), [OpenCode](https://opencode.ai/docs/skills/)

### Installation via Skills CLI

Install from the [Visual Identity repository](https://github.com/pink86wt/visual-identity-skill) using the Skills CLI.

```sh
npx skills add pink86wt/visual-identity-skill --skill visual-identity
```

[Skills CLI documentation](https://github.com/vercel-labs/skills)

## Operating modes

| Mode | What it delivers |
| --- | --- |
| DISCOVER | A scoped brief and inventory of relevant assets, constraints and open decisions |
| STRATEGY | A proportionate purpose, audience and perception brief that informs visual choices |
| NAMING | Optional name or tagline exploration, comparison and linguistic considerations |
| EXPLORE | Distinct visual directions or an iteration, normally with a comparable visual board |
| IDENTITY | Usable identity assets, guidance and representative applications for the selected scope |
| REFRESH | A scoped proposal that preserves the current identity during review |
| AUDIT | Read-only findings with evidence, priorities and possible resolutions |
| SYNC | Documentation reconciled with explicitly approved changes |

Modes work independently and in combination. Start from an approved logo, a draft or sketch, a visual reference, a product idea, a blank slate, a partial or complete refresh, or any combination. Existing assets can include image files, screenshots, PDFs, Figma documents, repositories, sites, fonts and palettes. Existing docs and established names carry forward within their approved scope.

[Asset discovery](references/asset-discovery.md) records two independent things: status (`approved`, `draft`, `reference`, `observed`, `rejected`, `missing`) and creative freedom (`locked`, `refinable`, `replaceable`, `open`). An approved logo may be locked while the palette is refinable. File presence gives evidence of existence. Approval and permission to replace require explicit evidence. A reference can apply to one feature, such as composition or type, with the rest open.

## Example workflows

**New open-source tool.** “Explore a visual identity for a field-note tool. Compare three directions using the same sample content, editable logo concepts, and a standalone identity board.” Select a direction, refine the asset set, and approve the final revision for handoff.

**Approved logo and a narrow need.** “Keep the current logo and name. Propose a palette and typography for printed maps and the project site. Show light and dark applications.” The existing mark anchors the preview and the task can end with the palette and type rules.

**Draft icon.** “Use this sketch to propose two editable app icons. Preserve the sketch, explain what you kept, and show both at 16 and 32 pixels.” Keep the exploration separate from active application assets.

**Refresh and maintenance.** “Review the current BRAND.md. Explore a partial refresh for imagery and type, with a proposal in BRAND.next.md.” The active guide stays in place during review. Use SYNC for the approved docs once the relevant changes and promotion are authorized. Use AUDIT on its own for a report.

## Outputs and approvals

- **Graphics.** SVG masters and suitable logo, icon, monogram and pattern variants where feasible. A raster inside an SVG remains raster. A live-text SVG can require a particular font. PNG conversion and physical or print proofing depend on available tools.
- **Previews.** Use comparable content, dimensions, tests and applications across directions, with the same level of craft. Standalone HTML previews can open directly with a browser's File > Open or by double-clicking. See the [fictional Field Fold board](examples/field-fold.html) and its [example guide](examples/README.md).
- **Documentation.** One `IDENTITY.md` plus relevant assets can be sufficient. Existing `BRAND.md`, `VISUAL-GUIDELINES.md`, and comparable formats are supported. Add a logo guide, inventory, standalone identity book or application examples when scope warrants. Use `IDENTITY.next.md` or an equivalent during refresh.
- **Review.** Reply in ordinary chat using numbered options or free-form notes. Refine individual choices or combine compatible elements. Direction selection, final acceptance, file promotion or replacement, UI direction, and UI implementation are separate decisions. Approval identifies scope and revision. Material changes need renewed approval. Silence carries no approval.

The skill reports technical checks and visual inspection separately, and labels substitutions, placeholders and outstanding checks. An optional generator, browser, vector editor, exporter, font inspector or design connector can improve the work. [Optional tooling setup](references/optional-tooling.md)

## Where artifacts live

The skill stores authorized documentation, proposals, artwork and previews in the target project by default. It reuses existing directories and keeps exploration separate from production assets. Git tracking is a separate choice. The skill recommends versioning permanent guides and assets required by the app, defaults to recommending local-only exploration, and follows your preference for working documents and project-specific exceptions.

Ignored files remain available to sessions with access to the local workspace. Git does not automatically share them with collaborators or other machines. The skill can propose ignore rules and checks for tracked matches before recommending them. Changes to ignore files require explicit approval. When an external location is necessary, the skill explains why, gives the exact location and proposes moving the artifacts into the project when feasible. [Artifact storage, lifecycle and version-control policy](references/artifacts.md)

## UI and skills interoperability

UI Consistency v1.2.1 and later compatible versions can consume approved identity rules in INIT and use pending refresh directions as conditional inputs in REDESIGN. Identity guidance supplies approved marks, visual principles, roles, pairings and assets. UI Consistency interprets those in `DESIGN.md`, `DESIGN.next.md`, `UI-MIGRATION.md` and the separate implementation workflow. Identity approval, UI design approval and UI implementation authorization have distinct scopes. See [the handoff guidance](references/interoperability.md).

For a combined refresh and redesign, the two workflows can share a project-local comparison board and link to it from their respective proposals.

Other design, accessibility, image generation, branding, content and Git workflow skills can supply context. Conflicts are reported against approved guidance and evidence. This skill requires none of them. Optional AGENTS.md or CLAUDE.md integration starts with a [project-specific proposal](references/project-integration.md) and each file needs its own edit approval.

## Safety and license

Preserve approved work and unrelated changes. Keep proposals out of production application code. The skill leaves repository mutations, GitHub operations, and publication outside its workflow. Authorize external transfers of private assets separately. Verify rights for any font, imagery or third-party artifact used in a deliverable. Diagnostic, rendered or preliminary search results carry only the scope actually checked.

The skill instructions, examples and artwork are original and distributed under the [MIT license](LICENSE). See [research and acknowledgments](ACKNOWLEDGMENTS.md), the [changelog](CHANGELOG.md), and [validation record](tests/validation.md).
