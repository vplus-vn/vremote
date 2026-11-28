# VRemote — Implementation and runtime evidence status (canonical)

Snapshot date: **2026-11-29**  
Repository: `vplus-vn/vremote`  
Audited branch: `main`  
Audited commit: `254cda212d5bfbf005839e869719f7980679ba74`  
Recursive tree: **262 entries / 177 blobs**, not truncated; **23 documentation and documentation-like artifacts**.

> This document separates code present in Git, automated checks, deployment workflow evidence and live runtime evidence. A merged PR or successful historical deploy is not proof of current Production state.

## 1. Source-of-truth and version boundary

- `api/vremote/` is the locked machine-readable contract **0.0.1** (OpenAPI, AsyncAPI and signing vectors). Do not change it without an approved contract change.
- `docs/implementation/STATUS.md` is the only current implementation-status source.
- `P1-STATUS.md`, `P1-implementation-status.md` and `P1-next-code.md` are historical/superseded snapshots.
- `REQ-VREMOTE-001` and `DSG-VREMOTE-001` remain draft target documents; `DSG-VREMOTE-002` describes the platform-standardization target.
- `vremote_v0.1.0` is the frozen historical baseline. The repository contains later implementation beyond that baseline; do not use the old baseline paragraph as the current implementation inventory.
- The current `main` head is a documentation path-map commit. The last code-bearing main commit observed is `7c81edbefcc90e69fcb4b7e8484678157aa275b0`.

## 2. Code-level implementation on main

### Backend and API

- `backend/composer.json`: PHP `^8.3`, Laravel `^13.8`, MongoDB Laravel integration `^5.8`, and `vplus-platform/core-lib` `dev-main`.
- `backend/routes/api.php` exposes health/ready, Platform-proxied login, agent pairing, devices, sessions, commands, audit, integrations, enrollment and transfer routes under `/api/vremote`.
- Enrollment and transfer routes are explicitly domain additions outside locked contract `api/vremote` 0.0.1; the OpenAPI contract has not been silently expanded.
- Backend signing code and Kotlin signer tests exist for HMAC canonicalization. The API contract and golden vectors remain the authority.

### Platform authentication

- Console login exists: the React console posts credentials to `/api/vremote/v1/auth/login`, stores the returned token in local/session storage and attaches a Bearer token to API calls. This is a packaged login flow, not evidence of an OAuth2 authorization-code redirect/callback implementation.
- `AppServiceProvider` supports several Platform adapters. With the sample `.env.example` setting `VREMOTE_PLATFORM_INTROSPECT=true` and a non-empty `VREMOTE_PLATFORM_URL`, the CheckRef adapter is selected before the CoreLib adapter. CoreLib is selected when the required core JWT key is configured; OIDC/JWT/HTTP fallbacks remain.
- The CheckRef adapter verifies the returned JWT when a public key is configured; its code also has an unverified payload fallback when no key is available. Security/Platform owner must confirm the intended production trust configuration before acceptance.

### Persistence and authorization

- MongoDB bindings exist for Device, Enrollment, AccessGrant, DeviceTransfer, Nonce and RevokedSession repositories.
- Device repository selection uses MongoDB when `DB_CONNECTION=mongodb`; otherwise it falls back to the config/JSON device repository.
- Session, Command and Audit repository interfaces are still bound to file-backed `SessionStore`, `CommandStore` and `AuditStore` JSON files. These stores use read-modify-write file operations and are not durable shared Mongo repositories.
- `AuthorizationService` can enforce device owner tenant and active access grants. However `VREMOTE_ENFORCE_TENANT` defaults to false in the sample config; the session controller then uses permission-only authorization. Do not claim production tenant isolation without the approved fleet migration, enabled setting and live tests.
- Session close sends a best-effort `session.disable` to the agent. The session-token verifier does not consult `RevokedSessionRepository`; the revocation repository is bound but end-to-end revocation is not established.
- `NonceRepository` and its Mongo implementation are present and bound. A call site from the backend dispatch/verification flow was not found in the audited main tree; do not claim server-side nonce persistence is active until wired and tested.

### MongoDB migration and TTL behavior

- `backend/database/migrations/2026_09_11_000001_vremote_mongo_indexes.php` exists and attempts indexes for device/session/command/audit/enrollment/grant/transfer/nonce/revocation collections.
- The migration catches and suppresses per-index errors; a successful deployment job does not prove every index exists.
- The migration comment itself notes Mongo TTL indexes require BSON UTCDateTime. Current nonce/revocation repository methods store epoch integers in `seenAt`/`expiresAt`; TTL auto-expiry is therefore not demonstrated by the current implementation.
- A live MongoDB integration run and collection/index inspection have not been evidenced in this audit.

### Console, signaling and Android

- Console source implements login, device listing/registration, pairing, enrollment UI, session open/close, WebRTC signaling and MJPEG data-channel rendering. The package exposes build/test scripts; no console test files were found in the audited tree.
- Signaling Node source and `server.test.ts` exist; package build/test scripts are declared.
- Android agent uses Java/Kotlin target 17; HMAC signer and a Kotlin unit test exist. The standalone build-agent workflow builds debug; the Production deploy workflow conditionally uses release signing when its keystore secret is present.
- P2 input injection remains gated by the R1 Android proof-of-concept and separate security acceptance.

## 3. Workflow and deployment evidence

Workflow definitions present on main:

- `.github/workflows/ci.yml`: contract, backend, console, signaling and Android jobs with push/PR triggers.
- `.github/workflows/test-backend.yml`: backend and console checks for relevant PR paths.
- `.github/workflows/build-agent.yml`: standalone Android agent build.
- `.github/workflows/deploy-production.yml`: automatic push-to-main deployment for non-documentation changes plus manual `workflow_dispatch`.

The Production workflow ignores `.github/**`, `docs/**` and `**/*.md` on its push trigger. A docs-only commit does not deploy.

**Last observed successful Production workflow:** [run #39893049639](https://github.com/vplus-vn/vremote/actions/runs/39893049639), on `main@7c81edbefcc90e69fcb4b7e8484678157aa275b0`, 2026-10-23. Both `build-agent` and `deploy` jobs completed successfully; the deploy job's smoke-check step completed successfully. The associated APK build run is [#39893049574](https://github.com/vplus-vn/vremote/actions/runs/39893049574).

This is historical deployment evidence only. The current live server, active release symlink, live MongoDB data/indexes, TURN reachability and enrolled-device behavior were not queried. The current `main` head is later than the deployed code commit by a documentation-only path-map commit; do not describe this as a fresh runtime verification.

No workflow run associated with the current documentation-only HEAD was observed in the recent run listing. Workflow definitions are not the same as a green current CI gate.

## 4. Issue and PR reconciliation

- Issues: **11 total — 3 OPEN (#1, #12, #44), 8 CLOSED**. The closed issues include historical handoff, CI, live-Mongo verification and deployment records. Closed state alone is not proof that every original acceptance item was met.
- Pull requests: **80 total — 78 merged, 2 closed without merge, 0 open** at this audit. PR #91 added the previous path map and merged to main on 2026-11-27. Its review list contains no formal review submission.
- Branches: `develop` is 14 commits behind main; `develop-themvv` 234 behind; `develop-chau` 30 behind. They have no commits ahead of main in the comparisons performed. Preserve these branches; do not force-push, rebase or change defaults as part of docs work.
- Existing canonical remaining-work issue: [#12](https://github.com/vplus-vn/vremote/issues/12). Hardware confirmation remains in [#44](https://github.com/vplus-vn/vremote/issues/44); pre-implementation decisions remain tracked in [#1](https://github.com/vplus-vn/vremote/issues/1).

## 5. Outstanding acceptance gaps

1. Move Session/Command/Audit persistence off JSON files to the approved durable store and validate concurrency/audit durability.
2. Wire nonce persistence and session-token revocation into the actual request/dispatch/verification paths; correct TTL field types and verify indexes.
3. Run live MongoDB integration tests for migrations, enrollment, transfer, reset, authorization and repository behavior.
4. Confirm the Platform auth mode and require an approved signature-verification/trust configuration; validate entitlement and tenant claims.
5. Obtain owner-approved fleet migration evidence before enabling tenant enforcement; test cross-tenant denial and access-grant expiry/revocation.
6. Verify the exact Android APK signing mode and update compatibility for the installed fleet.
7. Obtain current Production/runtime evidence for health, readiness, MongoDB, TURN relay, signaling, agent enrollment and real-device view/control. The 2026-10-23 workflow success is not a substitute.
8. Resolve the remaining product decisions in #1 (expected VPS capacity/bandwidth, Platform identity/entitlement boundary and deviceId↔machineCode ownership); P2 remains gated on R1.

## 6. Acceptance rule

A capability is **implemented** only when code and relevant tests support it; **partial** when only part of the path exists; **absent** when no implementation is found; **superseded** when a historical document is replaced by a canonical source; and **blocked** when owner, environment or security evidence is required. Runtime/Production acceptance requires direct current evidence and owner sign-off. No repository is marked fully accepted by this document alone.
