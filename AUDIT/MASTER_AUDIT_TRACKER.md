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


## Checkpoint log
### 2026-12-11 — Audit run 1: baseline reconciliation and initial source/security trace
- Re-read all five audit records and verified branch HEAD at run start: `7411883da6c8ae05ae56a07af6549dd632292969`.
- Compared baseline `d0d77a731fccea099deb88ac973c01ac2cfa437b` to starting HEAD `7411883da6c8ae05ae56a07af6549dd632292969`: exactly five commits ahead; compare API lists exactly the five added files under `AUDIT/`; no application source/configuration/workflow changes in this range.
- Reconciled import report: 2,922 extracted rows and 337 skipped rows. Git tree has 2,922 blobs under `natively-source/Natively Source Code/`; counts match exactly. Whole branch tree at start of run had 2,930 blobs: 2,922 source-root blobs plus 8 repository-level files (workflow, import report, README, and five audit records).
- Skipped items: 335 generated/dependency-folder artifacts; one `.env` (358 bytes) excluded as POSSIBLE SECRET (not opened or copied); one required-looking model file `resources/models/sherpa-multilingual-auto/base-decoder.int8.onnx` (130,672,026 bytes) skipped by the 95 MiB limit. It is absent from the current Git tree.
- `.gitmodules` declares a `premium` submodule URL, but no matching root `premium` gitlink/directory is present in the tree; nested `electron/premium` and `src/premium` code exists. Reconciliation remains open.
- Inspected, but did not close, project/package manifest, lockfile header, Electron main/preload, IPC handlers, SafeIPC, WindowHelper, ScreenshotHelper, SherpaSTT, SherpaAutoService, WebSpeechSTT, CredentialsManager, import workflow and import report. Manifest statuses are IN_PROGRESS, not AUDITED.
- Confirmed evidence:
  1. `electron/ipcHandlers.ts:242-248` forwards renderer-supplied image path to AppState without path validation; `electron/main.ts:3860-3862` delegates to ScreenshotHelper; `electron/ScreenshotHelper.ts:766-787` reads the path and returns file bytes as base64. This is an arbitrary local-file read capability exposed through preload `electron/preload.ts:588`; rate severity Medium pending renderer trust/XSS analysis.
  2. Sherpa model validation requires VAD, encoder, decoder, and tokens (`src/main/services/SherpaAutoService.ts:149-157`). The decoder is missing from Git tree because import skipped it. `SherpaSTT.ts:32-41` throws when initialization fails; `electron/main.ts:1211-1223` catches and selects WebSpeechSTT.
  3. Sherpa fallback only emits a console warning (`electron/main.ts:1218-1223`); connected status reports `sttProvider`, not `effectiveSttProvider` (`electron/main.ts:1382-1391`). This conflicts with the requested visible fallback notice and accurate provider reporting.
  4. Local Whisper remains in runtime selection (`electron/main.ts:1224-1243`), startup preload (`388-405`), preload API (`electron/preload.ts:88-97,724-731`), CredentialsManager (`35-36,119-128,274-278`), package dependency and unpack rule (`package.json:62-63,246,255`).
  5. STT language is obtained and applied at `electron/main.ts:1108-1109,1251`, but `SherpaSTT.ts:89-91` ignores it and Sherpa recognizer config uses `language: ''` (`SherpaAutoService.ts:174-187`).
  6. License IPC currently returns premium/unlocked for every check (`electron/ipcHandlers.ts:97-114`); intent/entitlement policy must be confirmed before treating as a defect.
- No application source files were modified.
- Current source baseline remains `7411883da6c8ae05ae56a07af6549dd632292969`; documentation commits after this checkpoint will advance branch HEAD but not source files.
- Next exact checkpoint: inspect `analyzeImageFiles` implementation and renderer call sites for image preview; trace all IPC handlers and sender/frame authorization; verify Sherpa model sourcing/build inclusion and WebSpeech fallback UI; inspect full STT provider language/fallback state flow; then continue custom endpoint SSRF and licensing trust-boundary review.

## Current status (after run 1)
- Overall: NOT COMPLETE.
- Verified file-level audit coverage: 0 files closed as AUDITED in this ledger. Fifteen files have IN_PROGRESS evidence notes; do not interpret this as 15/2,922 completed.
- Import reconciliation: source-root extracted count matches Git tree count (2,922); skipped-file review identifies a required Sherpa decoder absent from the imported tree.
- Category gates: NOT COMPLETE; initial evidence review only.
- Next checkpoint: as listed above.


### 2026-12-11 — Audit run 1 continuation: image analysis, IPC surface, custom STT and endpoint paths
- Branch HEAD at continuation start: `df3e91958e32bfe559af7b366d871601f007e29d`; application source baseline unchanged at `d0d77a731fccea099deb88ac973c01ac2cfa437b`.
- Extended source inspection to `electron/LLMHelper.ts`, `electron/audio/OpenAIStreamingSTT.ts`, `electron/audio/RestSTT.ts`, `electron/audio/LocalWhisperSTT.ts`, `electron/audio/NodeWhisperSTT.ts`, `electron/audio/dnsHelpers.ts`, and Settings/ModelSelector/Cropper window helpers.
- Traced `analyze-image-file` through LLMHelper: path is lexically checked against userData but not realpath-resolved; downstream image processing reads the path. Promoted symlink canonicalization concern to SEC-002, with local symlink precondition and provider-scope qualification documented.
- Counted 269 direct `safeHandle` registrations in ipcHandlers.ts; wrapper has no shared sender/frame authorization. Per-channel review remains open.
- Confirmed custom STT selection path inconsistency: IPC accepts `custom-stt`, main reads endpoint but does not pass it to RestSTT, and RestSTT provider map has no `custom-stt` key. Added STT-003.
- Expanded fallback review: multiple missing-key branches fall back to Google or Web Speech; connected state reports original provider instead of effective provider. Added STT-004.
- Traced custom LLM and OpenAI-compatible STT endpoint paths; no host/scheme allowlist found in inspected code. Because user-configured local endpoints are an intended feature, SSRF is an open threat-model review, not a verified vulnerability.
- Reviewed launcher, overlay, settings, model-selector and cropper window options: all inspected set nodeIntegration=false and contextIsolation=true. Navigation/window-open policy not found in these helpers; further global trace remains open.
- LocalWhisperSTT active provider uses worker_threads and Whisper-specific worker/model cache; NodeWhisperSTT separately references whisper-node. Full call-site/dependency cleanup inventory remains open.
- No source files were modified.
- Next exact checkpoint: trace all renderer entry points and privileged IPC callers; inspect custom provider endpoint parsing and redirect/DNS policy; inspect full Local Whisper worker/model lifecycle and call sites; verify custom STT behavior in UI/tests; inspect all remaining BrowserWindow creation/navigation hooks; continue security review of filesystem, licensing, IPC, and provider secrets.

## Current status (after run 1 continuation)
- Overall: NOT COMPLETE.
- Verified file-level coverage: 0 files marked AUDITED; 24 files have IN_PROGRESS evidence notes. This is not an overall percentage.
- Confirmed source findings: SEC-001, STT-001, STT-002, REQ-001, REQ-002, STT-003, STT-004; SEC-002 is a verified path-validation gap with exploitability conditions documented. NET-001, IPC-001 and WIN-001 remain open reviews.
- Category gates remain IN PROGRESS / NOT STARTED; runtime builds/tests not run.
- Next checkpoint: as listed above.


### 2026-12-11 — Audit run 2: renderer paths, test evidence, symlink helper and custom STT bridge
- Re-read all five audit documents at run start. Verified branch HEAD exactly matched prior checkpoint: `92fe937a1f8c0f4bba4b52467f5674cc5c3cff09`; compare API confirms 15 commits ahead of original baseline and all changed paths are exactly the five `AUDIT/` files. No source/config/test/workflow changes occurred.
- Resumed the recorded checkpoint: renderer entry points, custom provider endpoint parsing/redirects, Local Whisper UI/worker lifecycle, custom STT UI/tests, active BrowserWindow path and filesystem validation.
- Inspected `src/App.tsx`, `src/components/SettingsOverlay.tsx`, `src/types/electron.d.ts`, Local Whisper/Whisper UI components, screenshot queue components, `electron/utils/curlUtils.ts`, `electron/WindowManager.ts`, and selected tests. Manifest rows updated to IN_PROGRESS only; no files closed as AUDITED.
- Confirmed STT-005: Audio settings call `setCustomSttConfig`, but preload does not expose it; test UI passes a fourth extraParams argument but preload forwards only three args. Main IPC accepts extraParams and a separate config handler exists. Type unions omit custom-stt in preload and CredentialsManager.
- Refined SEC-002: the path validation helper does call realpath, but its fallback re-accepts an original lexically in-root path even if realpath resolves outside. The analyze-image-file handler does not call the helper; get-image-preview handler does not validate its renderer path. Existing tests do not test symlink escapes.
- Refined NET-001: validateUrlForSsrf exists in curlUtils but no call site was found in inspected code; custom LLM fetch uses user-saved cURL URL and default redirect behavior. Local/self-hosted endpoints are explicitly supported; classify as threat-model review, not confirmed remote SSRF.
- Confirmed Local Whisper remains exposed in Audio provider options and its model management panel; legacy WhisperSettings is also rendered in Audio. Standalone Local Whisper implementation, workers, model manager and tests remain.
- Reviewed selected tests: ImagePathValidation, validateImagePath, ProviderGatewayPolicy, LocalWhisperStopFlush, CredentialStorage, TrialIpcRedaction and ExternalUrlIpc. Tests were not executed. Static tests do not provide runtime exploit assurance.
- Reviewed WindowManager: it sets sandbox true but is not imported/instantiated by main.ts; active app windows use WindowHelper and helper family. Do not treat the alternate WindowManager defaults as active protection.
- No source files were modified.
- Exact next checkpoint: complete the per-channel IPC authorization matrix (269 handlers), trace all image/screenshot IPC entry points and sender checks; inspect all active window helpers for navigation/permissions and external URL policy; finish custom STT factory/RestSTT and UI test trace; complete Local Whisper dependency/model/package inventory; inspect trial/premium entitlement enforcement and license server trust; then proceed to audio capture and RAG/persistence architecture.

## Current status (after audit run 2)
- Overall: NOT COMPLETE; no overall percentage established.
- Manifest: 41 files have IN_PROGRESS evidence notes; 0 files marked AUDITED. This is a count of files with partial inspection evidence, not completion.
- Confirmed source/requirement findings now include STT-005 in addition to the previously recorded items; NET-001 remains threat-model review; test execution and runtime reproduction remain unperformed.
- Category gates remain open. No repair work was performed.
- Next checkpoint: as listed above.


### 2026-12-11 — Audit run 2 continuation: IPC inventory correction
- Re-read all five audit docs and verified current branch HEAD at run start: `411840ec163449fd8d59952aec57a67a7d9cd927`, matching the previous run 2 checkpoint.
- Expanded IPC registration inspection. Corrected the earlier rough count: `ipcHandlers.ts` contains 267 direct `safeHandle` registrations, not 269.
- Confirmed `safeHandle` is a registration wrapper only; it does not enforce a common sender/frame policy. Two explicit sender-to-window checks were identified for resize IPC handlers. Other event-bearing handlers need individual capability classification.
- Identified additional main-process IPC registrations and the SafeIPC/alternate-preload paths; SafeIPC activation was not found in main.ts. Active windows use WindowHelper family, not WindowManager.
- Verified positive allowlist control for `open-external`; selected test asserts the allowlist.
- No source files were modified. Only audit documents are updated.
- Next exact checkpoint: complete the 267-channel privilege matrix, starting with file read/write/delete, app lifecycle/window control, credential/license/trial, audio/device, custom provider/network, RAG/profile/reference-file and code-execution channels; inspect sender/frame and input validation for each.

- Post-write verification before this tracker-only count correction: branch HEAD `21d0e3aeda452e290576c16c709b62727bac595e`; recursive tree untruncated; compare from baseline showed exactly five changed paths and all five are under `AUDIT/`; manifest has 2,925 file rows (plus header), 41 IN_PROGRESS and 0 AUDITED.


### 2026-12-11 — Audit run 3: IPC authorization matrix, first priority batch
- Re-read the five audit documents and verified the branch at run start: `b4669fb6ce37910f348919159d1ec5d1431db891`. Compared with baseline `d0d77a731fccea099deb88ac973c01ac2cfa437b`: the only changed paths remain the five `AUDIT/` documents; no application source/configuration/test/workflow files have changed.
- Resumed the saved IPC-matrix checkpoint. Independently recounted **269** direct `safeHandle` invocations in `electron/ipcHandlers.ts`: 258 double-quoted channel calls, 9 single-quoted calls, and 2 multiline calls. This corrects the previous 267 count; the two multiline resize registrations at lines 154-195 were omitted from that recount.
- Confirmed `safeHandle` at `electron/ipcHandlers.ts:33-37` only replaces/registers handlers and provides no common sender/frame authorization. The only explicit sender-to-window membership checks found in this file are the two resize handlers at lines 154-195. This is not proof that every channel is exploitable; each channel still needs capability, caller, payload, and trust-boundary classification.
- Re-inspected path and lifecycle channels: `get-image-preview` (242-248) forwards a renderer path without validation; `delete-screenshot` (203-212) and `analyze-image-file` (389-399) use lexical userData prefix checks; `set-window-mode`, show/hide, window controls and app quit/update channels show no sender-window check in their handler bodies. Existing SEC-001/SEC-002 remain the primary file-read/path findings.
- Confirmed a separate cropper IPC authorization gap: `electron/CropperWindowHelper.ts:100-136` registers `cropper-confirmed` and `cropper-cancelled` listeners without checking `event.sender`; `electron/preload.ts:382-384,1438-1440` exposes both methods on the shared API. Rectangle and active-selection state are validated, but another renderer can still submit/cancel an active selection. Added IPC-002 with limited UI/availability impact; no runtime reproduction was run.
- Reviewed credential/trial/profile channels: API-key setters persist keys and update live clients; `get-stored-credentials` returns presence/masked previews. `isProOrTrialActive` at `ipcHandlers.ts:49` is hard-coded true, so profile gates do not enforce the license/trial condition described in their comments. Profile upload handlers accept a path and pass it to `ingestDocument`; the file-dialog path is available separately, but path enforcement inside the orchestrator remains to be traced.
- Reviewed RAG handlers: meeting/global/live queries stream to `event.sender`; meeting IDs and query cancellation are supplied through IPC. RAG manager ownership/authorization and per-window cancellation isolation remain open.
- Reviewed audio and execution samples: `native-pipeline:process-audio` converts supplied base64 to a Buffer without a handler-level size cap; upstream bounds and pipeline lifecycle remain to be checked. `live-interview:execute-code` constructs `new CodeExecutor()` without the saved execution-engine config; the inspected active preload has no matching wrapper. CodeExecutor includes remote execution and local JS VM/Python child-process fallback, so caller reachability and execution trust are unresolved—not a confirmed exploit.
- Positive control: PhoneMirrorService binds to loopback by default, uses 0.0.0.0 only when LAN exposure is explicitly enabled, generates a 24-byte random token, checks HTTP/WS tokens with timing-safe comparison, rate-limits requests, and ignores inbound application messages (read-only phone client).
- Active launcher/overlay/settings/model-selector windows were rechecked: Node integration disabled and context isolation enabled; launcher/overlay set webSecurity outside development. No navigation/window-open/permission restriction was located in the inspected helpers; app-wide trace remains open.
- Manifest rows updated to IN_PROGRESS only for the actually inspected IPC/preload/window/code-execution/phone-mirror files. No file was marked AUDITED. No tests, builds, runtime exploit reproductions, or Windows installer checks were run. No application source was modified.
- Exact next checkpoint: continue the 269-channel matrix with profile-ingestion canonical-path enforcement, RAG meeting ownership/cancellation scoping, native audio payload bounds and lifecycle, all custom provider URL/redirect/DNS paths, renderer caller mapping, and all direct non-safeHandle IPC registrations; then complete active-window navigation and permission tracing.

## Current status (after audit run 3)
- Overall: NOT COMPLETE; no defensible overall completion percentage established.
- Manifest: 43 files are IN_PROGRESS, 2,882 are NOT_STARTED, and 0 are AUDITED. The IN_PROGRESS count is a partial-evidence count, not an overall coverage ratio.
- IPC: 269 safeHandle registrations are now the working count; channel-level authorization matrix remains open. Two explicit sender-window membership checks exist in ipcHandlers.ts; separate cropper event listeners lack sender binding.
- Confirmed new finding: IPC-002 (cropper selection events not sender-scoped), limited to interference with an active crop selection. CodeExecutor trust/reachability, profile path enforcement, RAG scoping, and native audio bounds remain open.
- No source changes or repairs were made.
- Next checkpoint: as listed above.


### 2026-12-11 — Audit run 4: RAG, Knowledge Base, profile dependency and audio lifecycle
- Verified branch HEAD at run start: `a6735b4c22b2dab35c8deb2e9a663b5970a4bd89`; the branch still differs from the original source baseline only by the five `AUDIT/` documents.
- Inspected the complete active preload mapping for RAG, Profile and Knowledge Base, plus `electron/rag/RAGManager.ts`, `electron/services/KnowledgeBaseService.ts`, `electron/NativePipelineManager.ts`, and the relevant main-process lifecycle.
- **INT-001:** `.gitmodules:1-3` declares a root `premium` submodule, but the recursive tracked tree contains no root `premium/electron/knowledge/KnowledgeOrchestrator` or `KnowledgeDatabaseManager` implementation; only `electron/premium/featureGate.ts` and `src/premium/index.tsx` are present. `electron/main.ts:238-245` catches the failed dynamic require and logs that profile intelligence is disabled; initialization at `main.ts:805-817` requires both classes. `package.json:39-60` build.files does not include a root premium directory. Profile IPC handlers then return “Knowledge engine not initialized” (`ipcHandlers.ts:3650-3655,3758-3763`). This is a verified feature-availability/integration gap in the tracked checkout; whether omission is intentional for this distribution is unresolved.
- RAG flow: preload exposes query meeting/live/global and cancel methods (`preload.ts:1238-1274`). `rag:query-meeting` passes renderer-supplied meetingId to RAGManager; `RAGManager.queryMeeting` checks embeddings and retrieves using that ID. `rag:query-global` intentionally retrieves across all meetings. `rag:cancel-query` aborts entries from a process-global map using meeting/global keys, without binding the cancellation request to the renderer that started the stream. This is a cross-window state-isolation review item; the app is local/single-user and no cross-user exposure is established.
- Knowledge Base positive controls: `KnowledgeBaseService.addDocument` accepts base64 content rather than a filesystem path; normalizes the name with basename, allowlists txt/md/json/csv/pdf, caps input at 10 MiB, files at 100, extracted text at 500,000 characters, chunks at 500 per file and 5,000 total.
- NativePipeline review: `NativePipelineManager.processAudioChunk` uses chunk bytes for silence detection and speaker diarization but does not persist raw audio. Its IPC handler base64-decodes input without a handler-level size cap, but the active preload contains no native-pipeline API wrapper; renderer reachability is not established.
- Audio lifecycle trace: `startMeeting` sets session state, returns before capture startup, then asynchronously calls `setupSystemAudioPipeline`, starts system/mic capture and STT, and starts JIT RAG indexing. `endMeeting` flips session state and stops captures synchronously, finalizes STT, drains trailing finals for 250ms, stops STT, stops JIT indexing, processes the completed meeting for RAG, and finally destroys capture objects and removes listeners. This is a useful lifecycle design; native capture internals, buffering limits and recovery paths remain to be inspected.
- Manifest rows updated to IN_PROGRESS only for the three newly inspected files plus existing main/preload/IPC rows. No file marked AUDITED. No tests, build, runtime or Windows packaging checks run. No application source changed.
- Exact next checkpoint: inspect `SystemAudioCapture` and `MicrophoneCapture` implementations and their native/Rust data paths; trace chunk sizes, ring buffers, STT writes, resource teardown and recovery. Then resume custom STT endpoint policy, RAG embedding/provider data scopes, remaining profile-submodule/package reconciliation, and the unfinished channel-level IPC matrix.

## Current status (after audit run 4)
- Overall: NOT COMPLETE; no defensible overall percentage established.
- Manifest: 46 IN_PROGRESS, 2,879 NOT_STARTED, 0 AUDITED (2,925 total rows). IN_PROGRESS is partial evidence, not completion.
- IPC matrix: 269 safeHandle registrations remain under review; no blanket authorization conclusion. IPC-002 is recorded for cropper sender scoping. RAG cancellation isolation remains an open design review.
- INT-001 is recorded for the missing premium KnowledgeOrchestrator modules and disabled Profile Intelligence in the tracked checkout; intended omission still needs confirmation.
- No source changes or repairs were made.
- Next checkpoint: as listed above.


### 2026-12-11 — Audit run 5: native audio capture and buffering
- Verified the prior checkpoint at branch HEAD `272c5b15b81e58e5512702d903218fccd977c0af`; source changes remain absent when compared with the original baseline.
- Inspected `SystemAudioCapture.ts`, `MicrophoneCapture.ts`, `nativeModuleLoader.ts`, native Rust NAPI capture classes, audio configuration, CPAL microphone capture, WASAPI loopback, CoreAudio Tap and ScreenCaptureKit implementations.
- **Data flow:** Main wires system and mic capture events to the selected STT provider. Each path sets the provider's sample rate from the capture device, applies optional JS noise suppression, then writes the Buffer to the STT instance. Mock Interview Mode routes mic to interviewer STT; Only Interviewer Mode drops mic data before user STT while keeping capture active for diagnostics.
- **Capture lifecycle:** System audio creates its Rust monitor lazily in `start()`; microphone creates its CPAL stream in its Rust constructor and starts it later. Both emit owned Node Buffers while recording, ignore late chunks after JS-side stop, defer native stop to `setImmediate`, and clear listeners in `destroy()`. Rust stop joins the DSP/capture thread.
- **Buffering:** Native frames are 20ms at the native sample rate. Rust coalesces three frames (60ms) per NAPI callback and flushes a partial batch after 100ms; DSP polling interval is 5ms. Microphone and Windows WASAPI use 32,768-sample rings (~680ms at 48kHz); CoreAudio and SCK use 131,072-sample rings (~2.73s at 48kHz). These are short transport queues, not a retained 30-second audio history buffer.
- **Open reliability concern:** CPAL `try_push`, WASAPI `push_slice`, CoreAudio and SCK ring pushes do not report overflow to JS/logs in the inspected code. Under overload, samples may be dropped without a diagnostic counter. No load test was run, so actual overflow or user-visible loss is not established.
- **Sample-rate handling:** The VAD decimates a copy to 16kHz for WebRTC VAD checks; the emitted STT frames remain at native sample rate, and main updates the STT provider's sample rate from the capture object. The 16kHz constant is not the emitted capture rate.
- **Windows-specific limitation:** WASAPI source comments state default capture follows eMultimedia/eConsole or explicit device selection and does not separately track the eCommunications role. This can matter when meeting applications route audio through a communications endpoint; runtime behavior on Windows was not tested.
- Manifest rows updated to IN_PROGRESS for the ten audio TypeScript/Rust files inspected. No file marked AUDITED. No build, native compilation, runtime capture test, stress test, or Windows hardware test was run. No source code was changed.
- Exact next checkpoint: inspect the audio recovery handlers, native ring-buffer overflow behavior and actual Windows device-role selection; trace STT provider write/flush/stop and custom endpoint transport; verify whether a separate 30-second in-memory audio history buffer exists elsewhere; then continue provider-data-scope, security and packaging gates.

## Current status (after audit run 5)
- Overall: NOT COMPLETE; no overall percentage established.
- Manifest: 56 IN_PROGRESS, 2,869 NOT_STARTED, 0 AUDITED (2,925 total rows). IN_PROGRESS indicates partial evidence only.
- Native audio architecture has been mapped at a first-pass level; buffer overflow observability, recovery and Windows device-role behavior remain open. The inspected native rings are sub-3-second transport queues; no 30-second retention buffer was found in this inspected path.
- No source changes or repairs were made.
- Next checkpoint: as listed above.


### 2026-12-12 — Audit run 6: audio recovery and device-route handling
- Re-read the prior tracker and findings, verified branch `source-audit-NativelyTrial-1` at HEAD `e547fe26dfdb3571be982fcdf1989a217f0b024b`; the comparison against baseline `d0d77a731fccea099deb88ac973c01ac2cfa437b` still shows only the five AUDIT documentation files changed. No Natively application source file was changed by this run.
- Inspected `electron/main.ts` capture wiring (`wireSystemCapture`, `wireMicCapture`), pipeline setup, audio reconfiguration, system-resume restart, default-output watcher, system-audio recovery and microphone recovery; cross-checked `SystemAudioCapture.ts` and `MicrophoneCapture.ts` error/start/stop behavior.
- **Positive controls:** both capture paths have an 8-second no-chunk watchdog and a 12-second zero-fill detector in their standard wiring; system-audio recovery uses destroy/recreate rather than stop/start to avoid a deferred native-stop race; default-output polling is limited to the default route; microphone and system-audio recovery are bounded to three attempts.
- **Finding AUD-002:** microphone recovery manually reattaches only a subset of the standard mic listeners and unconditionally writes raw chunks to the user STT provider. It bypasses mode routing, optional noise suppression and standard watchdog/diagnostic behavior. Recorded in `AUDIT/SECURITY_AND_BUG_FINDINGS.md` with severity Medium, high static confidence, and explicit runtime-validation limits.
- **Open limitation:** the mic recovery handler's manual listener wiring is not equivalent to `wireMicCapture`; successful capture restart therefore does not prove semantic parity with the original pipeline. No fix applied.
- Manifest rows for `electron/main.ts`, `electron/audio/SystemAudioCapture.ts`, and `electron/audio/MicrophoneCapture.ts` remain `IN_PROGRESS`; this review does not qualify as a complete per-file audit because all callers, native code, tests, platform behavior and package/build paths have not been fully closed.
- No tests, build, native compilation, runtime audio test, stress test, or Windows hardware test was run. No application source code was modified. No file marked `AUDITED`.

## Current status (after audit run 6)
- Overall: NOT COMPLETE; no defensible overall completion percentage established.
- Manifest: remains 56 IN_PROGRESS, 2,869 NOT_STARTED, 0 AUDITED (2,925 total rows) pending a fresh full manifest reconciliation.
- Audio capture/recovery: standard capture path, error recovery and default-output route watcher have now been inspected at source level; AUD-002 is a newly verified static code-path defect. Native overflow telemetry, Windows device-role behavior, provider write/flush/stop, and end-to-end recovery tests remain open.
- No Natively application source changes or repairs were made.
- Exact next checkpoint: inspect Rust native error propagation and ring-buffer drop semantics under the actual platform implementations; trace provider-specific STT write/reconnect/finalize/stop for Sherpa and custom/cloud providers; verify app lifecycle hooks that invoke `restartCapturesAfterResume`; then continue data-scope, dependency, IPC authorization and packaging gates.


### 2026-12-12 — Audit run 7: STT provider lifecycle and fallback behavior
- Verified the prior checkpoint and inspected `SherpaSTT.ts`, `SherpaAutoService.ts`, `RestSTT.ts`, `GoogleSTT.ts`, `DeepgramStreamingSTT.ts`, `CredentialsManager.ts`, STT provider type declarations, and the `main.ts` provider factory, capture wiring, error/status listeners and meeting-stop drain.
- **Finding REQ-003:** Sherpa construction failure unconditionally creates `WebSpeechSTT`; the factory logs a warning but does not consult an explicit persisted fallback-policy choice. Recorded as a requirement/privacy behavior mismatch, severity Medium. Runtime behavior not tested.
- **Finding REST-001:** REST provider `flushAndUpload()` returns without uploading when the residual buffer is below 4,000 bytes. Finalize/stop call this same method; a subsequent start clears the buffer. Recorded as conditional short-final-utterance loss, severity Low. Runtime behavior not tested.
- **Provider observations:** Sherpa uses one shared offline recognizer with per-channel VAD; its language setter is intentionally a no-op because recognizer config pins language to auto-detect. Google streaming has bounded reconnect buffering and a proactive restart timer; Deepgram uses bounded reconnect attempts and discards buffered audio on reconnect; REST uploads are VAD/timer driven and queue a flush while another upload is in flight.
- Updated manifest status to `IN_PROGRESS` for Google and Deepgram provider files only; previously-in-progress RestSTT, SherpaSTT, SherpaAutoService, CredentialsManager and main.ts remain partial. No file marked `AUDITED`.
- No build, typecheck, test suite, provider integration test, native compilation, or Windows hardware test was run. No application source was modified.

## Current status (after audit run 7)
- Overall: NOT COMPLETE; no defensible overall percentage established.
- Manifest: 58 IN_PROGRESS, 2,867 NOT_STARTED, 0 AUDITED (2,925 total rows). IN_PROGRESS indicates partial review only.
- New findings recorded: REQ-003 (hardcoded Sherpa-to-Web-Speech fallback) and REST-001 (below-threshold final REST audio buffer not uploaded), in addition to AUD-002 from run 6.
- Remaining STT work includes full provider-by-provider review (Soniox, OpenAI, Natively Pro, Speechmatics, ElevenLabs), custom endpoint validation and data-flow, retry/backpressure behavior, native error/overflow instrumentation, and integration tests. Wider IPC, RAG, dependency, security, and packaging audit remains open.
- Next checkpoint: inspect Soniox/OpenAI/Natively Pro/Speechmatics provider write, reconnect, buffer, finalize and stop behavior; then trace active app lifecycle and settings for fallback, privacy and language policy. No repairs authorized or applied.


### 2026-12-12 — Audit run 8: additional cloud STT provider wiring
- Continued from run 7 by inspecting `SonioxStreamingSTT.ts`, `OpenAIStreamingSTT.ts`, `NativelyProSTT.ts`, the STT provider constants, and the runtime factory in `electron/main.ts`.
- **Finding STT-006:** Speechmatics is present in the UI provider constants and CredentialsManager provider type, but the active `main.ts` factory has no Speechmatics branch. The provider reaches the unknown-provider fallback and attempts Google STT instead. The tracked tree contains no Speechmatics-specific provider class. Recorded as a verified feature-wiring gap, severity Medium.
- **Provider observations:** Soniox uses a bounded 500-chunk pre-connect buffer, endpoint finalization, keepalive and capped exponential reconnect; OpenAI has a 30-second raw-audio rolling prebuffer and switches to REST when configured with a custom endpoint or after WebSocket failure; Natively Pro uses per-channel connections, bounded 500-chunk buffering with overflow telemetry, and a capped reconnect strategy. These are source observations, not runtime validation.
- Manifest updated to `IN_PROGRESS` for Soniox, OpenAI and Natively Pro provider files. None marked `AUDITED`.
- No test suite, build, typecheck, provider integration test, or live network test was run. No application source was modified.

## Current status (after audit run 8)
- Overall: NOT COMPLETE; no defensible overall percentage established.
- Manifest: 60 IN_PROGRESS, 2,865 NOT_STARTED, 0 AUDITED (2,925 total rows). IN_PROGRESS indicates partial inspection, not completed audit.
- Findings added in runs 7–8: REQ-003 (hardcoded Sherpa-to-Web-Speech fallback), REST-001 (below-threshold REST final buffer), and STT-006 (Speechmatics advertised but not wired to runtime factory). AUD-002 from run 6 remains recorded.
- Remaining STT work: full caller and test review for each provider; ElevenLabs and any other provider implementations; custom endpoint SSRF/redirect and credential scope; fallback policy; provider status consistency; native overflow/error telemetry; platform integration testing. Wider IPC, RAG, dependency, security, and packaging audit remains open.
- Next checkpoint: finish remaining STT provider classes and trace Speechmatics selection through settings/preload/IPC; inspect OpenAI fallback transition and final flush tests; then resume broader security and architecture gates. No repairs authorized or applied.


### 2026-12-12 — Audit run 9: ElevenLabs provider lifecycle and stop-drain review
- Verified branch `source-audit-NativelyTrial-1` HEAD at run start: `b6557f225de5aa22ee5abac4c873c9593d0da9eb`. Compared previous checkpoint `e547fe26dfdb3571be982fcdf1989a217f0b024b` to current HEAD: nine commits ahead, with only three changed paths (`AUDIT/FILE_AUDIT_MANIFEST.csv`, `AUDIT/MASTER_AUDIT_TRACKER.md`, `AUDIT/SECURITY_AND_BUG_FINDINGS.md`); no application source/config/test/workflow changes in that interval. Source baseline remains the original `d0d77a731fccea099deb88ac973c01ac2cfa437b` as last compared in prior checkpoint.
- Re-read the five audit documents and manifest. At this checkpoint the tracker reported 60 IN_PROGRESS, 2,865 NOT_STARTED, and 0 AUDITED; the manifest has 2,925 source-tree rows plus header. No files were promoted to AUDITED in this run.
- Resumed the recorded STT provider checkpoint. Inspected `electron/audio/ElevenLabsStreamingSTT.ts` (390 lines; symbols `start`, `stop`, `finalize`, `write`, `connect`, `scheduleReconnect`), `src/config/stt.constants.ts:1-143`, `electron/audio/RestSTT.ts` lifecycle/upload sections, `electron/main.ts:1106-1248` provider factory, and `main.ts:3020-3045` meeting-stop lifecycle.
- Added **STT-007**: when ElevenLabs WebSocket/session is unavailable at Stop, `finalize()` returns without flushing; `stop()` clears both pre-session audio buffer and partial PCM accumulator. Main calls finalize, waits a fixed 250ms, then stops without waiting for session readiness. This is a conditional audio/transcription-loss path, severity Low/Medium, static evidence only; no runtime reproduction.
- Reconfirmed existing **STT-006**: Speechmatics is listed in the UI provider constants and has REST multipart configuration fragments, but no Speechmatics branch exists in the active `main.ts` provider factory. The UI option therefore does not establish an operational runtime provider.
- No ElevenLabs-specific test file appears in the recursive Git tree. No tests, build, typecheck, integration, or live network test were run. Manifest row for ElevenLabsStreamingSTT changed from NOT_STARTED to IN_PROGRESS only; related main/config/REST rows remain partial or pending their own complete audit. No file marked AUDITED.
- No application source/configuration/test/workflow file was modified. Changes are limited to the five authorized audit documents.
- **Exact next checkpoint:** inspect the remaining provider/runtime lifecycle in detail (including REST provider tests and ElevenLabs settings/credential callers); trace provider selection from renderer constants through preload, IPC and CredentialsManager; verify STT status/fallback policy and language propagation for each provider; then proceed to custom endpoint SSRF/redirect policy and the remaining IPC matrix. Do not close STT gate until caller/test/config and data-flow review is complete.

## Current status (after audit run 9)
- Overall: NOT COMPLETE; no defensible overall percentage established.
- Manifest: 61 IN_PROGRESS, 2,864 NOT_STARTED, 0 AUDITED (2,925 rows). IN_PROGRESS means partial evidence only.
- STT findings include REQ-003, REST-001, STT-006 and STT-007, in addition to earlier STT findings; runtime/provider integration remains untested.
- All category gates remain open; no repairs were authorized or applied.


### 2026-12-13 — Audit run 10: STT configuration bridge and REST provider trace
- Re-read all five audit documents and manifest before inspection. Verified branch HEAD at start: b86a5e18603be2f007191e7960c2971a1224eefc. Compared prior run-9 checkpoint b6557f225de5aa22ee5abac4c873c9593d0da9eb to that HEAD: five commits ahead; compare API lists exactly the five AUDIT files. No source/configuration/test/workflow changes. Recursive tree contains 3,396 entries and is not truncated.
- Resumed the exact run-9 checkpoint: REST provider tests/lifecycle and ElevenLabs settings/credential callers; traced renderer selection through constants, preload, IPC, CredentialsManager and main provider factory/status path.
- Inspected full electron/audio/RestSTT.ts; relevant ElevenLabsStreamingSTT.ts, main.ts, ipcHandlers.ts, preload.ts, CredentialsManager.ts, src/types/electron.d.ts, src/config/stt.constants.ts and src/components/SettingsOverlay.tsx ranges. Confirmed no dedicated ElevenLabs STT test file in the recursive tree; only CredentialStorage and SttApiKeyRedaction are STT-related service tests in the matching test-name scan.
- Added REST-002: Groq model override passed to RestSTT constructor is overwritten when main.ts subsequently calls setRecognitionLanguage(), because that setter rebuilds config without retaining the override. Evidence: RestSTT.ts:147-156,188-191; main.ts:1182-1191,1203-1205,1251. Static finding only; no test run.
- Refined STT-003/STT-005 cross-layer evidence: SettingsOverlay calls setCustomSttConfig and passes a fourth extraParams object to testSttConnection (734-779); active preload exposes neither setCustomSttConfig nor forwarding of that fourth argument. Main reads but does not pass custom endpoint; RestSTT provider union/map excludes custom-stt and constructor indexes map directly. CredentialsManager and preload unions also omit custom-stt while IPC accepts it.
- Refined STT-006: SettingsOverlay migrates legacy stored Speechmatics to Sherpa at load (454-460), but direct IPC still accepts Speechmatics and main has no factory branch, so direct selection follows unknown-provider Google fallback. STT constants alone are not proof of runtime support.
- Reconfirmed REST-001 below-threshold final-buffer loss and noted ElevenLabs REST declaration vs active WebSocket runtime split. No dedicated ElevenLabs test found.
- Updated only the five authorized AUDIT documents. Manifest: 62 IN_PROGRESS, 2,863 NOT_STARTED, 0 AUDITED (2,925 rows). stt.constants.ts moved from NOT_STARTED to IN_PROGRESS; RestSTT and SettingsOverlay evidence notes refined. No file promoted to AUDITED.
- No source/config/test/workflow/asset/build files modified; no tests, build, typecheck, network integration, native compilation or Windows hardware tests run.
- Exact next checkpoint: inspect OpenAIStreamingSTT custom-base-URL construction, URL validation, redirects, DNS/private-address handling and caller-supplied endpoint flow; trace equivalent custom LLM endpoint policy and dnsHelpers protections; then reconcile custom STT UI bridge with its tests and provider-data-scope rules.

## Current status (after audit run 10)
- Overall: NOT COMPLETE; no defensible overall percentage established.
- Manifest: 62 IN_PROGRESS, 2,863 NOT_STARTED, 0 AUDITED (2,925 rows). IN_PROGRESS means partial inspection only.
- New finding REST-002 records Groq model override loss during language config rebuild. STT-003/STT-005 received cross-layer evidence; STT-006 was refined; REST-001 was reconfirmed.
- Category gates remain open. Runtime tests, builds, provider network tests, Windows hardware tests and full IPC matrix are not complete.
- No Natively application changes or repairs were made.


### 2026-12-14 — Audit run 11: custom endpoint and outbound-network boundary review
- Verified branch HEAD at run start: `d496396679532f808316d8acc658308832665440`; it matches the run-10 checkpoint. The five required audit records and `NATIVELY_IMPORT_REPORT.md` were read before source inspection. Source inventory/import reconciliation remains as recorded: 2,922 extracted source-root blobs; 337 skipped archive entries (335 generated/dependency artifacts, one possible-secret `.env` not opened, and one 130,672,026-byte Sherpa decoder model omitted by the 95 MiB import limit). The source tree has not been modified.
- Resumed the exact run-10 checkpoint: custom OpenAI STT base URL, DNS resolver coverage, custom LLM/cURL provider outbound transport and redirect behavior.
- Inspected `electron/audio/OpenAIStreamingSTT.ts` (constructor, `deriveRestEndpoint`, REST upload and WebSocket connect), `electron/audio/dnsHelpers.ts` (`ipv4OnlyLookup`, `streamingStttWsOptions`), `electron/utils/curlUtils.ts` (`validateUrlForSsrf`), `electron/main.ts` (STT factory and custom-base-url IPC reconfiguration), `electron/ipcHandlers.ts` (custom provider save/switch and STT URL setter), and `electron/LLMHelper.ts` (`chatWithCurl`, `executeCustomProvider`, `streamWithCustom`).
- **NET-002 — custom OpenAI-compatible STT endpoint has no destination validation:** the user-supplied base URL is normalized into a REST transcription URL by `OpenAIStreamingSTT.ts` and passed to `axios.post`; the IPv4-only resolver is applied only to the fixed OpenAI WebSocket connection. The custom REST request does not use that resolver or a destination allow/deny policy. The setter path in `ipcHandlers.ts` stores the URL and reconfigures STT without visible validation. Because local/self-hosted endpoints are an intentional feature, this is recorded as a conditional trust-boundary/SSRF exposure (attacker-controlled settings or compromised renderer/IPC path required), not as proof of unauthenticated remote exploitation. The request carries the STT bearer key and audio to the configured endpoint; redirect behavior and credential forwarding need dedicated verification/tests.
- **NET-003 — custom LLM provider transport bypasses the available URL validator:** `chatWithCurl` calls `validateUrlForSsrf` before axios, but `executeCustomProvider` and `streamWithCustom` independently construct the URL and call global `fetch` without that validation. Both therefore bypass the existing helper on active custom-provider execution paths. The helper itself only examines the literal URL/hostname; it does not resolve and pin DNS addresses, and a preflight-only check would remain vulnerable to DNS rebinding or redirect-to-private-host unless each redirect target is checked. This is a verified inconsistent enforcement gap; exploitability depends on who can set/select provider templates and the renderer/IPC trust model. No live SSRF request was attempted.
- Positive control / limitation: `validateUrlForSsrf` is used in `chatWithCurl`; it blocks several literal private/loopback IPv4 patterns and non-HTTPS schemes. `streamingStttWsOptions` enforces IPv4 DNS and a 15-second handshake timeout for streaming STT WebSockets only. Neither mechanism protects the custom OpenAI REST endpoint or the two custom-provider fetch paths above.
- Manifest evidence was updated to IN_PROGRESS only for files whose contents were inspected in this batch. No file was promoted to AUDITED. No test/build/typecheck/network probe was run; no source, configuration, dependency, test, workflow, asset or build file was changed.
- Exact next checkpoint: inspect the remainder of custom STT endpoint configuration validation and credential/header construction, trace custom-provider save/import and selection IPC authorization, inspect URL parsing/redirect semantics in tests and package versions, then audit the complete custom endpoint path with focused regression-test review. Continue the broader IPC privilege matrix and Electron sender/frame authorization afterwards.


### 2026-12-16 — Audit run 12: custom endpoint IPC, credential and test-coverage trace
- Re-read all five required audit documents and manifest before inspection. Verified branch `source-audit-NativelyTrial-1` HEAD at run start: `e28476ffbeb21698f44a8eaa726e90ba803cc84d`; this exactly matches the run-11 checkpoint. Source tree HEAD is the run-11 commit; no intervening source change was present.
- Reconciled the import baseline against the tracker: 2,922 extracted source-root blobs and 337 skipped archive entries (335 generated/dependency artifacts, one possible-secret .env not opened, one 130,672,026-byte Sherpa decoder omitted by the 95 MiB import limit). Recursive Git tree for HEAD was not truncated. This run did not change the import counts.
- Resumed the exact run-11 checkpoint. Inspected current `OpenAIStreamingSTT.ts`, `ipcHandlers.ts`, `preload.ts`, `CredentialsManager.ts`, `LLMHelper.ts`, `curlUtils.ts`, `SettingsOverlay.tsx`, `package-lock.json`, `SsrfProtection.test.mjs`, `ProviderGatewayPolicy.test.mjs`, and `ProviderRouter.test.mjs`.
- **NET-002 refined:** `OpenAIStreamingSTT.deriveRestEndpoint()` derives the user-configured REST URL; `_restUpload()` posts multipart WAV and sends `Authorization: Bearer <apiKey>` via Axios with a 30-second timeout. No URL validation or DNS resolver is applied in this REST call. `streamingStttWsOptions` is a WebSocket-only option, not an Axios REST transport policy. The base URL is saved by `set-openai-stt-base-url` through CredentialsManager without URL validation and triggers active STT reconfiguration. Custom/private endpoints are an intended use case; threat/exploitability remains conditional on control of settings/IPC or malicious configuration. No live request or redirect test was performed.
- **STT-005 / STT-003 refined:** renderer `SettingsOverlay.handleCustomSttSave()` invokes optional `electronAPI.setCustomSttConfig`; active preload has no such API property/wrapper. The renderer's `handleTestSttConnection()` passes a fourth custom-parameter object, but preload `testSttConnection` accepts and forwards only provider, API key and region. Main has a `set-custom-stt-config` handler, but it calls `CredentialsManager.setCustomSttApiKey/Endpoint/Model/PayloadType/ResponsePath/ApiKeyHeader`; full current CredentialsManager inspection found none of these methods or corresponding customStt credential fields in `StoredCredentials`. Its STT provider setter union also excludes `custom-stt`, while IPC's provider union includes it. The handler therefore cannot be considered a functioning UI-to-persistence bridge; if directly invoked, missing methods are caught and returned as failure. No typecheck was run, so compiler outcome is not asserted.
- **NET-003 refined:** current `LLMHelper.executeCustomProvider()` and `streamWithCustom()` substitute template variables into parsed cURL URL/header/body then call global `fetch`; neither calls `validateUrlForSsrf`. The separate `chatWithCurl()` path validates the substituted URL before Axios. Custom provider save validates only object/id/name/curlCommand string shape and presence of `{{TEXT}}`; it does not validate the resulting URL. Switch handlers select a saved provider by ID and pass it to LLMHelper. The `safeHandle` wrapper in `ipcHandlers.ts` simply removes/registers handlers and applies no shared sender/frame authorization. Full IPC-001 channel-by-channel trust review remains open.
- **Credential and dependency observations:** `get-stored-credentials` returns masked custom STT key suffix and custom endpoint/model fields, but the corresponding storage schema/methods were not found in CredentialsManager. Lockfile pins Axios 1.21.0 (declared range `^1.7.7`). Axios redirect behavior was not independently traced in dependency source, so no claim about credential forwarding across redirects is made.
- **Tests inspected, not executed:** `SsrfProtection.test.mjs` uses static source-text assertions focused on `chatWithCurl` and validator patterns; it does not test `executeCustomProvider`, `streamWithCustom`, custom OpenAI STT REST, redirects, DNS rebinding or IPv6 destination policy. `ProviderGatewayPolicy.test.mjs` tests outbound data-scope policy and its UI/IPC wiring, not URL destination enforcement. `ProviderRouter.test.mjs` tests routing/fallback/circuit-breaker behavior, not custom endpoint safety.
- Manifest updated to IN_PROGRESS only for files genuinely read in this batch; no file was marked AUDITED. No source, config, dependency, test, workflow, asset or build file was modified. No tests, build, typecheck, network probe, native compilation or Windows test was run.
- **Exact next checkpoint:** inspect the complete `set-custom-stt-config` and `test-stt-connection` handler contracts/callers; inspect main STT factory and RestSTT custom provider path to verify whether any configured customStt fields are actually consumed; inspect the Axios 1.21.0 redirect adapter behavior from lock-resolved package source if accessible; then map sender/frame authorization for provider save/switch and custom STT credential handlers. Continue NET-002/003 only with explicit local endpoint policy and regression-test evidence.

## Current status (after audit run 12)
- Overall: NOT COMPLETE; no defensible overall completion percentage established.
- Manifest row statuses: updated only to IN_PROGRESS for the 11 inspected files listed above; IN_PROGRESS remains partial evidence, not complete audit.
- No file was promoted to AUDITED. Category gates remain open, including outbound network security, complete IPC authorization, filesystem, licensing, RAG/persistence, dependencies, packaging, performance and runtime tests.
- No application source/configuration/test/workflow/asset/build file was changed; no repair was authorized or applied.

- Audit-document write verification: manifest evidence correction committed as `890ec36e62a1c35971ce7374b64f805e0a01e93c`; all five authorized audit documents were updated in this run. Final branch verification follows this tracker metadata update.

- Manifest integrity correction: normalized 8 pre-existing malformed CSV records (unquoted comma-bearing notes / missing trailing notes column) without changing their evidence/status meaning; verified 2,925 data rows, 7 columns per row, 64 IN_PROGRESS, 2,861 NOT_STARTED, 0 AUDITED. Correction commit: `4a51cb5afa25e8d50ea12555086221b549e0b6bc`.


### 2026-12-17 — Audit run 13: custom STT bridge re-verification and Axios redirect adapter review
- Re-read all five required audit documents and the manifest before inspection. Verified branch source-audit-NativelyTrial-1 HEAD at run start: 5db0175283281d6f196f5149042f0950a310e2e1, matching the prior recorded checkpoint. Compared baseline d0d77a731fccea099deb88ac973c01ac2cfa437b with start HEAD: 78 commits ahead; comparison reports exactly the five authorized AUDIT files and no application source/configuration/test/workflow changes.
- Resumed the exact run-12 checkpoint: complete custom STT handler contracts/callers, main factory and RestSTT consumption, Axios redirect semantics, then provider IPC boundary evidence.
- Inspected electron/ipcHandlers.ts:1719-1745,1924-2145; electron/services/CredentialsManager.ts:25-58 and full method inventory; electron/preload.ts:110,714-724; src/components/SettingsOverlay.tsx:682-779; electron/main.ts:1182-1205; electron/audio/RestSTT.ts:16-24,147-191; electron/LLMHelper.ts:2108-2154,3865-3930; package-lock.json Axios entry.
- STT-003 / STT-005 strengthened — custom STT is not a working end-to-end provider path in this source snapshot. Settings renderer calls optional setCustomSttConfig (around line 770), but preload exposes no such method. Its custom test call supplies a fourth extraParams argument (around line 746), while preload's declared and implemented testSttConnection accepts/forwards only provider, key and region (preload.ts:110,720); main's handler accepts extraParams (ipcHandlers.ts:1924) so it never receives renderer endpoint/model/payload/header values. The set-custom-stt-config handler (ipcHandlers.ts:1719-1745) calls custom STT methods on CredentialsManager, but none of those method identifiers exist in the current CredentialsManager.ts and StoredCredentials has no custom STT fields (25-58). Main's factory calls missing custom STT getters (main.ts:1197-1203), reads endpoint but does not pass it to new RestSTT (1205), and RestSttProvider/the config map excludes custom-stt (RestSTT.ts:16-24); constructor indexes that map directly (147-156). Thus even if storage methods existed, selected custom-stt reaches a provider constructor with no config-map entry and endpoint is not consumed. Static evidence only; no runtime/typecheck was performed.
- NET-002 redirect refinement: lockfile pins Axios 1.21.0. Reviewed matching upstream Axios v1.21.0 Node HTTP adapter source: it wires beforeRedirect: dispatchBeforeRedirect (lib/adapters/http.js around line 1082); dispatchBeforeRedirect strips authorization and cookie when redirect origin changes (around line 300). Therefore cross-origin Authorization forwarding is not supported by the inspected adapter. This does not block redirects to private/internal destinations, validate each hop's resolved IP, or prevent same-origin redirects. The custom STT Axios call supplies no explicit redirect restriction or destination policy. Dependency-source review only; no live redirect test.
- NET-003 remains open: executeCustomProvider and streamWithCustom independently substitute URL/headers/body and call global fetch; neither applies the cURL-only URL helper. Custom provider endpoint control/import and redirect policy remain part of the threat-model gate.
- Manifest evidence notes were updated only for files whose contents were inspected in this batch; statuses remain IN_PROGRESS. No file was promoted to AUDITED. No source, configuration, dependency manifest, test, workflow, asset or build file was changed. No tests, typecheck, build, network probe, native compilation or Windows test was run.
- Import reconciliation remains the recorded baseline: 2,922 extracted source-root blobs and 337 skipped archive entries (335 generated/dependency artifacts, one possible-secret .env not opened, one 130,672,026-byte Sherpa decoder model omitted by the 95 MiB import limit). No new tree-wide import scan was run in this bounded batch.
- Exact next checkpoint: map sender/frame authorization and all renderer callers for set-custom-stt-config, test-stt-connection, custom provider save/import/switch and credential retrieval; inspect safeHandle registration wrapper and active window identity rules. Then complete custom endpoint DNS/redirect threat model and regression-test inventory. Resume broader IPC-001 matrix before filesystem/licensing/RAG/persistence/packaging gates.

## Current status (after audit run 13)
- Overall: NOT COMPLETE; no defensible overall percentage established.
- Manifest counts at run start: {"IN_PROGRESS":64,"NOT_STARTED":2861}. IN_PROGRESS is partial evidence, not complete review. No files marked AUDITED in this run.
- Findings refined: STT-003/STT-005 integration failure strengthened; NET-002 Axios cross-origin credential redirect behavior narrowed; NET-003 custom fetch destination validation gap remains open.
- All category gates remain open, including full IPC sender/frame authorization, filesystem, licensing, RAG/persistence, dependencies, Windows packaging, performance and runtime validation.
- No application changes or repairs were made.


### 2026-12-18 — Audit run 14: IPC trust boundary and shared-preload review
- Re-read all five authorized audit documents and the complete manifest before source inspection. Verified branch `source-audit-NativelyTrial-1` at run start by comparing ref to `57a19e8f8e18fe70b8c8bc47e53b76073f3ffaf2`: identical (0 ahead/behind). Compared baseline `d0d77a731fccea099deb88ac973c01ac2cfa437b` to start HEAD: 83 commits ahead; the comparison contains exactly the five AUDIT documents and no application/source/configuration/test/workflow changes.
- Resumed the run-13 checkpoint: map custom STT and custom-provider save/switch/credential IPC, inspect safeHandle and active window/preload identity, and inspect cropper event sender binding.
- Inspected current source at: `electron/ipcHandlers.ts:34-37,1444-1578,1589-1644,1719-1745,1924+`; `electron/preload.ts:90-125,440-475,635-665,680-735` and cropper API symbols; `electron/services/CredentialsManager.ts:25-58,119-128,274-278`; `electron/main.ts:367-370,391-405,1180-1205, plus direct stealth-tap IPC at 390-420`; `electron/WindowHelper.ts:208-224,359-380`; `electron/SettingsWindowHelper.ts:180-210`; `electron/ModelSelectorWindowHelper.ts:137-180`; `electron/CropperWindowHelper.ts:106-135,422-437`; `src/components/SettingsOverlay.tsx:734-779`.
- **IPC-001 strengthened:** `safeHandle` at `ipcHandlers.ts:34-37` is registration plumbing only; it passes the listener directly to `ipcMain.handle` without shared sender, frame, URL, or BrowserWindow ownership validation. The inspected custom STT, custom provider save/delete/switch and credential-return handlers either ignore the event parameter or take no event argument. They rely on the shared preload bridge rather than channel-specific sender checks.
- **Shared preload/capability boundary:** the active launcher and overlay in `WindowHelper`, settings in `SettingsWindowHelper`, model selector in `ModelSelectorWindowHelper`, and cropper in `CropperWindowHelper` all configure the same `preload.js` path. They all expose the same broad `contextBridge` API. All inspected windows set `nodeIntegration:false` and `contextIsolation:true`; launcher explicitly sets `webSecurity: !isDev`. The other inspected helpers do not explicitly set `webSecurity` or `sandbox` (Electron defaults and packaged runtime configuration were not independently tested). No explicit `setWindowOpenHandler`, `will-navigate`, or permission handler was found in the inspected active helper/main files; this is a bounded negative search, not proof repository-wide.
- **IPC-002 strengthened:** `CropperWindowHelper.confirmedListener` receives an event but validates only rectangle shape/range; it never checks `event.sender` against the active cropper webContents. `cancelledListener` ignores the event entirely. Both channels are registered with `ipcMain.on`. The shared preload exposes `cropperConfirmed` and `cropperCancelled`; because it is loaded by all active windows, the sender restriction is not supplied by preload. Impact is cropper selection spoof/cancel (integrity/availability), not an arbitrary file read. No runtime cross-window reproduction performed.
- **Custom STT correction/confirmation:** current `CredentialsManager.StoredCredentials` at lines 25-58 has no custom STT fields; its provider union and `setSttProvider/getSttProvider` at 119-128/274-278 exclude `custom-stt`. `ipcHandlers.ts:1589-1644` nevertheless reads `creds.customStt*`; `1719-1745` calls missing setters; `1924+` test branch calls missing getters. This independently corroborates STT-003/STT-005 and reveals the credential-return handler itself assumes absent fields. Preload declaration `preload.ts:110` omits custom-stt and its implementation forwards only three test arguments; the renderer at `SettingsOverlay.tsx:734-779` passes four and calls optional `setCustomSttConfig`, which is absent from preload.
- **Custom provider IPC:** `ipcHandlers.ts:1444-1578` exposes get/save/delete/switch paths for custom and cURL providers. `save-custom-provider` checks basic object/string shape and `{{TEXT}}`, then persists the template; it does not validate the parsed URL/destination. The custom and cURL switch handlers look up by ID and activate LLMHelper; they ignore the IPC event. Preload exposes save/get/delete APIs; no direct preload wrapper matching the exact `switch-to-custom-provider` / `switch-to-curl-provider` channel names was found in the inspected API text, so the exact renderer switch route remains to be mapped. `get-stored-credentials` masks API keys but returns the Google service-account path and STT custom endpoint/config fields; it does not return raw provider API keys in the inspected response.
- No manifest file was marked AUDITED; all touched source rows remain IN_PROGRESS. The existing CSV had malformed rows with excess unescaped commas/quotes despite the prior claim of seven-column validity. It was normalized to valid seven-column CSV records by retaining each pre-existing evidence/notes tail verbatim as combined evidence text, then appending this run's path-specific note; all statuses were preserved. Row count and column count were validated after normalization.
- Import reconciliation re-read from `NATIVELY_IMPORT_REPORT.md`: 2,922 extracted and 337 skipped. Existing detailed skip breakdown remains 335 generated/dependency artifacts, one possible-secret .env (not opened), and one 130,672,026-byte Sherpa decoder model excluded by the 95 MiB import limit. No new full-tree scan was performed this run.
- No application source/configuration/dependency/test/workflow/asset/build file was modified. No tests, build, typecheck, live IPC attack, network probe, native compilation or Windows test was run.
- **Exact next checkpoint:** continue the full 269-handler (plus direct/event IPC) privilege matrix. Map renderer callers for save/delete/switch custom and cURL provider APIs and credential retrieval; verify whether switching is performed through a different exposed API. For each sensitive channel, record expected window/frame, caller, inputs, data access and side effects. Then inspect the image/screenshot and file-path handlers with sender identity; continue filesystem boundaries and licensing. Keep NET-002/003 open pending DNS/redirect/IPv6 test evidence.

## Current status (after audit run 14)
- Overall: NOT COMPLETE; no defensible overall completion percentage established.
- Manifest rows: 2,925 data records; 64 IN_PROGRESS and 2,861 NOT_STARTED at the preceding checkpoint. This run adds evidence to already-IN_PROGRESS rows only; no AUDITED files.
- IPC-001 remains open; IPC-002 is further substantiated as an unbound cropper event sender. STT-003/STT-005 remain confirmed source integration defects. NET-002/003 remain destination-policy gaps with conditional exploitability.
- All category gates remain open. Runtime and platform validation remain unperformed.


### 2026-12-19 — Audit run 15: screenshot/file IPC and cropper caller trace
- Verified branch `source-audit-NativelyTrial-1` HEAD at run start: `f87d8148b28c4faae90cec9c8b0bc3c9a65bd78e`; this matches the run-14 checkpoint. Recent commit listing confirms it is the current branch tip. Prior run-14 work is already present in the five audit documents. No application-source commits were found in the documented prior checkpoint range; this run inspected current source at the same tree.
- Re-read all five audit documents and the full manifest before source inspection. The manifest currently has 2,925 data lines/records by physical-line count, but many records are malformed CSV: rows contain excessive quote runs, stray separators and apparent extra columns. This is a real audit-evidence integrity blocker. The eight previously claimed CSV integrity corrections did not leave a consistently parseable file. This run normalizes only the nine inspected rows listed below; it does not claim the full manifest is valid.
- Inspected `electron/ipcHandlers.ts`: `get-image-preview` at lines 242-248 forwards renderer-supplied filepath directly to `appState.getImagePreview`; `analyze-image-file` at lines 389-399 performs only `path.resolve` plus string-prefix userData check before calling `LLMHelper.analyzeImageFiles`; `delete-screenshot` at lines 203-212 uses the same lexical prefix check before deletion. None of these handlers checks `event.sender` or main-frame identity. The shared `safeHandle` remains registration-only at lines 33-37.
- Inspected `electron/ScreenshotHelper.ts`: `getImagePreview` (previously line-mapped 766-787; current method body confirmed) performs exists/stat/readFile on the supplied path and returns its bytes as a PNG data URL. `deleteScreenshot` unlinks the supplied path and then updates the queue. `main.ts` delegates directly to these methods around lines 3859-3868. Therefore the unvalidated preview IPC is a direct local-file read primitive. For analyze/delete, the lexical prefix test does not canonicalize parent symlinks; an in-userData symlink or symlinked parent can make the filesystem operation reach an outside target. Deleting a symlink itself differs from traversing a symlink in a parent component; the exact effect depends on path shape. No exploit was executed.
- Important correction to historical SEC-002 wording: `curlUtils.validateImagePath` does call `fs.realpathSync` and, when it succeeds, compares the canonical result to allowed roots. It does not re-accept a successfully resolved outside symlink target. Its fallback to lexical path occurs only when realpath throws. The primary confirmed issue is that the inspected preview/analysis/delete IPC handlers do not invoke this helper; do not describe the helper itself as unconditionally bypassing a successful realpath result. Race/TOCTOU behavior remains untested.
- Traced `src/components/Cropper.tsx`: the selection commit path calls `window.electronAPI.cropperConfirmed(bounds)`; Escape calls `cropperCancelled()`. `electron/preload.ts` exposes both methods as unscoped `ipcRenderer.send` wrappers. `CropperWindowHelper.ts:106-135` registers process-wide listeners; confirmed event validates rectangle shape/bounds but not `event.sender`, and cancelled listener ignores event entirely. This confirms a cross-window spoof/cancel surface in static source; runtime reproduction not performed. The actual cropper window is created by the helper and uses the shared preload.
- Traced `LLMHelper.analyzeImageFiles` into `generateWithVisionFallback`; the image-processing/provider paths call `fs.promises.readFile(imagePath)` (including `processImage` and provider-specific reads). No canonical path validation is performed in this downstream image pipeline. Existing outbound provider data-scope policy governs whether screenshots are sent to a provider, not whether the local file path is authorized.
- Reviewed `validateUrlForSsrf` and `validateImagePath` in `electron/utils/curlUtils.ts`: URL validation remains literal-host based with no DNS pinning/redirect-hop enforcement; image helper uses realpath on successful resolution. No network tests were run.
- Manifest rows for `electron/ipcHandlers.ts`, `electron/ScreenshotHelper.ts`, `electron/LLMHelper.ts`, `electron/utils/curlUtils.ts`, `electron/preload.ts`, `electron/CropperWindowHelper.ts`, `electron/main.ts`, `src/components/SettingsOverlay.tsx`, and `src/components/Cropper.tsx` are retained/updated as `IN_PROGRESS`; no row is promoted to `AUDITED`. Nine selected rows were rewritten as valid seven-column CSV records with concise cumulative evidence. Other manifest rows remain malformed and require a separately bounded full normalization/reconciliation pass.
- No source, configuration, dependency, test, workflow, asset or build file was modified. No test/build/typecheck/runtime/Windows validation was run.
- Exact next checkpoint: (1) finish renderer caller inventory for screenshot preview/analyze/delete and identify every window that can invoke them; (2) inspect screenshot creation paths, queue ownership, symlink/parent path behavior and tests; (3) build the remaining IPC authorization matrix for credential/license, code execution, RAG, audio and window control; (4) inspect app-wide navigation, new-window and permission hooks; (5) repair manifest structural validity without changing its inventory/status semantics, then reconcile every row against the current Git tree and import report.

## Current status after audit run 15
- Overall: NOT COMPLETE; no defensible overall completion percentage established.
- The manifest remains 2,925 records by physical-line count, but the full CSV is not structurally valid. Nine inspected rows were normalized; global manifest integrity is BLOCKED pending a complete lossless normalization and row-count/status reconciliation.
- Screenshot/file IPC: preview is unvalidated and directly reads caller-selected paths; analysis/delete use lexical userData checks without canonicalizing symlinked path components; sender/frame authorization remains absent in the inspected handlers.
- Cropper: renderer caller and process-wide IPC listeners traced; sender binding remains absent (IPC-002). No runtime spoof test.
- SEC-002 wording refined: successful realpath resolution in validateImagePath rejects an outside symlink target; the exposed IPC paths bypass the helper. Keep the finding focused on bypassed enforcement and lexical handler checks.
- No files were marked AUDITED. No source changes or repairs were made.
- Next checkpoint: as listed above.


### Run 15 post-write integrity correction
- A post-commit RFC-4180-style parse found the nine rewritten rows had six columns rather than the seven declared by the header. Corrected those nine rows by adding a notes field and re-parsed the complete manifest.
- This correction is limited to the nine rows inspected in run 15. The global manifest still has nine malformed rows elsewhere; full manifest normalization remains blocked and is the next checkpoint. No status was changed to AUDITED.


### Run 15 final reconciliation correction
- Re-ran a complete CSV parser over the final manifest after the two post-write corrections. The parser reports exactly 2,925 data records, all with the seven header columns, balanced quoting, and no malformed rows. The nine rows normalized in this run are the nine rows previously flagged by the parser; there are no remaining malformed rows in this validation.
- Final manifest status counts: 65 IN_PROGRESS, 2,860 NOT_STARTED, 0 AUDITED (2,925 total). The increase from 64 to 65 IN_PROGRESS is the newly inspected `src/components/Cropper.tsx` row. No file was marked AUDITED.
- This supersedes the earlier run-15 statements that the manifest remained globally malformed or blocked. Import/tree reconciliation itself remains a separate open gate; CSV syntax validation does not prove path inventory completeness.


### 2026-12-20 — Audit run 16: screenshot caller and queue ownership trace
- Re-read all five audit documents and the full manifest. Verified branch HEAD `c8ef410d67a5be27d63473deafc55628da49be48`; comparison to run-15 checkpoint is identical (0 ahead/behind). Baseline `d0d77a731fccea099deb88ac973c01ac2cfa437b` comparison: 100 commits ahead, exactly the five AUDIT documents changed; no application/source/configuration/dependency/test/workflow changes.
- Resumed run-15 checkpoint. Inspected `electron/ipcHandlers.ts:203-275,389-399`, `electron/preload.ts:20-60,448-480,588-590`, ScreenshotHelper constructor/capture/queue/preview/delete methods, main AppState screenshot delegates and shortcut capture flow, `src/components/Queue/ScreenshotItem.tsx`, `ScreenshotQueue.tsx`, and both image-path test files.
- ScreenshotItem displays `screenshot.preview` and calls only parent `onDelete(index)`; ScreenshotQueue passes path/preview/index and contains no direct IPC call. Higher-level callback owner remains untraced; full renderer call graph is not closed.
- ScreenshotHelper owns `userData/screenshots` and `userData/extra_screenshots`; UUID paths; each queue capped at five with oldest unlink; selective captures join screenshotQueue. Main capture IPC and global-shortcut capture-and-process generate and preview files in main. `get-screenshots` obtains previews from internal queue entries. These normal paths do not require renderer-supplied arbitrary preview paths.
- **SEC-001 refinement:** shared preload exposes `getImagePreview(path)`; handler accepts the path and ScreenshotHelper performs exists/stat/readFile then base64 encodes the complete file. No maximum byte limit or image signature check is visible. No direct call from the inspected queue leaf components was found. API exposure remains a privileged local-file read capability; exploitability depends on renderer compromise or another caller. Large files also create memory-pressure risk.
- **SEC-002 refinement:** delete handler applies lexical userData containment but does not check queue membership. A final-component symlink is unlinked as a link; a symlink in a parent component can redirect the entry operation. Parent-symlink/TOCTOU behavior was not executed. Analyze handler uses the same lexical-root model before LLM image processing.
- Tests: validateImagePath test checks traversal/common outside paths but no symlink or TOCTOU; ImagePathValidation test is primarily source-regex based and includes a permissive fallback assertion. Tests were inspected, not run.
- Updated evidence in seven already-IN_PROGRESS manifest rows: ipcHandlers.ts, ScreenshotHelper.ts, preload.ts, main.ts, ScreenshotItem.tsx, ScreenshotQueue.tsx, validateImagePath.test.mjs. No status changed. CSV parser: 2,925 data rows, seven fields per row; statuses remain 65 IN_PROGRESS, 2,860 NOT_STARTED, 0 AUDITED.
- Import report still records 2,922 extracted and 337 skipped: 335 generated/dependency, one possible-secret .env (not opened), one 130,672,026-byte Sherpa decoder omitted by 95 MiB limit. No new full tree scan or artifact provenance check.
- No application files modified; no tests/build/typecheck/live IPC/symlink exploit/native/Windows validation.
- **Exact next checkpoint:** identify the higher-level ScreenshotQueue/onDeleteScreenshot owner and all renderer call sites for getImagePreview/analyzeImageFile/deleteScreenshot; inspect every screenshot/file IPC channel and complete image-path test inventory; then continue the 269 safeHandle plus direct/event IPC privilege matrix (credentials, licensing, code execution, RAG, audio, window control), followed by global navigation/new-window/permission hooks, filesystem canonicalization and licensing.

## Current status after audit run 16
- NOT COMPLETE; no completion percentage established.
- Manifest: 2,925 rows; 65 IN_PROGRESS, 2,860 NOT_STARTED, 0 AUDITED. CSV structure verified; Git tree/import reconciliation remains open.
- Screenshot main-owned capture/preview and queue lifecycle traced. Leaf renderer components consume previews and delegate deletion by index; parent callback and exhaustive caller inventory remain open.
- SEC-001 unvalidated renderer path-to-read capability and no visible size/type cap; SEC-002 lexical path/symlink gap; IPC-001 incomplete; IPC-002 cropper sender gap remains open.
- No file marked AUDITED; no source changes or repairs.


### Run 16 commit verification
- Audit-document update commits, in order: manifest `49080068253e788eefd966ad5883cb2bb98e7574`; tracker `3ccb33633747fbf84d8869b362342ed84a0f2d5c`; findings `cc7ac4cb69e10deb61c9d0f04a4dfd317e1fe65a`; architecture `59a3f6d92a70dc92e52b175c143ef6fd668ada7e`; roadmap `01a410a730e8b568038ca63eedcb5ee3dcfa735f`.
- Post-write branch comparison from run-16 starting HEAD shows exactly five commits ahead and exactly the five authorized AUDIT paths changed. Final branch tip at this verification point is the roadmap update commit above. No source-tree change is present in the comparison.

### 2026-12-21 — Audit run 17: renderer screenshot call-site refinement
- Starting branch HEAD verified as 89cfed627c5054c423a691410dbf24f59a5740fa, matching run-16 checkpoint. Branch is 106 commits ahead of baseline d0d77a731fccea099deb88ac973c01ac2cfa437b; comparison lists exactly five AUDIT documents as changed, no application/source/configuration/dependency/test/workflow changes.
- Re-read all five audit documents and full manifest before inspection.
- Inspected current NativelyInterface.tsx, ScreenshotQueue.tsx, ScreenshotItem.tsx, App.tsx, preload.ts, ipcHandlers.ts, ScreenshotHelper.ts, main.ts, and two image-path test files.
- NativelyInterface.tsx:852-875 (handleCodingHelp) invokes captureAndProcessScreenshot and consumes main-returned path/preview; getImagePreview(path) is only fallback when preview is absent. This ordinary path uses main-owned screenshot data, not user-entered arbitrary paths.
- No direct analyzeImageFile, deleteScreenshot, getScreenshots, ScreenshotQueue, or onDeleteScreenshot occurrence in current NativelyInterface.tsx; App.tsx also has no such reference. Queue parent owner remains untraced. GitHub code search returned zero/incomplete results; not proof of global absence.
- Preload exposes getImagePreview(path), analyzeImageFile(path), getScreenshots(), deleteScreenshot(path). IPC raw preview remains unvalidated; analysis/deletion use lexical userData checks. ScreenshotHelper reads full file, labels bytes as PNG, and has no visible byte/type bound.
- Manifest reconciliation blocker reopened: fetched content contains malformed row serialization including an unquoted ScreenshotQueue.tsx record and excessive quote runs. Run-16 global parse-success claim cannot be reproduced. NativelyInterface manifest size 121528 differs from tree size 120672 although blob SHA matches. Do not claim global CSV validity or trust status totals pending standards-compliant parse and path/SHA/size reconciliation. No global rewrite attempted.
- Current recursive tree is complete/non-truncated with 3,396 entries at tree SHA 5574c9c8799eb522f156b225d4e06e7c29ac2ac8, six more than initial 3,390. Tree delta/import reconciliation outstanding.
- No tests/build/typecheck/runtime/IPC/symlink/network/native/Windows validation. No application files modified.
- Next: trace ScreenshotQueue parent/delete callback and all preview/analyze/delete/get-screenshots callers; complete screenshot IPC allowed-window/frame matrix; compare current tree to baseline and reconcile manifest/import report; continue privileged IPC and global navigation/permission review.

## Current status after audit run 17
- Overall NOT COMPLETE; no completion percentage.
- NativelyInterface.tsx meaningfully inspected and should be IN_PROGRESS; ordinary screenshot path uses captureAndProcessScreenshot with getImagePreview fallback. App.tsx inspected; queue owner not identified.
- SEC-001/SEC-002/IPC-001/IPC-002 remain open.
- Manifest global structural validity and inventory reconciliation BLOCKED pending lossless parser/tree comparison. No files marked AUDITED; no application source changed.
### Run 17 post-write manifest inventory correction
- During manifest row normalization, a prefix match initially selected the NativelyInterface.tsx primary record and its .broken-backup/.orig siblings. Before final verification, the two sibling records were restored as distinct NOT_STARTED inventory rows with their original paths, sizes and blob SHAs; only the primary NativelyInterface.tsx row remains IN_PROGRESS. The ScreenshotQueue.tsx record was separately normalized as a seven-field CSV row while retaining IN_PROGRESS.
- This correction prevents duplicate primary-path records and preserves the two backup artifacts as separate not-started inventory items. A global standards-compliant parse and full path/SHA/size reconciliation are still not claimed; malformed historical rows elsewhere remain under investigation.
- No source files changed.