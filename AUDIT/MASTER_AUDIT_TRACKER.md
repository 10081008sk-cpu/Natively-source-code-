# Natively Independent Source Audit — Master Tracker

## Mission and safety boundary
Perform an evidence-based, independent audit of the Natively application in this repository. **Audit documentation only may be written to this repository. Never modify, delete, rename, reformat, or otherwise change application source, configuration, dependency manifests, assets, tests, build scripts, or workflows as part of this audit.** Do not create repair commits or apply fixes. Report recommendations only.

## Canonical baseline
- Repository: `10081008sk-cpu/Natively-source-code-`
- Branch: `source-audit-NativelyTrial-1`
- Baseline commit at tracker initialization: `d0d77a731fccea099deb88ac973c01ac2cfa437b`
- Source root: `natively-source/Natively Source Code/`
- Recursive Git tree at baseline: 3,390 entries (2,925 blobs, 465 trees); Git tree response was not truncated.
- Import report: `NATIVELY_IMPORT_REPORT.md` records 2,922 extracted and 337 skipped archive files. These are archive-import counts and do not equal the current tracked Git blob count; reconcile them.
- Initial audit status: **NOT COMPLETE — no defensible overall completion percentage established.**
- Last verified audit checkpoint: baseline inventory captured; source-level audit has not yet been re-established from file-by-file evidence in this tracker.

## Required operating protocol
1. At the start of every run, read this tracker, `FILE_AUDIT_MANIFEST.csv`, findings, architecture report, roadmap, and the current branch HEAD.
2. Confirm branch and HEAD. If HEAD differs from the baseline, inspect the diff and record whether changes are audit documentation only. Never silently audit a moving target.
3. Resume the first applicable `NOT_STARTED` or `IN_PROGRESS` manifest item. Batch work by cohesive subsystem; inspect actual source contents and relevant callers/callees/tests/configuration.
4. Mark a file `AUDITED` only after meaningful inspection. Record scope, evidence (path and line numbers or symbol names), related tests, and conclusions. `NOT_APPLICABLE` requires a reason. Use `BLOCKED` for unavailable, binary-only, oversized, or otherwise inaccessible evidence and explain how to resolve it.
5. Findings must distinguish verified defects from hypotheses, include severity, impact, exploitability/reproducibility, affected versions/paths, evidence, confidence, and remediation direction. Do not duplicate issues.
6. Update the manifest and relevant reports after each completed batch. Update this tracker with date, exact commit SHA, files/categories completed, findings added/changed, blockers, and the exact next checkpoint.
7. Never infer completion from file names, grep hits, summaries, imported reports, or previous AI estimates. Cross-file behavior must be traced.
8. Never claim 100% until every in-scope manifest item and every required audit category is closed or explicitly justified as not applicable, all findings are reconciled, and final validation limitations are disclosed.
9. If the run cannot continue due to tool, rate, context, or time limits, persist the exact checkpoint and stop honestly. A scheduled run is a bounded execution, not an always-running process.
10. Keep all changes confined to these five audit documents. If an existing audit document must be changed, preserve its history and update only the audit record.

## Audit coverage gates
- Repository/import integrity, tracked vs skipped files, submodules, generated artifacts, binary/model provenance.
- Electron main process, lifecycle, windows, IPC authorization, preload/context isolation, navigation, permissions, updater.
- Renderer React/UI state, routing, forms, overlay/launcher behavior, event lifecycles.
- Audio capture, device selection, system audio, buffering, concurrency, privacy, resource cleanup.
- STT providers, Sherpa-ONNX configuration, language detection/override, reconnect/error handling, legacy Whisper removal requirement and all remnants.
- LLM providers, streaming, cancellation, retries, rate limits, secrets, custom endpoints, SSRF, prompt/data handling.
- RAG/knowledge base ingestion, parsing, embeddings, retrieval, file access, persistence.
- Database/storage, encryption, migrations, retention, deletion, backup/recovery.
- Premium/licensing/entitlements and trust boundaries.
- Security: path traversal, symlinks, arbitrary file access, SSRF, injection, XSS, IPC, secrets, supply chain, dependency risk, update integrity.
- Performance/resource use for the stated Windows 10 low-spec target; startup, CPU/RAM/disk, thread settings, blocking operations.
- Windows-only packaging/runtime compatibility, native modules, installer/updater, signing, model/resource inclusion.
- Tests, mocks, CI workflows, build/lint/typecheck, test coverage and reproducibility.
- Product requirements traceability and regression risk.

## Completion calculation
Use a weighted, auditable denominator, not intuition:
- File coverage: count of applicable manifest blobs marked AUDITED / total applicable blobs. Report binary/generated/documentation exclusions separately with reasons.
- Category coverage: required audit gates marked COMPLETE / total required gates.
- Finding verification: findings confirmed, rejected, or explicitly unresolved.
- Overall completion is the minimum of file coverage and category coverage, and may be reported only when the denominator and exclusions are published. A 100% result additionally requires all blockers resolved or formally scoped out and final review complete.

## Checkpoint log
### 2026-12-11 — Initialization
- Verified repository access and branch.
- Verified branch HEAD: `d0d77a731fccea099deb88ac973c01ac2cfa437b`.
- Captured full recursive Git tree: 2,925 blobs and 465 trees (3,390 entries; not truncated).
- Read import report header and sample inventory. It states 2,922 extracted and 337 skipped; reconciliation remains open.
- No source code was changed.
- Next checkpoint: reconcile import report vs Git tree; inspect existing workflow and project root/manifests; classify manifest exclusions; then begin Electron main/preload/IPC security trace.

## Current status
- Overall: NOT COMPLETE.
- Verified file-level audit coverage: 0% established in this new ledger (this means no file has yet been re-verified under this evidence protocol; it does not erase historical findings).
- Category gates: NOT STARTED.
- Next action: reconcile import inventory and inspect project manifests plus Electron security boundaries.
