# Modern Apple iOS Native Architecture, Swift Concurrency & Mobile Patterns

Modern Apple iOS Native Architecture, Swift Concurrency & Mobile Patterns — curated by Former Expose (@FormerExpose) covering ios, swift, mobile, sqlite.

- **Repository**: `FormerExpose/swift-ios-concurrency`
- **Skills**: 5 domain-native Agent Skills
- **Stacks**: SQLite 3 / WAL Mode, STRICT Tables, BEGIN IMMEDIATE & External-Content FTS5 (1), Streaming Image Pipeline (libvips / Sharp / AVIF & WebP) (1), Swift 6 / Strict Concurrency, Actors, Sendable Contracts & TaskGroup Cancellation (1), Swift 6 / SwiftUI / Apple Platforms (1), TypeScript / Mobile Offline-First Outbox, Idempotency Keys & Adaptive Backoff Sync (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add FormerExpose/swift-ios-concurrency
```

List available skills or install specific skills selectively:

```bash
npx skills add FormerExpose/swift-ios-concurrency --list
npx skills add FormerExpose/swift-ios-concurrency --skill ios
npx skills add FormerExpose/swift-ios-concurrency --skill ios --skill swift
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`ios`](./skills/ios/SKILL.md) | iOS | Apple iOS Native | Swift 6 / SwiftUI / Apple Platforms | [`check-ios.mjs`](./skills/ios/scripts/check-ios.mjs) | `npx skills add FormerExpose/swift-ios-concurrency --skill ios` |
| 2 | [`swift`](./skills/swift/SKILL.md) | Swift | Apple Native Languages | Swift 6 / Strict Concurrency, Actors, Sendable Contracts & TaskGroup Cancellation | [`check-swift.mjs`](./skills/swift/scripts/check-swift.mjs) | `npx skills add FormerExpose/swift-ios-concurrency --skill swift` |
| 3 | [`mobile`](./skills/mobile/SKILL.md) | Mobile | Mobile Systems Architecture | TypeScript / Mobile Offline-First Outbox, Idempotency Keys & Adaptive Backoff Sync | [`check-mobile.mjs`](./skills/mobile/scripts/check-mobile.mjs) | `npx skills add FormerExpose/swift-ios-concurrency --skill mobile` |
| 4 | [`sqlite`](./skills/sqlite/SKILL.md) | SQLite | ORMs And Relational Databases | SQLite 3 / WAL Mode, STRICT Tables, BEGIN IMMEDIATE & External-Content FTS5 | [`check-sqlite.mjs`](./skills/sqlite/scripts/check-sqlite.mjs) | `npx skills add FormerExpose/swift-ios-concurrency --skill sqlite` |
| 5 | [`image`](./skills/image/SKILL.md) | Image | AI Image Generation | Streaming Image Pipeline (libvips / Sharp / AVIF & WebP) | [`check-image.mjs`](./skills/image/scripts/check-image.mjs) | `npx skills add FormerExpose/swift-ios-concurrency --skill image` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`ios`](./skills/ios/SKILL.md) | Production iOS native engineering patterns for Swift 6 strict concurrency, actor isolation, @Observable SwiftUI state, structured cancellation, and Keychain-safe networking. | [Architecture](./skills/ios/references/architecture-rules.md) · [Checklist](./skills/ios/references/verification-checklist.md) |
| [`swift`](./skills/swift/SKILL.md) | Production Swift 6 engineering featuring compile-time data-race safety, actor state isolation, structured `TaskGroup` cancellation, and value-type `Sendable` domain models. | [Architecture](./skills/swift/references/architecture-rules.md) · [Checklist](./skills/swift/references/verification-checklist.md) |
| [`mobile`](./skills/mobile/SKILL.md) | Cross-platform mobile systems architecture covering offline-first transactional outboxes, deterministic idempotency keys, radio-aware retry backoff, and cold-start budget enforcement. | [Architecture](./skills/mobile/references/architecture-rules.md) · [Checklist](./skills/mobile/references/verification-checklist.md) |
| [`sqlite`](./skills/sqlite/SKILL.md) | Production SQLite 3 embedded database engineering covering WAL concurrency pragmas, `STRICT` typed tables, `BEGIN IMMEDIATE` write-lock hygiene, external-content FTS5 search triggers, and safe online backups. | [Architecture](./skills/sqlite/references/architecture-rules.md) · [Checklist](./skills/sqlite/references/verification-checklist.md) |
| [`image`](./skills/image/SKILL.md) | Production image processing and media pipeline patterns covering magic-byte validation, decompression-bomb pixel caps, EXIF stripping, and bounded libvips streaming. | [Architecture](./skills/image/references/architecture-rules.md) · [Checklist](./skills/image/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
swift-ios-concurrency/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── ios/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-ios.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/ios/scripts/check-ios.mjs
node skills/ios/scripts/check-ios.mjs --json --cwd .
node skills/ios/scripts/check-ios.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Former Expose. See [LICENSE](./LICENSE).
