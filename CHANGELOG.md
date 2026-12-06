# Changelog

All notable changes to ARX UI Spec are documented here.

The project follows Semantic Versioning for product behavior and uses major versions for material distribution-policy changes that affect downstream users.

## [2.0.1] - 2026-12-06

### Fixed

- Added decision gates to `skills/arx-ui-spec/SKILL.md`: the skill now asks instead of silently deciding when no visual source is supplied, when the mode or compare roles are ambiguous, when the only source would leave key values mostly `ESTIMATED` or `UNKNOWN`, and once before appending the managed `.gitignore` block.
- Added the skill `version` (`2.0.1`) and `license` to the `SKILL.md` frontmatter, matching the ARX family convention; the frontmatter `description` is now double-quoted as required.
- Clarified legacy `/file/` and prototype `/proto/` Figma URL shapes in `references/figma-link-input.md`; prototype links are treated as rendered views unless source tooling returns metadata.
- Corrected the README repository structure tree to include `assets/`, `scripts/`, and `.gitignore`.

### Notes

- Version `2.0.0` is now `2.0.1` in the JSON Schema default, the login-screen example, the Codex plugin manifest, and the contract validator, keeping all version references consistent.
- The `v2.0.0` tag (27 Sep 2026) predates the October 2026 hardening commits on `main`; tag this release so the tagged version includes them.

## [2.0.0] - 2026-09-27

### Hardening — 2026-10-07

- Aligned the JSON Schema with documented direct Figma URL source records.
- Corrected v2 example metadata and confidence-summary totals.
- Clarified compare-mode round artifacts as paired JSON + Markdown outputs.
- Strengthened Skill trigger metadata and added ChatGPT interface metadata.
- Added semantic contract validation for schema validity, example conformance, version consistency, confidence-summary integrity, Skill frontmatter, and bundled references.
- Upgraded CI to run the semantic contract validator and enforce canonical/Codex mirror parity.


### Changed

- Licensing changed prospectively from MIT to **ARX Source Available License 1.0** (`LicenseRef-ARX-Source-Available-1.0`).
- ARX UI Spec remains free to install and use for personal, educational, internal business, commercial project, and client work.
- Redistribution, resale, white-labeling, rebranding, and creation of substantially similar competing standalone products from the distributed source are restricted without written permission.
- Generated UI specifications and visual-QA outputs are not claimed by the ARX license merely because they were produced using ARX UI Spec.
- ARX and ARX UI Spec branding are explicitly reserved.

### Compatibility note

- Versions distributed before `2.0.0` remain governed by the license distributed with those versions.
- The new source-available terms apply to `2.0.0` and later unless a distribution states otherwise.

## [1.1.0] - 2026-09-27

### Added

- Direct Figma share URL input without requiring users to manually export PNG/JPG first.
- Figma file-key and `node-id` aware source handling.
- Source resolution order that prefers native Figma connector/MCP/design-context tooling, then authenticated Figma REST API, then directly viewable public links, with raster exports as fallback.
- Explicit distinction between public browser visibility and authenticated Figma REST API access.
- Figma URL privacy rules that prevent credentials, tokens, cookies, or secret query parameters from being written into generated specs.
- Project-aware default output location under `docs/ui-specs/{feature-name}/`.
- Repository hygiene rules that version design specifications while ignoring only temporary generated visual artifacts.

### Changed

- Source precedence now includes directly viewable rendered designs before raster-export fallback.
- Skill descriptions and Codex plugin metadata now advertise Figma-link input support.

## [1.0.0] - 2026-09-27

### Added

- Initial stable public release of `arx-ui-spec`.
- Cross-agent Agent Skills packaging.
- Codex plugin and marketplace packaging.
- `screen` mode for single-screen UI specification extraction.
- `system` mode for multi-screen design-system inference.
- `compare` mode for design-vs-implementation visual QA.
- Four-level confidence model: `EXACT`, `INFERRED`, `ESTIMATED`, `UNKNOWN`.
- Source-precedence rules favoring source metadata over raster estimation.
- Machine-readable `design-spec.json` output contract.
- Human-readable `design-spec.md` handoff contract.
- JSON Schema for stable machine-readable output.
- Reference implementation guidance and example login specification.
- Privacy and contribution guidelines.
