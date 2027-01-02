# Swift Ios Concurrency

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-FormerExpose%2Fswift-ios-concurrency-0A66C2?logo=github)](https://skills.sh/FormerExpose/swift-ios-concurrency)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/FormerExpose/swift-ios-concurrency)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/FormerExpose/swift-ios-concurrency)

Production-ready AI coding agent skills for **Swift Ios Concurrency** (`image`, `ios`, `mobile`, `sqlite`, `swift`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install any skill with the [`skills`](https://www.npmjs.com/package/skills) CLI and run the bundled workspace baseline inspector:

```bash
npx -y skills add FormerExpose/swift-ios-concurrency@image -y
node .agents/skills/image/scripts/check-image.mjs --json
```

Or install the complete repository pack:

```bash
npx -y skills add FormerExpose/swift-ios-concurrency -y
node .agents/skills/image/scripts/check-image.mjs --json
```

## Included Skills (5)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`image`](./skills/image/SKILL.md)** | AI Image Generation | [`check-image.mjs`](./skills/image/scripts/check-image.mjs) | `npx -y skills add FormerExpose/swift-ios-concurrency@image -y` | Production image processing and media pipeline patterns covering magic-byte validation, decompression-bomb pixel ca... |
| 2 | **[`ios`](./skills/ios/SKILL.md)** | Apple iOS Native | [`check-ios.mjs`](./skills/ios/scripts/check-ios.mjs) | `npx -y skills add FormerExpose/swift-ios-concurrency@ios -y` | Production iOS native engineering patterns for Swift 6 strict concurrency, actor isolation, @Observable SwiftUI sta... |
| 3 | **[`mobile`](./skills/mobile/SKILL.md)** | Mobile Systems Architecture | [`check-mobile.mjs`](./skills/mobile/scripts/check-mobile.mjs) | `npx -y skills add FormerExpose/swift-ios-concurrency@mobile -y` | Cross-platform mobile systems architecture covering offline-first transactional outboxes, deterministic idempotency... |
| 4 | **[`sqlite`](./skills/sqlite/SKILL.md)** | ORMs And Relational Databases | [`check-sqlite.mjs`](./skills/sqlite/scripts/check-sqlite.mjs) | `npx -y skills add FormerExpose/swift-ios-concurrency@sqlite -y` | Production SQLite 3 embedded database engineering covering WAL concurrency pragmas, `STRICT` typed tables, `BEGIN I... |
| 5 | **[`swift`](./skills/swift/SKILL.md)** | Apple Native Languages | [`check-swift.mjs`](./skills/swift/scripts/check-swift.mjs) | `npx -y skills add FormerExpose/swift-ios-concurrency@swift -y` | Production Swift 6 engineering featuring compile-time data-race safety, actor state isolation, structured `TaskGrou... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/image/scripts/check-image.mjs --json
node skills/image/scripts/check-image.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
