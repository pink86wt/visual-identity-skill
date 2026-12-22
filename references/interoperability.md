# Interoperability

Visual Identity works by itself. Use other skills' outputs as contextual input with source, scope, evidence and approval status. Frontend and visual-quality skills can contribute application critiques and ideas, accessibility skills can verify specific issues, image tools can make imagery or mockups, branding and content skills can supply approved narrative or voice, and Git workflow skills can handle an independently requested repository workflow. Never delegate an action to bypass scope or approval. These skills are optional and their availability and recommendations vary.

## UI Consistency v1.2.1 and later compatible versions

| Project material | Responsibility |
| --- | --- |
| `IDENTITY.md`, `BRAND.md` or equivalent | Product identity and approved visual language |
| `IDENTITY.next.md`, `BRAND.next.md` or equivalent | Proposed identity changes and their scoped approval status |
| `DESIGN.md` | Implemented UI design system and conventions |
| `DESIGN.next.md` | Proposed UI design system and status |
| `UI-MIGRATION.md` | UI migration scope, adoption and progress |
| Application source | Actual interface implementation |

Use an identity-level handoff when requested or appropriate. Give source links, project or surface scope, revision, approval status, asset locations and permitted variants, color roles and verified pairings, typographic character and roles, geometry, icon and imagery guidance, and any unresolved limitations. UI Consistency translates those into UI-specific semantic tokens, hierarchy and components. Keep identity records concise and leave UI design documents, migration tracking, and code to the separately authorized UI workflow.

- **INIT.** Supply the relevant approved identity for a new UI. When no identity exists, UI Consistency can continue with UI conventions. Leave proposed identity guidance clearly provisional.
- **REDESIGN.** Use current identity for new UI directions. Label a UI option relying on `IDENTITY.next.md` as conditional. Defer implementation that depends on a changed identity until its applicable final approval, UI direction approval and UI implementation authorization exist.

For an authorized combined identity refresh and UI redesign, coordinate locations and tracking preferences using the [artifact policy](artifacts.md). Reuse an existing project-local exploration workspace where appropriate. For example, `docs/redesign/r01/` could hold a single comparative preview linked from the matching identity and UI proposals. Reference existing authorized assets and coordinate revision and status across the proposals so each decision has one source. Keep approved identity guidance and assets accessible to UI Consistency even when the shared exploration is local-only.

Keep identity direction selection, final identity acceptance, UI design direction approval, and UI implementation authorization distinct. Identity refresh authorizes no UI redesign. Promotion or replacement of approved identity files requires explicit authorization for the action.

When recommendations conflict, report the sources, approval status, scope and impact. Documented exceptions may resolve the issue. If there is a consequential conflict, ask which scope or rule to apply. Where an accessibility, security, or functional defect exists, identify it and offer a viable alternative. Preserve approved decisions and apply changes only within the given authority.
