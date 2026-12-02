# Changelog

All notable changes to this project are documented in this file. Versions
follow [semantic versioning](https://semver.org/); releases are cut
automatically from [conventional commits](https://www.conventionalcommits.org/)
by [release-please](.github/workflows/release-please.yml).

## [0.6.3](https://github.com/lordekeen/pi-qdrant-memory/compare/v0.6.2...v0.6.3) (2026-12-02)


### Bug Fixes

* **types:** follow pi 1.6 readonly render contract ([013340b](https://github.com/lordekeen/pi-qdrant-memory/commit/013340be9669e4014e7cd67074a9a27855a18ab1))

## [0.6.2](https://github.com/lordekeen/pi-qdrant-memory/compare/v0.6.1...v0.6.2) (2026-10-05)


### Bug Fixes

* stop the session-start scan from blocking, and keep the verified Qdrant client ([#78](https://github.com/lordekeen/pi-qdrant-memory/issues/78)) ([d866402](https://github.com/lordekeen/pi-qdrant-memory/commit/d8664024fedfdbeeea1063f9518049fa099c0ae4))

## [0.6.1](https://github.com/lordekeen/pi-qdrant-memory/compare/v0.6.0...v0.6.1) (2026-10-05)


### Bug Fixes

* second-token /qdrant completions no longer replace the whole command ([#74](https://github.com/lordekeen/pi-qdrant-memory/issues/74)) ([0109ec0](https://github.com/lordekeen/pi-qdrant-memory/commit/0109ec011c737506a73432ff1fd7968b1f65bf2c))

## [0.6.0](https://github.com/lordekeen/pi-qdrant-memory/compare/v0.5.0...v0.6.0) (2026-10-05)


### Features

* pre-flight the collection dimension before ingesting ([fcf9c47](https://github.com/lordekeen/pi-qdrant-memory/commit/fcf9c47160b014d74750b6fd173a1941bf9f3517)), closes [#72](https://github.com/lordekeen/pi-qdrant-memory/issues/72)


### Bug Fixes

* derive project overrides and mask confirmations from the field table ([c4418d2](https://github.com/lordekeen/pi-qdrant-memory/commit/c4418d240d9c43e44c3fb3d77c0085ce251d754f))
* drop the vestigial ingest guard and log embed errors before a fatal ensure ([e02e27a](https://github.com/lordekeen/pi-qdrant-memory/commit/e02e27ae6b80634bf706c8fec1c481041cfd256b))
* resolve the mode and pi-blackhole presence from one detection ([03648bb](https://github.com/lordekeen/pi-qdrant-memory/commit/03648bb308e5b7b438fc911b087df72aaed13ad3)), closes [#69](https://github.com/lordekeen/pi-qdrant-memory/issues/69)
* validate embedBatch output length and stop counting empty batches as failures ([aae5de5](https://github.com/lordekeen/pi-qdrant-memory/commit/aae5de559c1a4fadc2bf9c428adacf900b234aa1)), closes [#68](https://github.com/lordekeen/pi-qdrant-memory/issues/68)

## [0.5.0](https://github.com/lordekeen/pi-qdrant-memory/compare/v0.4.1...v0.5.0) (2026-10-03)


### ⚠ BREAKING CHANGES

* the eight /qdrant-* commands are replaced by one /qdrant command: /qdrant-status -> /qdrant status, /qdrant-search -> /qdrant search, /qdrant-remember -> /qdrant remember, /qdrant-forget -> /qdrant forget, /qdrant-settings -> /qdrant settings, /qdrant-clear -> /qdrant clear all, /qdrant-help -> /qdrant help, /qdrant-index-code -> /qdrant index code. The old names are no longer registered and a session-start notice announces the migration until the first successful /qdrant command.

### Features

* add the /qdrant argument grammar and completions ([a0556bd](https://github.com/lordekeen/pi-qdrant-memory/commit/a0556bdb36df46024421a8cf7c411de1ff963e69))
* add the settings-item mapping for the host SettingsList screen ([24fdad8](https://github.com/lordekeen/pi-qdrant-memory/commit/24fdad85f72a2c743b18b547846def8350a10cfe))
* add the TUI settings screen on pi's own SettingsList ([93b0dd6](https://github.com/lordekeen/pi-qdrant-memory/commit/93b0dd659ba739542da0c89559e7757895fbee0a))
* replace the /qdrant-* commands with one /qdrant command ([ffeb5f3](https://github.com/lordekeen/pi-qdrant-memory/commit/ffeb5f3189febb7e77b9745af0e04ce93e284391))
* show the /qdrant migration notice and harden persisted state ([6283670](https://github.com/lordekeen/pi-qdrant-memory/commit/628367042fc58cafe5431b69554ee3e491759a9e))


### Bug Fixes

* name the real expand key and never split graphemes ([#53](https://github.com/lordekeen/pi-qdrant-memory/issues/53), [#59](https://github.com/lordekeen/pi-qdrant-memory/issues/59)) ([31b3b2f](https://github.com/lordekeen/pi-qdrant-memory/commit/31b3b2f97bad48978402f79f11fe676556039804))

## [0.4.1](https://github.com/lordekeen/pi-qdrant-memory/compare/v0.4.0...v0.4.1) (2026-09-19)


### Bug Fixes

* resolve tracker issues [#48](https://github.com/lordekeen/pi-qdrant-memory/issues/48) through [#51](https://github.com/lordekeen/pi-qdrant-memory/issues/51) ([1b9cfb9](https://github.com/lordekeen/pi-qdrant-memory/commit/1b9cfb9fd6d0cce8692769855948cce462660e10)), closes [#49](https://github.com/lordekeen/pi-qdrant-memory/issues/49) [#50](https://github.com/lordekeen/pi-qdrant-memory/issues/50)

## [0.4.0](https://github.com/lordekeen/pi-qdrant-memory/compare/v0.3.3...v0.4.0) (2026-09-19)


### Features

* memory lifecycle, retraction ladder, and pre-save verification ([e1573e9](https://github.com/lordekeen/pi-qdrant-memory/commit/e1573e9a34c1715838bae88fc5abe3658d87fba2))


### Bug Fixes

* address tracker issues [#26](https://github.com/lordekeen/pi-qdrant-memory/issues/26), [#28](https://github.com/lordekeen/pi-qdrant-memory/issues/28), [#29](https://github.com/lordekeen/pi-qdrant-memory/issues/29), and [#31](https://github.com/lordekeen/pi-qdrant-memory/issues/31) ([5e5a2b3](https://github.com/lordekeen/pi-qdrant-memory/commit/5e5a2b363965b33d76a727f12139dddb48fc2ca8))
* deduplicate ensureCollection calls, restore count 404 behavior, and harden forget paths ([8b9372f](https://github.com/lordekeen/pi-qdrant-memory/commit/8b9372f69835517c5390c3be85909dbae9fbe0a9))
* resolve tracker issues [#41](https://github.com/lordekeen/pi-qdrant-memory/issues/41) through [#47](https://github.com/lordekeen/pi-qdrant-memory/issues/47) ([fd3785f](https://github.com/lordekeen/pi-qdrant-memory/commit/fd3785f597dc6093bd92a1497932b1604ba25891))

## [0.3.3](https://github.com/lordekeen/pi-qdrant-memory/compare/v0.3.2...v0.3.3) (2026-09-14)


### Bug Fixes

* chunk oversized embed batches to SYNC_BATCH_SIZE in code sync ([#16](https://github.com/lordekeen/pi-qdrant-memory/issues/16)) ([43c6154](https://github.com/lordekeen/pi-qdrant-memory/commit/43c61548dedcff4f088f4de28db2e04be550648f))
* extract split arrow function declarations in codescan ([#15](https://github.com/lordekeen/pi-qdrant-memory/issues/15)) ([2aae05d](https://github.com/lordekeen/pi-qdrant-memory/commit/2aae05d3c4d60303327ea6824ea625c16259c7f4))
* handle parameter braces and destructuring in codescan ([#14](https://github.com/lordekeen/pi-qdrant-memory/issues/14)) ([3df7456](https://github.com/lordekeen/pi-qdrant-memory/commit/3df7456d00819bcaca52e3b33dd71c8480622f84))
* scan past 200 lines to find definition endLine in codescan ([#19](https://github.com/lordekeen/pi-qdrant-memory/issues/19)) ([14bbeb6](https://github.com/lordekeen/pi-qdrant-memory/commit/14bbeb6ad8369ff21a3136b5d88b0ccbce3d7145))
* skip existing points and batch embeds in pending ingest ([#17](https://github.com/lordekeen/pi-qdrant-memory/issues/17)) ([227918f](https://github.com/lordekeen/pi-qdrant-memory/commit/227918f820b0e739f766dbc8ff8eb2db30275b11))
* warn when project override is masked by an env variable ([#18](https://github.com/lordekeen/pi-qdrant-memory/issues/18)) ([a8998ca](https://github.com/lordekeen/pi-qdrant-memory/commit/a8998ca1acf0ce39c598e88fcc1324c0394f4142))

## [0.3.2](https://github.com/lordekeen/pi-qdrant-memory/compare/v0.3.1...v0.3.2) (2026-09-12)


### Bug Fixes

* add Python venv directories to SKIP_DIRS ([#11](https://github.com/lordekeen/pi-qdrant-memory/issues/11)) ([33f25c7](https://github.com/lordekeen/pi-qdrant-memory/commit/33f25c7a616a4e5939c0e5948213756730fd8a14))
* allow clearing API keys via the interactive settings form ([#12](https://github.com/lordekeen/pi-qdrant-memory/issues/12)) ([87f9a7a](https://github.com/lordekeen/pi-qdrant-memory/commit/87f9a7ac58bedf66a8c06a56a9a0e73ee397640a))
* deduplicate concurrent runCodeSync invocations ([#9](https://github.com/lordekeen/pi-qdrant-memory/issues/9)) ([7b3ec6e](https://github.com/lordekeen/pi-qdrant-memory/commit/7b3ec6eb453578b6a8fb1dd7535427f22a9d99c7))
* handle multiline declarations in codescan ([#6](https://github.com/lordekeen/pi-qdrant-memory/issues/6), [#7](https://github.com/lordekeen/pi-qdrant-memory/issues/7), [#8](https://github.com/lordekeen/pi-qdrant-memory/issues/8)) ([4dac75d](https://github.com/lordekeen/pi-qdrant-memory/commit/4dac75de06c4ed617e45a093969b5b60e429784b))
* redact URL credentials in EmbeddingError messages and /qdrant-status ([#10](https://github.com/lordekeen/pi-qdrant-memory/issues/10)) ([48780f6](https://github.com/lordekeen/pi-qdrant-memory/commit/48780f66358ebcafe164930433eb7775289e3942))

## [0.3.1](https://github.com/lordekeen/pi-qdrant-memory/compare/v0.3.0...v0.3.1) (2026-09-12)


### Bug Fixes

* report collection totals on code memory status instead of sync delta ([52cbfbe](https://github.com/lordekeen/pi-qdrant-memory/commit/52cbfbee89ccdeed1153123378a499fa732e59de))

## [0.3.0](https://github.com/lordekeen/pi-qdrant-memory/compare/v0.2.2...v0.3.0) (2026-09-11)


### Features

* add the per-project settings store for allowlisted config overrides ([819cdcd](https://github.com/lordekeen/pi-qdrant-memory/commit/819cdcdbf8b248e5b3c5b5e9ab0f27a530521d5d))
* make /qdrant-settings scope-aware — allowlisted keys write this project's store, the other nine keep writing the global file ([3bcb3f0](https://github.com/lordekeen/pi-qdrant-memory/commit/3bcb3f0c170843b6b14f70d35922d2ac388b9220))
* re-resolve the effective config on session_start and gate the code sync on the live value ([b0f6c43](https://github.com/lordekeen/pi-qdrant-memory/commit/b0f6c435c2656c98a409a760f8572e8d59c0c716))
* surface this project's overrides on /qdrant-status ([c4a4b06](https://github.com/lordekeen/pi-qdrant-memory/commit/c4a4b06e8ce0e9036ace413639228895f2d09b5e))


### Bug Fixes

* reload the effective config after a global settings write ([6e23a07](https://github.com/lordekeen/pi-qdrant-memory/commit/6e23a0772af89325328fdf0a0e55e61657707a8d))

## [0.2.2](https://github.com/lordekeen/pi-qdrant-memory/compare/v0.2.1...v0.2.2) (2026-09-11)


### Bug Fixes

* document that codeScoreThreshold is per-model ([4a3e851](https://github.com/lordekeen/pi-qdrant-memory/commit/4a3e85157e70376c45f2f616b8521cca8480468d))

## [0.2.1](https://github.com/lordekeen/pi-qdrant-memory/compare/v0.2.0...v0.2.1) (2026-09-11)


### Bug Fixes

* raise default codeScoreThreshold from 0.4 to 0.55 ([5123222](https://github.com/lordekeen/pi-qdrant-memory/commit/51232229d8a05660b52fdbb8b111efe5532dd53f))
* show the file path for file-level code summaries ([22be140](https://github.com/lordekeen/pi-qdrant-memory/commit/22be140dd4a606302ce914c5a3739ebdfafcd9fb))
* tool errors name the invoked tool exactly once ([b973c08](https://github.com/lordekeen/pi-qdrant-memory/commit/b973c08f13745cdb3014929c357e005480e9d4a1))

## [0.2.0](https://github.com/lordekeen/pi-qdrant-memory/compare/v0.1.0...v0.2.0) (2026-09-11)


### Features

* batch embeddings for code-memory sync (phase 3) ([c410f74](https://github.com/lordekeen/pi-qdrant-memory/commit/c410f74b6e47acfd6211a5bbb7d5d725c88228ce))
* code_memory tool, index-code command, sync wiring, flip notice (phase 6) ([afbe85b](https://github.com/lordekeen/pi-qdrant-memory/commit/afbe85b7f456c2f56eaced0faeb73943f1243fc6))
* code-memory config groundwork (phase 1) ([292ec77](https://github.com/lordekeen/pi-qdrant-memory/commit/292ec7798a1eaf414dce36c0fe7d9f3aa4611255))
* code-memory sync engine (phase 5) ([a89ae3d](https://github.com/lordekeen/pi-qdrant-memory/commit/a89ae3d2677f77552a199a81b8812baeb936e299))
* qdrant surface for code-memory sync (phase 2) ([a02d6ac](https://github.com/lordekeen/pi-qdrant-memory/commit/a02d6acd6e871c323f2933b5670d2a808630221c))
* standalone structural code extractor (phase 4) ([561fe86](https://github.com/lordekeen/pi-qdrant-memory/commit/561fe86bfe5c44b716cbecf2cd2ef4dc104a276d))


### Bug Fixes

* code sync deleted every point it had just written ([4c483de](https://github.com/lordekeen/pi-qdrant-memory/commit/4c483dee458c1432e87f2e3bf8a45c0e8bd77456))
* code-memory review fixes (live-verified defects) ([c8a4f95](https://github.com/lordekeen/pi-qdrant-memory/commit/c8a4f950e55b9858121bd90552e13953824e79fa))
* mark pi-bundled peers optional; regenerate lockfile ([bb1541e](https://github.com/lordekeen/pi-qdrant-memory/commit/bb1541ec01ced62634c0a1171f13b2aa09bf8242))
* sync lockfile with peerDependencies; make renderer-seam test env-agnostic ([012176d](https://github.com/lordekeen/pi-qdrant-memory/commit/012176d81457edbbe2eee3fa8f2e49259396d97e))

## [0.1.0] - 2026-09-10

### Added

- `memory_save` / `memory_search` agent tools over a per-project Qdrant
  collection, with deterministic content-hash point ids (idempotent writes).
- Mode 1 (pi-blackhole pending-artifact ingest at session start/shutdown) and
  Mode 2 (own compaction-summary capture), auto-detected or forced via config.
- `/qdrant-status`, `/qdrant-settings` (interactive form + CLI), `/qdrant-remember`,
  `/qdrant-search`, `/qdrant-clear`, `/qdrant-help` — structured TUI entries,
  never LLM-context output.
- Footer statusline: `🧠 Memory (N): <mode> (<collection>)` with live mode
  resolution and repaint on every successful save/clear.
- Hot config reload on settings writes; graceful degradation everywhere
  (bounded requests, typed error statuses, best-effort statusline).
- Zero runtime dependencies; pi-bundled `@earendil-works/*` modules consumed
  via lazy dynamic imports.
