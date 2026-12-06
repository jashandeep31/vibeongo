# OpenCode client 2.0.22 → 2.0.24 integration report

**Historical report:** The platform now resolves `@opencode/client`, `@opencode/protocol`, and `@opencode/schema` at 2.4.5. See the latest compatibility follow-up below.

**Reviewed:** 2026-10-08

**Latest stable npm release at review:** `@opencode/client 2.0.24`

**Scope:** shared API client, API hooks, web app, and inherited mobile integration.

## Release and reference

The npm `latest` tag was queried directly; it resolves to **2.0.24**. The separate `beta`, `dev`, and `reserved` tags were not selected.

References:

- [Published client 2.0.24 metadata](https://registry.npmjs.org/@opencode/client/2.0.24), [protocol metadata](https://registry.npmjs.org/@opencode/protocol/2.0.24), and [schema metadata](https://registry.npmjs.org/@opencode/schema/2.0.24).
- [Official 2.0.23 release](https://github.com/anomalyco/opencode/releases/tag/v2.0.23), [2.0.24 release](https://github.com/anomalyco/opencode/releases/tag/v2.0.24), and [release comparison](https://github.com/anomalyco/opencode/compare/v2.0.22...v2.0.24).
- The supplied source is actually at `/home/jashan/Dev/opensource/opencode/packages/app` (plural `packages`). That checkout's HEAD was `93afa91904`, which includes work after the published release. Released behavior was inspected using the local release version-sync commits `d259ae7163` (2.0.22) and `bd55d4895f` (2.0.24); these are not the GitHub release tag commits. Published 2.0.22 and 2.0.24 declaration files were also compared directly, so later checkout changes were not treated as released APIs.

## What changed

| Area | Implementation |
| --- | --- |
| Dependencies | Both `platform/packages/api-client/package.json` and `platform/apps/web-app/package.json` now request `@opencode/client ^2.0.24`. |
| Lockfile | Client, protocol, and schema resolve to 2.0.24. Unrelated transitive updates introduced by dependency resolution were excluded; a frozen offline installation accepted the resulting lockfile. |
| Git initialization | Added `initializeOpencodeGit` and `useInitializeOpencodeGit`, using the native `client.vcs.init` API. |
| Review surfaces | Existing chat Git sidebar, new-chat Git sidebar, and full review page show an **Initialize Git** action when the selected workspace has no VCS repository. |
| Missing folders | Shared errors recognize the published `_tag`, with a dedicated missing-workspace title. Session/review queries stop retrying a typed `LocationNotFoundError`. |
| Undo and prompt submission | Shared prompt submission now follows the official staged-revert ordering, preserving the selected model when continuing after an undo. Queued prompts settle a staged revert without switching the active turn's model or agent. |

`api-hooks` and mobile consume the SDK through `api-client`; they do not need duplicate direct SDK dependencies. The web app retains its existing direct dependency because it already imports SDK types.

## Git initialization: official API and panel behavior

Official reference: [Git initialization implementation](https://github.com/anomalyco/opencode/commit/41516c78c8) and `packages/gui-extensions/src/review/model.ts` at the 2.0.24 version-sync commit.

The shared helper sends:

```ts
await client.vcs.init({ location: { directory }, provider: "git" });
```

This is `POST /api/vcs/init`, with `location` and `provider` encoded by the generated client. No shell command, manual `.git` creation, or automatic initialization is used.

The review panel resolves the selected directory's project before offering initialization. A confirmed project with no VCS displays the action; loading and lookup failures have separate states. A Git repository or another VCS provider does not receive the button. The action is disabled while initializing, and server errors remain visible with an opportunity to retry.

The mutation refreshes queries belonging to the captured server/workspace: repository detection, directory-scoped queries, and session data for that project session. It waits for cache invalidation before leaving the pending state. This follows the official approach of refreshing project, session, and location information after initialization. A user switching chats does not redirect the completed request's refresh to the new chat.

Repository lookup is enabled only while a sidebar is active; mounted hidden panels retain their state without starting this lookup. The existing Refresh button also refreshes repository detection, which allows recovery after a folder is restored or Git is initialized externally.

The shared web panel serves desktop and mobile browser layouts. The native Expo Review screen does not gain an initialization button in this update; the new API helper/hook is available to it.

## Missing workspace folders

Official reference: [missing-location handling](https://github.com/anomalyco/opencode/commit/4fb800734d) and `packages/app/src/workspaces/location.tsx` at the released version-sync commit.

The upgraded client declares `LocationNotFoundError` for location-dependent requests. We export its generated guard as `isOpencodeLocationNotFoundError` through the shared API client and use it in session, repository lookup, working-change, and last-turn-change queries.

Only this typed error suppresses retries. Other failures keep bounded retries; a generic network error or ordinary 404 is not interpreted as proof that a workspace disappeared. Error normalization now checks `_tag` before legacy `type` and `name`, and labels this case **Workspace folder not found**. It also recognizes `VcsInitNotSupportedError`. Existing message redaction remains in place.

This adopts the official error distinction and retry behavior. It does not copy the official missing-folder relocation prompt or add a new folder-recreation workflow.

## Continue after undo: preserve model selection

Official reference: [commit staged revert before switching selection](https://github.com/anomalyco/opencode/commit/19f8610c0a).

Previously, Vibeongo switched the model, then the agent, and submitted the prompt. OpenCode can commit a staged revert during admission, deleting timeline records from the revert boundary onward, including the newly recorded model switch.

The shared `sendOpencodePrompt` now performs:

1. Prepare attachments and file references.
2. Apply the chosen agent.
3. Commit an existing staged revert.
4. Apply the chosen model and variant.
5. Admit the prompt.

`queueOpencodePrompt` also commits an existing staged revert before admission. It continues to record the intended selection in metadata without changing the running turn's selection. Failures are awaited and stop admission rather than silently continuing.

Both web and native mobile use these shared functions. This is the official prompt-submission fix; command and shell flows retain their existing behavior. The earlier undo controls, per-answer fork, streaming completion grouping, and queued-message presentation remain intact.

## Other published changes and their availability

| Published addition/change | Handling in this upgrade |
| --- | --- |
| `vcs.init` and `VcsInitNotSupportedError` | Used by the new shared helper/hook and web review action. The API supports provider selection; our action deliberately selects Git. |
| `LocationNotFoundError` and declared location-related 404 responses | Included by the generated client and used for error classification/retry behavior. |
| Optional `ServerInfo.capabilities.persistentPty` | Available in SDK types. Vibeongo terminals use the existing runtime socket service; they are not switched to OpenCode persistent PTY handoff. Older servers can omit the capability. |
| `WorktreeError._tag` | Included by upgraded generated types; shared normalization recognizes tagged errors. Existing worktree operations continue to use the SDK. |
| Removal of unused legacy question schema definitions | No migration needed: our existing compatibility question view types remain local and current forms still use the v2 API. |
| Background-service startup/shutdown/protocol mismatch fixes | Included in the SDK's service modules. Vibeongo connects to an existing remote server through `OpenCode.make`; it does not use the desktop service launcher, so those fixes are not claimed as changes to our runtime lifecycle. |
| Official queue/steer, running-work headers, `/btw` tabs, and extension panel refinements | Reviewed as upstream UI changes. They are not new SDK methods automatically rendered in Vibeongo. Existing queue, sidebar, and native subagent viewing behavior is retained. |
| Provider OAuth labels and server/provider fixes | Supplied by the matching runtime and its inventory, not implemented locally by upgrading an npm dependency. |

The Promise client remains the integration entry point. There is no migration to SolidJS, an Effect UI, or upstream desktop extension hosting.

## Checks performed

The following checks completed successfully after the changes:

- Shared API client TypeScript compilation: `pnpm --filter @repo/api-client exec tsc -p tsconfig.json`.
- Shared API hooks TypeScript compilation: `pnpm --filter @repo/api-hooks exec tsc -p tsconfig.json`.
- Web app and native mobile app: `pnpm exec tsc --noEmit` in each application.
- Targeted ESLint for the review panel, session chat, new-chat workspace, and full review page: no errors or warnings.
- `pnpm install --frozen-lockfile --offline --ignore-scripts`: successful with the final lockfile.
- `git diff --check`: successful.

Automated tests, live browser interactions, and execution against a deployed 2.0.24 server were not run. Previous report test results are historical and are not evidence for this upgrade.

## Runtime and compatibility limits

This upgrade changes the TypeScript packages, not the OpenCode executable launched by `core/internal/vibeongo/store/opencodewebstore.go`. The deployed executable version was not verified or changed. Use a 2.0.24 runtime to obtain the matching Git initialization endpoint and server fixes; an older runtime may reject the new action, in which case the panel displays the request error.

The SDK's optional Effect peer still requests `4.0.0-rc.112`, while the workspace consumer resolves `4.0.0-rc.117`. Installation reports this existing mismatch; this update does not alter the workspace's Effect version. The schema/protocol retain their own declared Effect dependency. Other existing workspace peer warnings concern the legacy web resolver and React Native Metro configuration.

Recommended release follow-up: verify the deployed executable version, initialize Git in a disposable markerless workspace, recover after restoring a missing folder, and continue after undo with a different model. Confirm prompting, streaming, review, and mobile queue behavior against that runtime before rollout.

## Previous integrations retained

The earlier 2.0.18 → 2.0.20 and 2.0.20 → 2.0.22 integrations supplied provider `needs_auth` handling, optional form cancellation feedback, and persisted working/last-turn review modes. They remain in the code.

Manual subtask creation and parent-linked creation options remain removed, as requested. Existing child sessions and native subagent results remain readable. React Scan remains removed. This report replaces obsolete claims about parent creation and previously run tests with the current implementation and checks.

## 2.0.28 compatibility follow-up (2026-10-13)

The web app's direct `@opencode/client` dependency and the shared API client's dependency now request `^2.0.28`. The lockfile resolves the client, protocol, and schema to 2.0.28. The native mobile app continues to consume the shared client through `api-client` and `api-hooks`.

The published Promise client retains the entry points and methods used here. Its new `integration.connect.external` method and optional `project.list({ archived })` input do not require changes to existing calls. External provider connection is a separate feature for a later integration. Both apps and the shared packages compile against 2.0.28, and a direct import check confirms that `OpenCode.make`, `vcs.init`, and `isLocationNotFoundError` remain available.

The optional Effect peer now requests 4.0.1 while this workspace resolves 4.0.0-rc.117 for that peer; installation still reports a peer warning. The Promise client is the integration entry point. The deployed `opencode serve` executable has not been upgraded or verified, so newer server behavior and live compatibility still need runtime validation.

## Agent worktree tools (2026-10-13)

OpenCode 2.0.27 added Code Mode tools for creating, listing, and removing worktrees. `vibeongo provision-opencode` now upgrades a preinstalled OpenCode runtime older than 2.0.28 using the official curl installation method, then verifies the installed version before proceeding. This runs during new instance setup, before `opencode serve` starts and even when no credentials need importing. The server and model inventory use the same verified binary. On existing instances, rerun `vibeongo provision-opencode` and restart the OpenCode server after active turns finish; a package-only deployment does not change an already running server. Existing web and native mobile tool rendering and edit-permission prompts handle agent tool activity without dedicated worktree UI changes.

## 2.0.32 compatibility follow-up (2026-10-18)

The npm `latest` dist-tag resolved to `@opencode/client` 2.0.32. The web app and shared API client now request `^2.0.32`; the lockfile resolves the client, protocol, and schema to 2.0.32. API hooks and the native mobile app continue to consume the shared API client and therefore do not need duplicate direct SDK dependencies.

The shared API client, API hooks, web app, and native mobile app pass TypeScript compilation against the installed packages. A direct import check confirms that `OpenCode.make` and `isLocationNotFoundError` remain available. No compatibility code changes or new feature integration were required by these checks. The deployed `opencode serve` executable was not updated or exercised in this follow-up; its provisioning minimum remains 2.0.28. Runtime compatibility still requires validation against the deployed server.

## 2.2.0 compatibility follow-up (2026-10-27)

The npm `latest` dist-tag resolved to [`@opencode/client` 2.2.0](https://registry.npmjs.org/@opencode/client/2.2.0). At the start of this update, both direct dependencies and the lockfile were at 2.1.2; this version was newer than the preceding 2.0.32 report entry. The web app and shared API client now request `^2.2.0`, and the lockfile resolves the [client](https://registry.npmjs.org/@opencode/client/2.2.0), [protocol](https://registry.npmjs.org/@opencode/protocol/2.2.0), and [schema](https://registry.npmjs.org/@opencode/schema/2.2.0) to 2.2.0. The published client declares protocol and schema 2.2.0 as dependencies and optional Effect 4.0.1 and SolidJS peers.

A frozen lockfile installation succeeded. The shared API client, API hooks, web app, and native mobile app pass TypeScript compilation against the installed 2.2.0 packages. A direct import check confirms that `OpenCode.make` and `isLocationNotFoundError` remain available. These checks required no client-side compatibility code changes; they do not establish live compatibility with an OpenCode server. The deployed `opencode serve` executable was not changed or exercised.

### Breaking changes reviewed (2.1.2 → 2.2.0)

[OpenCode 2.2.0's release notes](https://github.com/anomalyco/opencode/releases/tag/v2.2.0) list three breaking changes: the `@opencode/ai` root now exports its Promise API (Effect moved to `@opencode/ai/effect`, and `@opencode/ai/promise` was removed); the OpenCode GitHub Action is no longer published; and TUI plugins require OpenTUI 0.7 with changes to custom renderable hooks. This repository uses none of these surfaces. The published `@opencode/client` package retains its existing root Promise entry point, and the shared client, hooks, web app, and mobile app compile against 2.2.0. No source migration was required for this repository. This does not rule out runtime differences with a deployed server; the 2.2.0 server was not tested here. The earlier 2.1.0 breaking changes predate the repository's 2.1.2 baseline for this update.

### New features available upstream

The published Promise client adds experimental `generate.image` and `generate.decisions`, `voice.models`, client-hosted MCP support through `@opencode/client/mcp` and `mcp.client.token`, file `watch`/`unwatch`, session media retrieval, model filtering by type, and usage limits. See the [2.2.0](https://github.com/anomalyco/opencode/releases/tag/v2.2.0), [2.1.4](https://raw.githubusercontent.com/anomalyco/opencode/v2.2.0/CHANGELOG.md), and [2.1.3](https://github.com/anomalyco/opencode/releases/tag/v2.1.3) notes. OpenCode also added experimental background compaction, MCP input forms, configurable prompt-cache TTLs, and GUI plugin APIs. These are upstream capabilities, not features wired into Vibeongo by this dependency update. New server endpoints and behaviors require an appropriately updated OpenCode runtime.

### Runtime alignment follow-up (2026-10-27)

`vibeongo provision-opencode` now upgrades a preinstalled OpenCode runtime below 2.2.0 using `opencode upgrade 2.2.0 --method curl` and verifies the resulting binary. Server startup checks the same minimum before launching `opencode serve`, including direct starts that bypass provisioning. The standard new-instance and resume paths already run provisioning before server startup. Existing running servers still need provisioning and a restart to pick up the new executable. The version gate and upgrade path passed local Go tests with a fake OpenCode binary; a deployed 2.2.0 server and live client/server behavior were not exercised here.

## 2.2.1 dependency-only follow-up (2026-10-29)

The npm `latest` dist-tag was queried directly and resolves to **2.2.1**. Both direct dependencies (`platform/packages/api-client/package.json` and `platform/apps/web-app/package.json`) now request `^2.2.1`; the lockfile resolves client, protocol, and schema to 2.2.1. Unrelated dependency resolution changes were excluded. API hooks and native mobile inherit the shared client upgrade.

Sources: published [client metadata](https://registry.npmjs.org/@opencode/client/2.2.1), [protocol metadata](https://registry.npmjs.org/@opencode/protocol/2.2.1), [schema metadata](https://registry.npmjs.org/@opencode/schema/2.2.1), and the [official versioned changelog](https://github.com/anomalyco/opencode/blob/v2.2.1/CHANGELOG.md). The release notes were read from the upstream checkout at `/home/jashan/Dev/opensource/opencode/CHANGELOG.md`; the installed published 2.2.0 and 2.2.1 client declarations were compared directly.

### Compatibility findings — implementation left unchanged

The release notes list breaking changes for direct `@opencode/ai` consumers: removal of fal, Black Forest Labs, Replicate, and Stability providers; removal of five legacy provider entry points in favor of nested paths; and renaming provider `configure()` input types to `Config`. No direct `@opencode/ai` imports or dependencies were found in this repository. These changes do not change the HTTP API according to upstream.

The generated SDK groups experimental methods under `client.experimental`. Existing locations remain as deprecated aliases in 2.2.1, with removal announced for the next minor release. Five calls in `platform/packages/api-client/src/services/opencode-services.ts` use these aliases:

| Existing call | Upstream replacement for a later migration |
| --- | --- |
| `client.session.export` | `client.experimental.session.export` |
| `client.file.write` (attachment upload) | `client.experimental.file.write` |
| `client.mcp.add` | `client.experimental.mcp.add` |
| `client.mcp.connect` | `client.experimental.mcp.connect` |
| `client.mcp.disconnect` | `client.experimental.mcp.disconnect` |

These are upcoming compatibility risks, not removed APIs in 2.2.1. No migration, application behavior change, or new feature integration was made, as requested. No source changes were required by the compilation checks.

### Validation and runtime limits

- `pnpm install --frozen-lockfile --offline --ignore-scripts`: passed with the final focused lockfile.
- Shared API client and API hooks: TypeScript compilation passed (`tsc -p tsconfig.json`).
- Web app and native mobile: TypeScript checks passed (`tsc --noEmit --incremental false`).
- Direct ESM import check: `OpenCode.make` and `isLocationNotFoundError` remain available.
- `git diff --check`: passed.

The TypeScript checks invoked the workspace TypeScript executable directly with Node. No live server, browser, or mobile interaction was exercised. The runtime executable and its provisioning/startup minimum remain at 2.2.0; this client dependency update does not upgrade deployed servers. Existing workspace peer warnings concern the legacy web Effect resolver and mobile Metro configuration; the OpenCode optional Effect peer and workspace both resolve 4.0.1.

## Runtime version enforcement removed (2026-10-29)

At the user's request, provisioning no longer probes the installed OpenCode version or forces an upgrade. Direct server startup and startup with retries no longer enforce a minimum version. The unused minimum-version and version-parsing utilities and their obsolete tests were removed. Credential import, server configuration/password validation, and startup health checks remain in place. Compatibility failures are left to the installed runtime and its API responses. This supersedes the minimum-version behavior described in earlier entries.

The affected Go packages (`actions`, `store`, and `utils`) passed `go test`; the provisioning regression test confirms that credential import works with a binary that has no version or upgrade commands. `git diff --check` passed. No deployed runtime was exercised.

## Goal composer integration (2026-10-29)

Web and native mobile session composers now display the session goal's objective, active/paused/met status, continuation count, and latest reason. Active goals offer Pause and Clear; paused goals offer Resume and Clear; completed goals offer Clear. Start or replace a goal with `/goal <objective>` through the existing server-command suggestions and submission flow, including the new-chat flow. OpenCode owns continuation and review; the platform does not implement a second goal loop.

Shared API helpers read `opencode.goal`'s `get` RPC in the session directory and send goal controls directly through `client.session.command`. Controls preserve composer drafts and avoid the ordinary prompt path's attachment preparation and model/agent selection changes. Both applications reuse their authenticated event streams for `rpc.opencode.goal.changed`, invalidate goal snapshots after reconnection, and refresh state on remount. Cache keys distinguish project sessions, servers, OpenCode sessions, and directories; a live update cancels an older in-flight snapshot before updating the cache. Goal state is validated using portable Zod Standard Schemas matching the upstream goal RPC fields used by the UI.

Errors appear beside the goal controls with a Refresh action; failed actions are not treated as successful state changes. An installed runtime without the goal RPC surfaces its request error. No runtime version gate or forced upgrade was restored.

Validation: shared API client, API hooks, web, and native mobile TypeScript compilation passed. Five automated goal integration tests passed, covering authenticated/directory-scoped RPC, all three control commands, unsupported-runtime errors, event/snapshot races and cache isolation, and streamed goal events through the shared SSE parser. The generated goal test file and its package script were subsequently removed at the user's request; the test results describe validation performed before removal. Targeted web ESLint reported no errors and one existing unused `_instances` warning in the store sync component. `git diff --check` passed. Live browser, native device, and deployed OpenCode goal execution were not exercised.

## 2.2.5 compatibility follow-up (2026-11-05)

The npm `latest` dist-tag was queried directly and resolves to **2.2.5**. The web app and shared API client now request `^2.2.5`; client, protocol, and schema resolve to 2.2.5. Native mobile inherits the upgrade through the shared API client and hooks. Effect resolves to 4.0.6 to match the new protocol/schema dependency and optional client peer. Unrelated dependency updates were excluded from the final lockfile.

The [official versioned changelog](https://github.com/anomalyco/opencode/blob/v2.2.5/CHANGELOG.md) was reviewed for 2.2.2 through 2.2.5. The documented breaking changes concern OpenTUI 0.8 plugin requirements and separate managed-policy actions for MCP, skills, and plugins. No matching integration requiring migration was found in the app code. New upstream artifacts, media, schedule, and persistent-terminal capabilities are not automatically integrated by this upgrade.

The five deprecated calls identified in the 2.2.1 entry now use `client.experimental`: session export, attachment file writes, and MCP add/connect/disconnect. This removes the previously recorded migration risk for these calls. The installed SDK exposes the same function through both paths, preserving request behavior.

Validation: TypeScript compilation passed for the shared API client, API hooks, web app, and native mobile. The final focused lockfile passed `pnpm install --frozen-lockfile --offline --ignore-scripts`. A direct ESM check verified the Promise entry point, missing-location error guard, and all five migrated methods and their alias identity. `git diff --check` passed.

No deployed server, browser, or native-device interaction was exercised. Runtime provisioning and startup remain without version enforcement or forced upgrades; this update changes client dependencies only. Existing legacy web Effect resolver and mobile Metro peer incompatibilities remain.

## 2.2.6 compatibility follow-up (2026-11-10)

The npm `latest` dist-tag was queried directly and resolves to **2.2.6**. The web app and shared API client now request `^2.2.6`; the lockfile resolves client, protocol, and schema to 2.2.6. Native mobile inherits this upgrade through `@repo/api-client` and `@repo/api-hooks`, so its package manifest needs no duplicate SDK dependency. Effect resolves to 4.1.0, matching the new protocol/schema dependency and optional client peer. Unrelated dependency changes were excluded from the final lockfile.

### Breaking-change review

The [official 2.2.6 release notes](https://github.com/anomalyco/opencode/releases/tag/v2.2.6) declare no breaking changes. Comparing the published 2.2.5 and 2.2.6 Promise client declarations found no removed APIs used by these applications. Additions include `client.experimental.job.list`, optional MCP connection pooling, cache warming settings, and the `websearch.use` policy action. Both apps and the shared packages compile without compatibility source changes. The new upstream desktop/mobile composer and plugin features are not automatically integrated by updating this dependency.

The release notes also describe server behavior changes relevant to a future runtime upgrade:

- `/api/*` rejects disallowed browser origins and cross-site navigations; file reads and media are served as sandboxed downloads. Validate web access through the Vibeongo proxy and its origin configuration when upgrading the server.
- `opencode run` waits for background shells, subagents, and image jobs before exiting. Long-running jobs can keep it open indefinitely, so scripted/CI callers may need timeouts. These apps connect through the HTTP client rather than `opencode run`.

These runtime changes are separate from this client dependency update. No deployed OpenCode executable was upgraded, and no version enforcement or forced upgrade was added.

### Validation

- `pnpm install --frozen-lockfile --ignore-scripts`: passed with the final focused lockfile.
- Shared API client and API hooks: TypeScript compilation passed (`tsc -p tsconfig.json`).
- Web app: Next.js route type generation and TypeScript compilation passed (`next typegen`, then `tsc --noEmit --incremental false`).
- Native mobile: TypeScript compilation passed (`tsc --noEmit --incremental false`).
- Direct ESM check: the installed client is 2.2.6; `OpenCode.make`, `isLocationNotFoundError`, `vcs.init`, the five previously migrated experimental methods, and `experimental.job.list` remain callable API methods.
- `git diff --check`: passed.

The TypeScript checks invoked the installed TypeScript executables directly with Node. No live server, browser, or native-device interaction was exercised. Existing legacy web Effect resolver and mobile Metro peer incompatibilities remain.

## 2.3.0 compatibility follow-up (2026-11-16)

The npm `latest` tag resolves to **2.3.0**. The web app and shared API client request `^2.3.0`; the lockfile resolves the client, protocol, and schema to 2.3.0. Mobile consumes the shared client and hooks. The prior repository baseline was 2.2.7, newer than the preceding report entry. The lockfile changes are limited to these three packages.

The [2.3.0 release notes](https://github.com/anomalyco/opencode/releases/tag/v2.3.0) do not list breaking changes. The [2.2.7 release notes](https://github.com/anomalyco/opencode/releases/tag/v2.2.7) list removal of `@opencode/ai`'s `ImageResponse.image` (no direct usage was found here), and a runtime behavior change: several endpoints, including agent and integration listing, Git initialization, and RPC calls, no longer wait for plugins to finish loading. Results can initially omit plugin-provided entries; upstream recommends refreshing on corresponding update events. Web handles `agent.updated`, but plugin-loading behavior and event coverage across both apps were not verified against a running server. Upgrading the client alone does not change server behavior or upgrade the deployed runtime.

Validation: TypeScript checks passed for the shared API client, API hooks, web app, and mobile app. `git diff --check` passed. Installation reported the existing legacy web Effect peer warning.

The SDK update does not automatically add upstream UI features. No live server, browser, or native-device interaction was exercised.

## 2.4.3 compatibility follow-up (2026-12-02)

The npm stable `latest` tag was queried directly: client, protocol, and schema are all **2.4.3**, published November 29. The web app and shared API client now request `^2.4.3`, and the lockfile resolves all three packages to 2.4.3. API hooks and native mobile inherit the shared client upgrade. The lockfile changes are limited to these three packages; Effect remains at the compatible 4.1.0.

Sources: published [client metadata](https://registry.npmjs.org/@opencode/client/2.4.3), [protocol metadata](https://registry.npmjs.org/@opencode/protocol/2.4.3), [schema metadata](https://registry.npmjs.org/@opencode/schema/2.4.3), and the [official versioned changelog](https://github.com/anomalyco/opencode/blob/v2.4.3/CHANGELOG.md), reviewed from 2.3.1 through 2.4.3.

### Breaking changes and upgrade considerations

- The experimental schedule API was removed in favor of `client.experimental.automation.*`. Config now uses `compaction.background`; the old experimental background-compaction setting and shell-timeout flag were removed. No usage of these removed surfaces was found in this repository.
- On an upgraded runtime, model/provider endpoints can initially return partial catalogs while plugins load. Upstream recommends refreshing on corresponding update events. Existing web inventory invalidation handles provider and agent updates but does not explicitly handle `model.updated`; mobile has no equivalent catalog-event invalidation. Both apps use `useOpencodeInventory`, which already polls every 2 seconds while models or agents are empty, every 5 seconds during its initial two-minute window once populated, and every 60 seconds afterward. This mitigates startup loading gaps, but new plugin entries can appear with a polling delay. Live runtime validation remains outstanding.
- Runtime shell timeouts now background unfinished commands; foreground `timeout: 0` uses the default 120 seconds. Automation shell actions instead fail and stop at their timeout. Background compaction is enabled by default and may incur token costs even when its summary is unused.
- GitHub Copilot runtime authentication no longer reads `GITHUB_TOKEN`; use `COPILOT_GITHUB_TOKEN` or OAuth. The image tool was renamed to `generate_image`, which can require a new saved approval. MCP protocol negotiation and plugin auto-updates also changed.
- Sending messages, commands, skills, or shell commands to an archived session now unarchives it on an upgraded runtime.

No application source migration was required by the compilation checks. These findings distinguish removed SDK surfaces from changes that require a runtime upgrade; they do not establish live client/server compatibility.

### Published API recheck (2026-12-02)

The published 2.3.0 and 2.4.3 client tarballs were downloaded and their Promise declarations compared directly. Package export paths and optional Effect/Solid peer requirements are unchanged. The removed client methods are the six experimental schedule operations; schedule types and the schedule error guard are also removed. Generated config types additionally remove `experimental.schedules` and `experimental.mcp_events`. None of these removed surfaces is used in the platform or core code.

`VoiceModel` now requires `name` and `engine`, which breaks older typed mocks or older-server responses assumed to satisfy that shape; this repository does not use that type or the voice-model API. Job and event unions gain variants, and file upload input also accepts `Blob`. The generated prompt, command, session creation, message-list response, inbox-update, and form-reply declarations compared unchanged. No removed event variants were found.

The 2.4.3 changelog's gzip note concerns runtime provider requests to hosted OpenCode model endpoints, not browser/mobile SDK requests to Vibeongo's proxy; see the [implementation PR](https://github.com/anomalyco/opencode/pull/67053). It does not require adding gzip handling to the app's prompt transport.

### Validation and runtime limits

- Shared API client and API hooks: TypeScript compilation passed (`tsc -p tsconfig.json`).
- Web app: Next.js route type generation and TypeScript compilation passed (`next typegen`, then `tsc --noEmit --incremental false`).
- Native mobile: TypeScript compilation passed (`tsc --noEmit --incremental false`).
- Direct ESM smoke check passed for the installed 2.4.3 Promise client, missing-location error guard, Git initialization, session commands/model switching/revert commit, the five migrated experimental methods, and job listing.
- Frozen offline installation with pnpm 9.0.0 passed (`install --frozen-lockfile --offline --ignore-scripts`); `git diff --check` passed.

The deployed OpenCode executable was not upgraded or exercised. Runtime provisioning and startup retain their existing behavior without version enforcement or forced upgrades. No browser or native-device interaction was exercised. Installation reports the existing legacy web Effect peer incompatibility.


## 2.4.5 compatibility follow-up (2026-12-06)

The public npm registry's stable `latest` tag resolves to **2.4.5**, published December 4. The web app and shared API client now request `^2.4.5`; the lockfile resolves client, protocol, and schema to 2.4.5. Native mobile inherits the same SDK through `@repo/api-client` and `@repo/api-hooks`, without a duplicate direct dependency. Only these three packages changed in the lockfile. Effect remains at the compatible 4.1.0; package exports and client peer requirements are unchanged.

Sources: published [client metadata](https://registry.npmjs.org/@opencode/client/2.4.5), [protocol metadata](https://registry.npmjs.org/@opencode/protocol/2.4.5), [schema metadata](https://registry.npmjs.org/@opencode/schema/2.4.5), and official [2.4.4 release notes](https://github.com/anomalyco/opencode/releases/tag/v2.4.4) and [2.4.5 release notes](https://github.com/anomalyco/opencode/releases/tag/v2.4.5). Published 2.4.3 and 2.4.5 tarballs were downloaded and their TypeScript declarations compared directly.

### Breaking changes and application impact

**No breaking change requiring a migration was found in the APIs used by either app.** Both apps and the shared packages compile against 2.4.5 without application source changes. Upstream does change experimental surfaces:

- `experimental.blob.get` now accepts `blobID` instead of `id` and returns blob metadata instead of bytes. Raw bytes are available through `experimental.blob.content`. `BlobInfo` is now a discriminated union with additional required metadata fields. Neither app nor the shared integration uses these blob APIs or types.
- The `recommended_api` flag was removed; recommended model APIs are now enabled by default. Release notes also remove the transient `mcp_resilience` flag, experimental push relay configuration (`experimental.push.relays` / `OPENCODE_EXPERIMENTAL_PUSH_RELAYS`), and rename shell result `outputPath` to `fullOutputPath`. No references to these settings or result fields were found in the platform or core source.
- New automation-run, machine-management, blob-management, and durable-tool event APIs are available in the SDK; this dependency upgrade does not add corresponding app features.

Runtime considerations: 2.4.4 stops automatically unarchiving archived OpenCode sessions when prompts, commands, skills, or shell calls are sent, reversing the behavior described in the historical 2.4.3 entry. The app code has no explicit OpenCode archive/unarchive integration; Vibeongo project-session archival is a separate backend action. On a newer runtime, clients that omit a model can inherit the most recent session's model when no default is configured. These are server behavior changes and were not exercised against a running server.

### Validation and limits

- pnpm 9.0.0: `install --frozen-lockfile --ignore-scripts` passed; exactly three packages were replaced.
- Shared API client and API hooks: TypeScript compilation passed (`tsc -p tsconfig.json`).
- Web app: Next.js route generation and TypeScript compilation passed (`next typegen`, then `tsc --noEmit --incremental false`).
- Native mobile: TypeScript compilation passed (`tsc --noEmit --incremental false`).
- Direct ESM smoke check confirmed installed client 2.4.5, `OpenCode.make`, the missing-location error guard, and 15 integration methods covering Git initialization, session creation/commands/model and agent selection, revert commit, forms, queued-message updates, export, attachments, MCP, and jobs. It did not send network requests.
- `git diff --check` passed.

The deployed OpenCode executable was not upgraded. No live server, browser, or native-device interactions were tested; compilation and API checks do not establish live compatibility.
