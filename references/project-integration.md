# Project instruction integration

Optional integration starts with a proposal in ordinary chat. Read applicable AGENTS.md, CLAUDE.md and scoped instructions first. Reuse equivalent existing guidance and avoid competing rules. Propose only the minimal text appropriate for the applicable file. In AUDIT, keep the proposal in the report. Ask for explicit approval per instruction file before writing. Leave global configuration untouched.

Example for a project that maintains approved guidance in `docs/identity/IDENTITY.md`:

> Consult `docs/identity/IDENTITY.md` for the approved visual identity and the referenced masters before changing project artwork or visual guidance. Use `visual-identity` for identity exploration, asset refinement, refresh proposals, or guideline maintenance. Keep current approved files intact during exploration and record proposed changes with their revision and status. Surface conflicts with existing UI rules or accessibility requirements and obtain the applicable approval before changing approved guidance or assets. Follow the established UI workflow for implementation.

Adapt the path and conditions to the real project. Mention active proposals only when useful, and keep skill installation independent of the instruction file. Integration helps agents discover applicable guidance when their runtime loads that file.
