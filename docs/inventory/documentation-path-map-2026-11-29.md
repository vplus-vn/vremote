# vremote — documentation path map (2026-11-29)

- Repository: `vplus-vn/vremote`
- Audited branch: `main`
- Audited commit: `254cda212d5bfbf005839e869719f7980679ba74`
- Recursive tree: **262 entries / 177 blobs**, not truncated.
- Documentation-like artifacts: **23**.
- Previous map: [2026-11-27 map](documentation-path-map-2026-11-27.md), superseded because it described 16 artifacts at older commit `7c81edb`.
- Canonical index: [docs/README.md](../README.md)
- Canonical implementation status: [implementation/STATUS.md](../implementation/STATUS.md)

## Source-of-truth and lifecycle rules

- Product contract: `PROJECT.md`; product overview: root `README.md`.
- Machine contract v0.0.1: `api/vremote/README.md`, `openapi.yaml`, `asyncapi.yaml`, `signing.md`. Contract changes require approval.
- Current code/runtime evidence: `docs/implementation/STATUS.md`.
- Target requirements/architecture: `docs/requirements/REQ-VREMOTE-001-remote-admin.md` and `docs/design/DSG-VREMOTE-001-remote-admin-architecture.md` (both DRAFT); `DSG-VREMOTE-002` is the platform-standardization target.
- Deployment sources: `deploy/DEPLOY.md` (CI/CD) and `deploy/PRODUCTION.md` (production boundary/smoke checklist). `docs/INSTALL.md` is the manual SSH fallback.
- `P1-STATUS.md`, `P1-implementation-status.md`, `P1-next-code.md` are historical/superseded snapshots; preserve, do not treat as current backlog.
- `docs/issue-148-hotfix-trigger.txt` is a workflow trigger artifact, not a product specification; preserve its lifecycle until the workflow owner retires it.
- Vendor dependencies and generated/runtime artifacts are not canonical product documentation.

## File-level inventory

| Current path | Semantic type | Owner/lifecycle | Canonical disposition |
|---|---|---|---|
| `PROJECT.md` | Project contract and scope | VRemote product owner / active | Preserve; align status claims to STATUS.md |
| `README.md` | Product overview and local stack | VRemote maintainers / active | Preserve; STATUS.md is implementation source |
| `agent-android/README.md` | Android build/update operations | Android agent owner / active | Align signing notes with standalone vs Production workflow |
| `api/vremote/README.md` | API contract index | Contract owner / locked v0.0.1 | Canonical index for machine contracts |
| `api/vremote/signing.md` | HMAC canonicalization/golden vectors | Contract/security owner / locked | Canonical signing rules |
| `changes/vremote-std-corelib-apiv1-envelope-20260923.md` | Historical change record | VRemote + Platform integration owners / historical | Preserve as change history; verify external cross-repo references with owners |
| `deploy/DEPLOY.md` | CI/CD production runbook | VRemote DevOps owner / active | Correct trigger, migration and signing statements |
| `deploy/PRODUCTION.md` | Production architecture/security checklist | VRemote DevOps/Security / active | Target/runtime checklist; not live-state evidence |
| `deploy/coturn/README.md` | TURN operations runbook | VRemote DevOps owner / active | Preserve; verify live TURN separately |
| `docs/INSTALL.md` | Manual SSH installation fallback | VRemote DevOps owner / fallback | Preserve; reconcile with CI/CD runbook when changed |
| `docs/PLATFORM-INTEGRATION-FEEDBACK.md` | Platform integration feedback/proposal | VRemote + Platform owners / historical proposal | Preserve; not a substitute for adopted core-lib contract |
| `docs/README.md` | Documentation index | VRemote maintainers / canonical | Link current path map and canonical status |
| `docs/USAGE.md` | Console/API/device lifecycle guide | VRemote maintainers / active | Compare endpoint details to routes and OpenAPI |
| `docs/design/DSG-VREMOTE-001-remote-admin-architecture.md` | Domain architecture | Product/architecture owner / DRAFT | Target architecture; not proof of implementation |
| `docs/design/DSG-VREMOTE-002-platform-standardization.md` | Platform-standardization design | Product/Platform owner / target | Target architecture; reconcile with STATUS.md |
| `docs/implementation/P1-STATUS.md` | Historical P1 status snapshot | VRemote maintainers / superseded | Preserve; STATUS.md replaces it |
| `docs/implementation/P1-implementation-status.md` | Historical P1 status snapshot | VRemote maintainers / superseded | Preserve; STATUS.md replaces it |
| `docs/implementation/P1-next-code.md` | Historical P1 implementation sequence | VRemote maintainers / superseded | Preserve as history; STATUS.md owns current backlog |
| `docs/implementation/RUNBOOK.md` | Internal operational runbook | VRemote DevOps owner / active | Reconcile with current deploy and auth configuration |
| `docs/implementation/STATUS.md` | Implementation/runtime evidence | VRemote maintainer + owner / canonical | Single current status source |
| `docs/inventory/documentation-path-map-2026-11-27.md` | Previous file-level inventory | VRemote docs owner / superseded | Preserve historical baseline; replaced by this map |
| `docs/issue-148-hotfix-trigger.txt` | One-shot workflow trigger artifact | Workflow owner / operational | Not canonical docs; do not edit as part of docs normalization |
| `docs/requirements/REQ-VREMOTE-001-remote-admin.md` | Product requirements | Product owner / DRAFT | Preserve stable REQ IDs; acceptance requires product owner |
 
## Semantic/content audit notes

- The previous path map recorded 16 artifacts at `7c81edb`; the current main tree contains 23 documentation-like artifacts. The 2026-11-27 map is historical, not current inventory.
- API contract v0.0.1 remains locked; enrollment/transfer routes are documented as domain additions outside that contract.
- Current STATUS.md supersedes the conflicting early P1 snapshots and records code vs runtime evidence separately.
- Deployment runbook statements about trigger mode, Mongo index migration and APK signing must match the workflow definitions; no deploy/config/workflow files were changed.
- The `changes/` record contains external cross-repository references; those external repositories were not accessed during this audit.
- No duplicate first-party Markdown blobs were established by the current inventory. Vendor copies and operational artifacts remain separate from canonical product docs.

## Link and acceptance state

- Docs index and current path map local references are being aligned in the docs-only PR.
- Full external URL reachability, all heading anchors, live Production state and owner/lifecycle confirmation remain pending.
- No code, tests, generated code, workflows, scripts, deployment/runtime configuration, secrets, certificates, binaries or data were changed.
- No files were moved or deleted.
