# Changelog

## [v0.5.0](https://github.com/runapi-ai/kling-mcp/releases/tag/v0.5.0) - 2026-11-30

### Added
- Support Kling 4.0 standard, series, ecommerce, and webpage images with ordered image results.

### Changed
- Add Kling 4.0 keyframe and reference-to-video actions to the Kling MCP contract.
- Use the shared Zod 4 schema builder from MCP core and remove the unused direct Zod dependency from this model server manifest. MCP core requires Zod 4.6.6 or newer. Zod 3.x has no patch for GHSA-mrhx-c7xc-m3w5.
- Expose Kling V3 Omni image-to-video custom multi-shot fields, conditional prompt validation, and fixed aspect ratios in the Kling MCP contract.
- Synchronize generated Kling MCP contract ordering and model entries with the merged catalog.
- Synchronize the generated Kling MCP contract ordering with the exported contract.


## [v0.4.1](https://github.com/runapi-ai/kling-mcp/releases/tag/v0.4.1) - 2026-10-22

### Fixed
- Upgrade @modelcontextprotocol/sdk to ^1.32.1 to address security advisories.


## [v0.4.0](https://github.com/runapi-ai/kling-mcp/releases/tag/v0.4.0) - 2026-10-15

### Added
- Add custom and automatic shot_type storyboarding with optional sound and custom shot duration constraints.

### Changed
- Declare the 16:9 server default for aspect_ratio on kling-3.0, kling-v2.5-turbo-text-to-video-pro and kling-v2.1-master-text-to-video text_to_video.

### Removed
- Remove retired model choices from creation metadata and document historical task lookup.
  Migration: Retired models return HTTP 410 for new requests. Query existing task IDs with the original task endpoint; no automatic replacement is applied.
- Remove the background_source motion-control parameter, which the API no longer accepts.
  Migration: Drop background_source from motion-control requests.

### Fixed
- Use explicit retirement metadata to exclude retired media models from discovery and creation recommendations.
  Migration: Query existing tasks with get_task. Retirement replacements are informational and do not remap model IDs.


## [v0.3.0](https://github.com/runapi-ai/kling-mcp/releases/tag/v0.3.0) - 2026-09-30

### Changed
- Send tool arguments to the service without local model, enum, range, required-field, or cross-field validation. Tool descriptions still list declared types and known values.
  Migration: Invalid arguments now return the service's error, including its message, instead of a local tool-input rejection.


## [v0.2.0](https://github.com/runapi-ai/kling-mcp/releases/tag/v0.2.0) - 2026-09-29

### Added
- Add the edit_video tool for kling-v3-omni-edit and kling-v3-omni-reference, and accept kling-v3-omni-reference on text_to_video.

### Changed
- Reject enable_sound without pro mode for kling-v2.6 through the embedded contract input rules instead of a hand-written check, and refresh the embedded contract with the current required fields, rules, and server defaults.
  Migration: Set mode to pro when enabling sound on kling-v2.6.
- Depend on @runapi.ai/mcp-core 0.4.5.


## [v0.1.14](https://github.com/runapi-ai/kling-mcp/releases/tag/v0.1.14) - 2026-07-31

### Changed
- Resolve MCP prices from the RunAPI Price Schedule API instead of embedded package data.


## [v0.1.13](https://github.com/runapi-ai/kling-mcp/releases/tag/v0.1.13) - 2026-07-28

### Added
- Expose Kling O1 on text-to-video and image-to-video tools with reference-media fields and cross-field validation.


## [v0.1.12](https://github.com/runapi-ai/kling-mcp/releases/tag/v0.1.12) - 2026-07-23

### Added
- Expose Kling 2.6 motion control with contract-driven required-field and unsupported-field validation.


## [v0.1.11](https://github.com/runapi-ai/kling-mcp/releases/tag/v0.1.11) - 2026-07-23

### Added
- Expose Kling V3 Omni text-to-video and image-to-video models with contract-driven request validation and pricing lookup.
- Add MCP support for continuing completed Kling v2.5 Turbo videos.

### Changed
- Refresh the generated server for current contract-driven endpoint handling.


## [v0.1.10](https://github.com/runapi-ai/kling-mcp/releases/tag/v0.1.10) - 2026-07-22

### Added
- Expose Kling 2.6 text-to-video and image-to-video models with contract-driven request validation and pricing lookup.

### Changed
- Refresh the generated server for current contract-driven endpoint handling.


## [v0.1.9](https://github.com/runapi-ai/kling-mcp/releases/tag/v0.1.9) - 2026-07-16

### Changed
- Add Kling V3 Turbo text-to-video and image-to-video contract data to the Kling MCP server.
- Refresh Kling MCP docs and package metadata for the expanded model set.

## [v0.1.8](https://github.com/runapi-ai/kling-mcp/releases/tag/v0.1.8) - 2026-07-08

### Fixed
- Publish corrected MCP runtime metadata for the login release.

## [v0.1.7](https://github.com/runapi-ai/kling-mcp/releases/tag/v0.1.7) - 2026-07-08

### Changed
- Publish MCP login onboarding, optional API key metadata, and the updated core dependency.

## [v0.1.6](https://github.com/runapi-ai/kling-mcp/releases/tag/v0.1.6) - 2026-06-24

### Changed
- Publish MCP server v0.1.6.
- Pin the package to @runapi.ai/mcp-core v0.1.3.
- Refresh package and MCP Registry metadata for this release.

## [v0.1.5](https://github.com/runapi-ai/kling-mcp/releases/tag/v0.1.5) - 2026-06-24

### Changed
- Refresh public README metadata for the focused Kling MCP package.

### Fixed
- Correct the GitHub repository badge URL so package README badges render cleanly on npm and GitHub.

## [v0.1.4](https://github.com/runapi-ai/kling-mcp/releases/tag/v0.1.4) - 2026-06-24

### Changed
- Refresh the public README with focused install paths, model links, and agent prompt examples.
- Update npm and GitHub metadata for developer discovery.
- Keep server.json and packaged contract/pricing data aligned with the release artifact.

## [v0.1.3](https://github.com/runapi-ai/kling-mcp/releases/tag/v0.1.3) - 2026-06-24

### Changed
- Distinct per-line README, npm keywords/description, and GitHub topics for Kling so the package is discoverable on its own name and capabilities. No tool, schema, or behavior changes.

## [v0.1.2](https://github.com/runapi-ai/kling-mcp/releases/tag/v0.1.2) - 2026-06-23

### Changed
- Pin `@runapi.ai/mcp-core` to 0.1.1. No tool or behavior changes.

## [v0.1.1](https://github.com/runapi-ai/kling-mcp/releases/tag/v0.1.1) - 2026-06-23

### RunAPI Kling MCP Server v0.1.1

An MCP server for the Kling model line: create generation tasks, poll task status, and check pricing with a single RunAPI API key.

Install: `npx @runapi.ai/kling-mcp`

## [v0.1.0](https://github.com/runapi-ai/kling-mcp/releases/tag/v0.1.0) - 2026-06-23

### RunAPI Kling MCP Server v0.1.0

First release. An MCP server for the Kling model line: create generation tasks, poll task status, and check pricing with a single RunAPI API key.

Install: `npx @runapi.ai/kling-mcp`
