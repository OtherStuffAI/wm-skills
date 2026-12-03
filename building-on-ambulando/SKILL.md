---
name: building-on-ambulando
description: Design, implement or review changes to Ambulando itself across Android, Mac, iPhone and web, preserving local-first responsiveness and its NStack/Autopilot boundaries. For independent applications using NStack, use the NStack integration guidance instead.
---

# Building on Ambulando

Use this project skill for agents and developers changing Ambulando. Read the target repository's instructions and the affected client references in [clients](references/clients.md) before designing the change.

## Preserve the local-first experience

The UI renders available local data immediately. Navigation, message rendering and interaction remain usable while synchronisation runs in the background. Opening a channel must not wait for unrelated workspace hydration, metadata, profiles, indexing or broad catch-up.

- Read persisted local state through the client's existing observation path. Keep network scheduling in its sync layer rather than introducing network-dependent views.
- For content not yet held locally, schedule a targeted foreground fetch and show loading only for the missing content. Prioritise what the user is opening over background work.
- Reuse and coalesce existing jobs, bound concurrency and apply scoped invalidation. A new feature should sync what it needs; broad reloads require a concrete reason and must preserve responsiveness.
- Keep expensive parsing, decryption and reconciliation off the UI thread. Background network work can still block rendering through CPU, database locks or broad observation updates: examine the whole path.
- Save supported offline edits durably and sync them later through the existing outbox/write queue. Define conflict, retry and reconnect behaviour; identify operations that genuinely need a server or agent. Do not promise every operation works offline.
- Keep local data, queued writes and sync cursors isolated by the client's full backend/identity/namespace/workspace boundary. Local availability does not grant new server authority.

## Respect system ownership

**Ambulando** owns its experience, domain behaviour, schemas, formats and local working state. **NStack** supplies generic shared persistence, revisions, storage and access enforcement. **Autopilot** owns agent execution, sessions and managed apps.

The architectural direction is that connecting Ambulando to a user's NStack provisions the app's required schema through generic capabilities. Verify the selected contract, target-instance support and migration/provisioning implementation before claiming this is delivered. Source presence, a design document or an app signature alone establishes neither deployment nor user permission.

Use supported contracts and preserve existing record identities, revisions and installed-client compatibility. Before proposing a bespoke endpoint or moving app rules into NStack, identify the exact reusable capability gap and consult the project's NStack boundary guidance. Keep credentials in supported signing/key-custody mechanisms.

## Separate principles, implementation and evolving design

Label claims as an agreed principle, verified current implementation or future direction. Navigation layout and work-management design are evolving: read current approved task/specification and repository design references rather than freezing today's layout or workflow into this skill. Fast navigation independent of background state loading is the firm rule.

Make routine implementation choices within these boundaries. If a request conflicts with an agreed principle, explain the conflict, propose an aligned approach and bring an actual principle change to the product owner. For cross-system responsibilities or contracts, also read the latest approved suite architecture reference under the project's instructions; surface material conflicts before a consequential change.

## Check the changed experience

Trace the feature's local read, write, observation and sync paths. For changes affecting loading, navigation or shared state, verify cached channel/message rendering, targeted loading of uncached content, interaction during background catch-up, offline use and reconnect as applicable. Compare relevant before/after timings; a passing build alone cannot show that navigation stayed fast. Use each affected client's existing performance checks and report measurements and any untested device cases.

Use the [client delivery guidance](references/clients.md) and current repository commands. Track platform gaps on the originating feature task; separate source, local/simulated checks, device checks and released behaviour. Operational briefs and private evidence stay in verified ignored `tmp/docs/handoffs/` or authorized task/doc surfaces. Maintain this skill in the shared skills repository; installed copies are distributions, not separate rulebooks.
