# Final Repair Roadmap

## Status
NOT READY — audit is incomplete. This document is a placeholder for the consolidated, evidence-backed repair plan. Do not start source changes based on historical leads alone.

## Prioritization framework
1. Critical security/privacy defects.
2. High-severity security and core functional defects.
3. Data integrity, lifecycle, reliability, and release blockers.
4. Performance issues against the stated Windows low-spec target.
5. Medium/low severity defects and maintainability.
6. Optional improvements.

## Required format for each repair
- Finding ID and verified evidence.
- Affected paths and exact symbols.
- Root cause and trust/data-flow explanation.
- User impact and severity.
- Proposed minimal change and alternatives.
- Dependencies/order and regression risks.
- Tests required before/after.
- Acceptance criteria.
- Rollback strategy.
- Explicit confirmation that user authorizes the repair batch.

## Repair constraints
- No application source modifications during the audit.
- No broad refactors or feature removals without explicit approval.
- Preserve existing Natively features and product requirements.
- Repair in small, independently testable batches after audit closure.
- Run tests/build/security checks and document results.


## Candidate repair items (NOT AUTHORIZED; audit still open)
1. **STT-001 — Restore complete Sherpa model delivery.** Establish an artifact/LFS/checksum-verified download path for the 130,672,026-byte decoder and verify the installer contains all four required model files. Acceptance: clean install can initialize Sherpa offline without Web Speech fallback.
2. **STT-002 — Make fallback explicit and accurate.** Add a user-configured stop-vs-WebSpeech policy, visible consent/notification before switching, and effective-provider status. Acceptance: failure behavior matches user's explicit choice and UI never labels Web Speech as Sherpa.
3. **SEC-001 — Constrain image preview reads.** Replace arbitrary path API with approved screenshot identifiers or enforce canonical allowlisted paths, file type/size limits, symlink-safe checks and sender/frame validation. Acceptance: outside-root paths and symlink escapes are rejected; valid screenshots continue working.
4. **REQ-001 — Remove standalone Local Whisper only after dependency/call-site inventory.** Remove its separate provider, UI, model cache/workers/dependencies and packaging references while preserving Sherpa-ONNX Whisper architecture/models if that is the intended distinction.
5. **REQ-002 — Implement or formally scope Sherpa language override.** Acceptance: auto mode and explicit English/Hindi/Marathi modes are tested and reported accurately.
6. **OBS-001 — Confirm licensing policy.** Decide whether this source build is intentionally fully unlocked or must enforce entitlements; then audit all callers and any remote authority before proposing changes.

No repairs have been applied. Each item requires a final audit review and explicit repair authorization.


7. **STT-003 — Repair custom STT provider implementation.** Align provider unions, pass the configured endpoint, define a custom RestSTT transport/config and validate the endpoint/auth/response contract. Acceptance: custom STT can initialize and pass a real provider test without TypeError.
8. **STT-004 — Centralize explicit fallback policy.** Apply the same stop-vs-opt-in-fallback policy across all STT providers; never silently route selected offline/cloud provider to Google or Web Speech. Acceptance: user sees and consents to effective provider before audio transmission; status reflects actual provider.
9. **SEC-002 — Canonicalize image-analysis paths.** Resolve real paths and enforce canonical roots to prevent symlink escapes; respect provider data-scope policy.
10. **NET-001 / IPC-001 / WIN-001 — Complete threat-model review.** Do not apply blanket restrictions that break intentional local custom endpoints; define safe local-provider exceptions and validate the IPC/navigation trust boundary before proposing a minimal fix.

These are audit recommendations only; no source changes have been made.
