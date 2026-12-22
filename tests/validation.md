# Validation record

## 1.0.1 · 2026-12-22 · macOS

| Check | Result |
| --- | --- |
| Manifest and OpenAI interface | Ruby Psych parsed both YAML files. Verified unique keys, the folder and skill name, the description, MIT license, string version `1.0.1`, all eight mode routes, invocation metadata and both icon paths. The skill-creator validator stopped at its PyYAML import. The Ruby and package checks covered the applicable manifest and structure checks using installed tools. |
| Documentation and package | Resolved 56 relative Markdown links and confirmed all 16 references are linked from the entrypoint. Checked whitespace and confirmed the package has no executable files, runtime dependency manifests or bundled fonts. |
| HTML, SVG and contrast | Rechecked the existing Field Fold markup, inline symbols, SVG downloads and matching vector geometry, shared application content and offline structure. Parsed all four SVGs with `xmllint` and reproduced all four specimen contrast ratios. |
| Git ignore diagnostics | Applied an example pattern to the existing index with a read-only query and confirmed that it reported the three matching tracked example SVGs. |
| Relocation fixture | Copied the Field Fold board and its SVGs into an isolated fixture, moved the board and downloads into separate destination paths, updated the proposal and HTML links, and verified that the local dependencies resolved and original bytes were preserved. This exercised file and link handling. The relocated board was not rendered. |

Reviewed all 16 [artifact scenarios](scenarios.md#artifact-storage-and-lifecycle) against the entrypoint, shared artifact policy and mode references. This was a static walkthrough. Live agent sessions, permission fallback in an agent, and end-to-end UI Consistency integration were not exercised. The prior rendering results below apply to the unchanged example files.

## 1.0.0

2026-12-22 · visual-identity 1.0.0 · macOS

## Automated checks

| Check | Result |
| --- | --- |
| Agent Skills manifest | Ruby Psych parsed both YAML files. Checks passed for unique mapping keys, matching folder/name, description bounds, license, string version and all eight mode routes. |
| OpenAI interface | Display name, description length, explicit invocation prompt and both SVG icon references passed. |
| Local documentation | 43 relative Markdown links resolved and all 15 skill references were linked from the entrypoint. |
| SVG structure | `xmllint` parsed four SVGs. Python checked SVG roots, viewBoxes, editable geometry, absence of external resources, and equality of the three download marks with the inline board symbols. |
| HTML structure | Python's standard HTML parser checked element nesting, heading and comparison counts, valid symbol IDs and references, local SVG downloads, shared application content and absence of scripts or runtime fetches. Browser rendering was checked separately. |
| Specimen text colors | WCAG relative-luminance calculations returned 9.96:1 for Contour Press, 9.30:1 for Survey Ledger, and 11.75:1 on chalk and 10.07:1 on lime for Switchback Tape. These cover the four named specimen pairs. |
| Package | The skill contains zero executable files, runtime dependencies, bundled fonts or upstream graphic assets. |

The checks used installed Ruby, Python and libxml2. The skill-creator's Python validator requires PyYAML, which was absent from the active Python environment. The local YAML and structure checks above covered its relevant scope without installing dependencies. HTML structural checks covered this sample's markup and dependencies rather than general HTML conformance.

## Rendered and visually inspected

Chrome Headless 159 on macOS rendered the [Field Fold board](../examples/field-fold.html) at 1280 CSS pixels and in a 390 CSS pixel frame. The desktop board maintained aligned application cards and equal test conditions. The 390-pixel layout stacked the three cards and the inspected content wrapped without horizontal clipping. The narrow screenshot ended below the third symbol test, before the final link and footer, which were inspected on desktop. Temporary captures stayed outside the release folder.

Inspected the skill icon and all three SVG marks as standalone renders, plus 16, 24 and 32 pixel monochrome samples and 32 pixel reversed samples on the board. The review led to wider word spacing for Switchback Tape and more separation inside the Contour Press center. The corrected versions were rendered and inspected again. Contour Press still softens at 16 pixels and would benefit from a simplified variant if selected for that size. Survey Ledger retains its square and bracket geometry at 16 pixels. Switchback Tape retains the overall silhouette while its acute tips lose some definition. All three are legible reversed at 32 pixels in the sampled browser.

An Inkscape CLI conversion attempt returned without a PNG in the sandbox. Browser rendering provided the visual evidence above. Inkscape export and editability in a specific vector editor remain unverified. Editable vector paths and absence of font dependencies in the masters were checked from their source.

## Walkthroughs and live coverage

Reviewed the [scenario walkthroughs](scenarios.md) against the entrypoint and linked references for starting points, creative work, tool limitations, documentation and interoperability. These were static walkthroughs. Live loading and end-to-end behavior in Codex, Claude Code and OpenCode, and live UI Consistency INIT/REDESIGN integration, remain to be tested. The optional setup guidance was checked against official documentation. Remote tools, Figma access, image-generation services, cross-browser and cross-platform font behavior, physical reproduction, and legal clearance remain unverified.
