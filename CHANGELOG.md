# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Deprecated

- No longer maintained. The README opens with a note: no measured lift on Claude
  Opus 5.5 for the two evaluated skills; the plugin stays installable as it is.

## [0.1.0] — 2026-06-08

### Added

- Initial release: Claude Code plugin bundling three rigor skills.
- `causal-vs-bandaid` — 3-hypothesis gate + mechanism test before any fix.
- `grounded-quote-or-decline` — per-claim quote-or-decline grounding ritual.
- `playwright-token-budget` — browser-use's 5 token-reduction rules for the Playwright MCP.
- `scripts/validate_plugin.py` — manifest + frontmatter + hygiene validator.
