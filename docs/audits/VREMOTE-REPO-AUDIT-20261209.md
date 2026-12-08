# VRemote repository audit & documentation reconciliation

**Audit date:** 2026-12-09 Asia/Ho_Chi_Minh  
**Disposition:** PARTIAL — owner decisions/runtime acceptance remain blocked.  
**Scope:** Markdown governance evidence only; no code, tests, CI, scripts, config, secrets, runtime, or settings changed.

## Inventory
Live org listing returned 26 repos; exactly 25 match the VSpace#399 allowlist. BizOpt is outside scope and was not audited. 23 default branches are main; owner-controlled exceptions remain vmarket-service=claude/mk-136-skeleton and vmarket-web=develop-themvv. vremote is unarchived, default branch main.

## Canonical map
- [README](../../README.md): overview/product boundary; contains historical and target-flow statements.
- [docs index](../README.md): navigation.
- [Canonical STATUS](../implementation/STATUS.md): explicitly declared canonical implementation status.
- [DSG-VREMOTE-002](../design/DSG-VREMOTE-002-platform-standardization.md): design target, not acceptance evidence.
- [API contract](../../api/vremote/): contract v0.0.1; changes require owner approval.
- [Issue #12](https://github.com/vplus-vn/vremote/issues/12): consolidated implementation ledger with 2026-11-29 audit checkpoint.
- [Issue #1](https://github.com/vplus-vn/vremote/issues/1): P1 decision record; D2/D3/D4 and P2 gate decisions pending.
- [Issue #44](https://github.com/vplus-vn/vremote/issues/44): Android RK3566 real-device acceptance.
The docs index labels P1-STATUS.md and P1-implementation-status.md as superseded historical snapshots.

## Semantic conflicts / findings
1. README narrates v0.1.0 prototype and target production flow; issue #12 contains a detailed 2026-11-29 v0.1.2 code audit. STATUS.md still frames v0.1.0/v0.2.0 as current transition. Do not reconcile release/version statements without owner confirmation.
2. Initial #12 checklist says auth/SSO, CI and production deployment absent; appended checkpoint corrects this: CoreLib adapter exists but selection/trust policy unresolved; console username/password proxy login exists but is not authorization-code SSO; workflows exist but current green CI is not evidenced; 2026-10-23 successful deploy is historical only.
3. Persistence/security remains partial: session/command/audit file-backed; nonce/revocation not proven wired end-to-end; TTL BSON-vs-epoch mismatch; tenant enforcement sample defaults off. No production safety claim.
4. README's old statement that session close does not push session.disable conflicts with #12 audit noting best-effort session.disable was added. Docs owner should reconcile after implementation/runtime verification.
5. Full path/link/anchor and duplicate audit was not exhaustive in this pass.

## Issues / PR evidence
Live OPEN issue search returned #44 (device validation), #12 (consolidated checklist, updated 2026-11-28), #1 (P1 decision review). Closed historical items include #13–#16 and #7; closure is not acceptance proof, and #12 states no acceptance item was closed by its audit.
PR search did not provide a reliable exhaustive current inventory. #12 references implementation PR #8 and deploy pipeline PR #9. Historical successful run #39893049639 (2026-10-23) is not current runtime evidence. No PR was approved/merged in this batch.

## Acceptance ledger
| Area | State |
|---|---|
| Contract v0.0.1 | Documented; owner sign-off not reverified |
| Auth trust mode | BLOCKED: CheckRef/CoreLib/JWT key policy |
| Console SSO | PARTIAL: proxy login, not auth-code proof |
| Mongo/live persistence | NOT ACCEPTED: live integration and durable session/command/audit unresolved |
| Tenant isolation | BLOCKED pending fleet plan and cross-tenant tests |
| Nonce/revocation/TTL | NOT ACCEPTED; wiring/type/replay evidence absent |
| CI | Current green run NOT EVIDENCED |
| Production | NOT VERIFIED currently |
| Real device | #44 OPEN awaiting tester outcomes |
| Owner acceptance | NOT ACCEPTED |

## Next steps
1. Product/Security approves auth adapter and mandatory JWT signature/key policy.
2. Engineering provides live Mongo integration, durable session/command/audit, nonce/revocation and TTL correctness tests.
3. Approve tenant enforcement only after cross-tenant tests and fleet migration plan.
4. QA records #44 outcomes (crash, display, control) with app version.
5. Ops verifies current deployed SHA, health, Mongo/TURN and device connectivity; do not cite 2026-10-23 as current.
6. Docs owner reconciles README/STATUS against approved release decision, then performs complete link/anchor/duplicate audit.

## Delivery
Proposed on a feature branch; **not delivered** until docs-only PR owner approval, checks and branch protection pass, and it merges to main. No runtime or implementation acceptance claimed.
