# Context Nine Obsidian plugin documentation

The root [`README.md`](../README.md) documents the public plugin and bundled Vault TUI. Add repository-specific plugin architecture, compatibility, release, or verification documentation here as those contracts evolve.

- [`release.md`](release.md): exact source, checksums, and GitHub attestations for plugin releases.

## Calendar automation

Calendar automation is intentionally outside this plugin. Context Nine does not run a background Google Calendar timer or expose calendar sync settings. Personal Vault agents use the `gws-custom-calendar` skill and call the Google Workspace CLI directly for explicit events and time blocks.

## Dependency validation, December 8, 2026

The JavaScript build and all 45 existing tests pass with refreshed development
dependencies and Vitest 4.1.12. `npm audit` reports no known vulnerabilities.
The refreshed Python lock passes eight tests; three tests requiring a configured
Vault command catalog remain skipped. These checks do not install or publish the
Obsidian plugin.
