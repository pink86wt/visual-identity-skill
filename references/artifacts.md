# Artifact storage, lifecycle and version control

## Choose project-local locations

Store authorized generated artifacts in the target project by default. This includes identity documentation, proposals, visual direction boards, moodboards, logo concepts, SVGs, HTML previews, type specimens, palettes, reference inventories, mockups and intermediate revisions. Check the project's existing locations and preferences first. Use dedicated project-local paths for exploration, separate from approved assets, production imports and deployment paths. Keep source references identifiable. A focused task may only need one file in an existing directory.

The following layout is one option for a project without established conventions.

```text
project/
├── IDENTITY.md
├── IDENTITY.next.md
├── docs/
│   └── identity/
│       ├── visual-guidelines.md
│       └── exploration/
│           ├── r01/
│           │   ├── index.html
│           │   └── concepts/
│           └── r02/
└── assets/
    └── identity/
        ├── logos/
        └── icons/
```

Adapt the example to the project. Storage preferences grant no write permission. Keep report-only AUDIT and other read-only work free of file creation, including directories, previews and reports.

Use external storage only at the user's explicit request, when actual environment or write-access restrictions prevent project-local storage, or when an authorized external design workflow requires it. Documents, Desktop, Downloads and temporary external workspaces are outside the default. Confirm the artifact write is in scope and the destination is permitted. Explain why external storage is needed, report the exact path or design location, and propose relocation into the project when feasible. External transfer of private assets requires its own authorization.

## Classify artifacts and choose tracking

Choose the storage path and Git tracking independently. Follow project preferences for each class and its directories. Classify files by their intended use and approval status.

| Class | Examples | Default guidance |
| --- | --- | --- |
| Permanent identity documentation | `IDENTITY.md`, `BRAND.md`, approved visual guidelines and identity books, final asset inventories | Keep accessible to future sessions and downstream skills. Recommend versioning where appropriate. |
| Active working documentation | `IDENTITY.next.md`, `BRAND.next.md`, pending decisions, asset discovery inventories, creative constraints and approval records | Keep available during exploration and refinement. Let the user choose versioned or local-only storage. |
| Exploratory artifacts | Alternative marks, draft SVGs, moodboards, identity boards, HTML previews, rejected directions, intermediate revisions and temporary mockup assets | Recommend project-local, non-versioned storage by default. Honor project-specific alternatives, including versioned exploration. |
| Approved deliverables | Final logos, app icons, favicons, approved illustrations and graphic elements, production-ready variants | Use established asset conventions. Recommend versioning assets the application needs. Require authorization for promotion, relocation or replacement of approved assets. |

Generated files carry no expectation of a commit. Ignored documentation and assets remain usable by agents with local access and retain their lifecycle status. Explain that Git will not automatically make those files available to collaborators or other machines. Keep approved identity documentation linked to stable, accessible assets. Keep permanent tracked documentation and production code independent of ignored exploratory artifacts. Working records may link local-only previews and should label that availability when it matters.

## Propose Git ignore rules

When useful, propose rules adapted to the actual paths and preferences. This example applies to a dedicated local exploration directory in a project-root `.gitignore`.

```gitignore
# Local visual identity exploration
/docs/identity/exploration/
```

If the user prefers local-only working documentation, optionally propose a narrow rule such as `/IDENTITY.next.md`. Use read-only inspection to check proposed matches against the tracked file list as well as local paths. An ignore rule does not untrack files. Flag already tracked matches and narrow rules that would cover approved documentation, production assets or work intended for version control.

Require explicit approval before any edit to `.gitignore` or `.git/info/exclude`. Leave Git operations such as staging, untracking, commits and pushes to the user's repository workflow. Never automatically ignore approved documentation or production assets, or untrack, remove or delete files.

## Keep active work discoverable

Use stable project-relative paths where practical. In the existing proposal or working record, identify the active revision, creative constraints, unresolved decisions, scoped approvals and matching preview paths. Label local-only or external paths when availability matters and report them at handoff. On resumption, look up recorded paths directly, including ignored files that default searches may omit. Confirm the active revision and scoped approval before continuing. Use existing documentation for this record as scope permits.

Update the current proposal and matching preview together. Preserve original user-provided assets and the revisions that approvals refer to. Retain rejected concepts and historical revisions. Propose cleanup separately when appropriate. Apply the existing [approval and promotion gates](../SKILL.md#work-with-the-user).

For authorized relocation, check for destination conflicts and copy the artifacts and their dependencies to unused paths. Preserve originals through verification. Update affected document links and relative references in HTML, CSS and SVG, including links to images, fonts and other companion files. Check that the references resolve and open the relocated preview directly to verify standalone rendering. If rendering is unavailable, report the limit and retain the originals. Report the resulting paths and any remaining original copies. Handle removal of originals as separate cleanup.
