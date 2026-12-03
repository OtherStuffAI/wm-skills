# Client references and delivery

Resolve the active checkout and read its instructions first. The paths below are the current project layout under `~/code/ambulando`; historical `~/code/wm/flightdeck` and `native-android` are not the active clients. Historical documentation may still say Tower or Flight Deck: use NStack and Ambulando in new prose while preserving actual API identifiers and paths.

| Client | Active repository | Read for the affected change |
| --- | --- | --- |
| Android | `android` — Kotlin / Jetpack Compose | `AGENTS.md`, `docs/architecture.md`, `docs/screen-performance.md`, applicable navigation docs and `docs/parity-matrix.md` |
| Mac and iPhone | `native-ip` — Swift / SwiftUI | `AGENTS.md`, `docs/architecture.md`, `docs/native-multi-workspace.md`, `docs/multi-workspace-storage.md`, `docs/mac-performance.md`, applicable navigation docs and parity matrix |
| Web | `sol` — browser client | `agents.md` and matching `claude.md`, `README.md`, `docs/checkout_semantics.md`, relevant `docs/design/`, `docs/asbuilt/architecture.md`, `docs/playwright-performance-baseline.md` |

## Existing implementation seams

Android observes partitioned SQLite. Its `SyncEngine` owns network jobs, coalesces keyed work and prioritises user/visible requests over background work with reserved foreground capacity. Read the current architecture and code before changing scheduling or observation.

Swift follows `SyncEngine → SQLite → observation → SwiftUI`; views consume local state. Current multi-workspace/storage documents supersede historical single-workspace descriptions in the architecture inventory. Preserve full-boundary partitioning and independent scheduling.

Web renders persisted Dexie collections, preferably through `liveQuery`, with transport, local rows and UI projections separated. Heavy sync, crypto and reconciliation belong off the main thread. Run its required Playwright performance baseline after UI changes and report observed numbers against the documented baseline. These descriptions are entry points, not claims that every planned capability is implemented.

## Delivery order and evidence

For approved feature implementation, Android is first, Mac second; web and iPhone may catch up through the approved parity workflow. Keep the agreed behaviour consistent and record each platform's status on the feature task. The scheduled catch-up process uses approved tasks/specifications; leaving a task does not establish that it ran.

- **Android:** Follow repository release checks and the enrolled native AP Vault/Zapstore workflow. Deliver a tested higher-version, non-debuggable APK with the durable certificate, source pushed to the current supported remote, verified signatures, official-relay/catalogue evidence and actual download/upgrade checks. Use the installed `ap-vault-zapstore` skill for publication. Retired Forgejo hosting is not a prerequisite. Respect explicit source-only or no-publication requests.
- **Mac:** Validate, commit and push GitHub `main`, verify the remote commit and report the Mac build number. Pete pulls and builds locally. Source delivery does not prove an installed Mac update.
- **Web and iPhone:** Follow the repository's current build, signing, activation and distribution rules. Track pending parity and toolchain/access blockers explicitly; report build numbers and distinguish validated source from a running or installed update.

Instruction-only skill changes require instruction/link validation, not an application build or release. A feature request is not authority to restart adjacent platform services. Use current repository procedures rather than copying transient commands or build numbers into this skill.
