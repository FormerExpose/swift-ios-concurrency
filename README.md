# Swift Ios Concurrency

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-FormerExpose%2Fswift-ios-concurrency-0A66C2?logo=github)](https://skills.sh/FormerExpose/swift-ios-concurrency)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/FormerExpose/swift-ios-concurrency)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/FormerExpose/swift-ios-concurrency)

Production-ready AI coding agent skills for **Swift Ios Concurrency** (`ios`, `swift`, `mobile`, `sqlite`, `image`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install and verify workspace baseline in one command with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx -y skills add FormerExpose/swift-ios-concurrency@ios -y && node .agents/skills/ios/scripts/check-ios.mjs --json
```

Or install the complete repository pack and run diagnostics:

```bash
npx -y skills add FormerExpose/swift-ios-concurrency -y && node .agents/skills/ios/scripts/check-ios.mjs --json
npx -y skills add FormerExpose/swift-ios-concurrency --skill ios --skill swift -y && node .agents/skills/ios/scripts/check-ios.mjs --json
```

## Included Skills (5)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`ios`](./skills/ios/SKILL.md)** | Apple iOS Native | [`check-ios.mjs`](./skills/ios/scripts/check-ios.mjs) | `npx -y skills add FormerExpose/swift-ios-concurrency@ios -y && node .agents/skills/ios/scripts/check-ios.mjs --json` | Production iOS native engineering patterns for Swift 6 strict concurrency, actor isolation, @Observable SwiftUI sta... |
| 2 | **[`swift`](./skills/swift/SKILL.md)** | Apple Native Languages | [`check-swift.mjs`](./skills/swift/scripts/check-swift.mjs) | `npx -y skills add FormerExpose/swift-ios-concurrency@swift -y && node .agents/skills/swift/scripts/check-swift.mjs --json` | Production Swift 6 engineering featuring compile-time data-race safety, actor state isolation, structured `TaskGrou... |
| 3 | **[`mobile`](./skills/mobile/SKILL.md)** | Mobile Systems Architecture | [`check-mobile.mjs`](./skills/mobile/scripts/check-mobile.mjs) | `npx -y skills add FormerExpose/swift-ios-concurrency@mobile -y && node .agents/skills/mobile/scripts/check-mobile.mjs --json` | Cross-platform mobile systems architecture covering offline-first transactional outboxes, deterministic idempotency... |
| 4 | **[`sqlite`](./skills/sqlite/SKILL.md)** | ORMs And Relational Databases | [`check-sqlite.mjs`](./skills/sqlite/scripts/check-sqlite.mjs) | `npx -y skills add FormerExpose/swift-ios-concurrency@sqlite -y && node .agents/skills/sqlite/scripts/check-sqlite.mjs --json` | Production SQLite 3 embedded database engineering covering WAL concurrency pragmas, `STRICT` typed tables, `BEGIN I... |
| 5 | **[`image`](./skills/image/SKILL.md)** | AI Image Generation | [`check-image.mjs`](./skills/image/scripts/check-image.mjs) | `npx -y skills add FormerExpose/swift-ios-concurrency@image -y && node .agents/skills/image/scripts/check-image.mjs --json` | Production image processing and media pipeline patterns covering magic-byte validation, decompression-bomb pixel ca... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/ios/scripts/check-ios.mjs --json
node skills/ios/scripts/check-ios.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
