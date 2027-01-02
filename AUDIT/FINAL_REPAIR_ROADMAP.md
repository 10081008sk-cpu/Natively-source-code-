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


11. **STT-005 — Restore Custom STT UI-to-main IPC bridge.** Expose a typed `setCustomSttConfig` method and a typed `testSttConnection` contract that forwards endpoint/model/payload/header data; align provider unions across renderer, preload, IPC and CredentialsManager; then repair the separate RestSTT construction issue in STT-003. Acceptance: UI can save, reload and test a custom endpoint and actual transcription completes with configured auth and response parsing.
12. **SEC-002 — Fix symlink validation at the enforcement point.** Use canonical realpath validation without a lexical fallback that re-accepts outside targets; call the validator from every relevant IPC path or replace raw paths with opaque screenshot IDs. Add real temporary-directory symlink regression tests for both preview and analysis.
13. **NET-001 — Custom provider URL policy.** Threat-model custom profile import/sync and redirects before choosing controls. If needed, enforce scheme/redirect/DNS policy while explicitly supporting user-approved localhost/private endpoints. Do not blindly apply the current helper because it blocks intentional local services.
14. **TEST-001 — Add runtime coverage to the repair validation plan.** Build/typecheck, Windows installer resource checks, IPC sender tests, symlink tests, custom STT bridge tests and provider fallback tests are required before repair acceptance.


15. **IPC-001 — Build a complete channel-level authorization matrix before changing IPC.** For all 269 safeHandle registrations plus direct main-process and event-based IPC, document privilege, allowed sender windows/frames, input validation, sensitive data access, side effects, and tests. Add common authorization only where compatible with the intended multi-window model; do not treat every handler as equally privileged.


16. **IPC-002 — Bind cropper selection events to the cropper window.** Verify the sender/frame for `cropper-confirmed` and `cropper-cancelled` against the active cropper BrowserWindow; reject events from launcher, overlay, settings, and model-selector windows. Add cross-window IPC tests. This is a low-severity selection-integrity/availability issue, not an arbitrary file-read finding. Audit only; no repair is authorized.


17. **INT-001 — Restore or formally scope the premium profile dependency.** Confirm whether the root `premium` submodule is required for this distribution. If required, pin and include the missing `premium/electron/knowledge/KnowledgeOrchestrator` and `KnowledgeDatabaseManager` modules in build packaging; if intentionally excluded, make the Profile Intelligence UI/API scope explicit. Acceptance: clean build/runtime either initializes the profile engine and passes ingestion tests, or presents the feature as intentionally unavailable. Audit only; no repair is authorized.


18. **AUD-001 — Validate native audio ring-buffer overflow under load.** Add a Windows 10 low-spec stress/continuity test that measures producer drops and STT delivery under sustained CPU pressure; only then decide whether bounded overflow telemetry, capacity changes or backpressure are needed. Do not enlarge buffers blindly or confuse the short capture transport queues with the separate 30-second in-memory history requirement. Audit only; no repair is authorized.


19. **STT-007 — Make ElevenLabs streaming teardown drain-safe.** Evidence: `electron/audio/ElevenLabsStreamingSTT.ts:87-137,150-220`; caller lifecycle `electron/main.ts:3020-3045`. Ensure final buffered audio is either transmitted after reconnection/session readiness or explicitly reported as dropped before provider teardown. Add deterministic tests for stop while connecting, reconnecting, and below the send threshold. Severity Low/Medium, conditional transcription loss. Audit only; no repair is authorized.


20. REST-002 — Preserve configured Groq model across REST provider config rebuilds. Evidence: RestSTT.ts:147-156,188-191 and main.ts:1182-1191,1203-1205,1251. Retain the model override as instance state and reapply it after language/API-key config changes. Acceptance: a non-default persisted Groq model remains selected after provider construction, language change and key rotation; test config payload/model value without a live provider call. Audit only; no repair authorized.


### NET-002 / NET-003 — Custom endpoint network-boundary remediation
1. Centralize outbound HTTP(S) transport for custom STT, custom LLM and cURL providers; eliminate duplicated unguarded fetch paths.
2. Define explicit policy for intentionally supported localhost/LAN/self-hosted endpoints, with user-visible trust/consent rather than silently treating all private destinations as safe or forbidden.
3. Resolve hostnames at connection time, reject prohibited address classes, pin the selected address for the socket, and revalidate every redirect hop. Account for IPv6, IPv4-mapped IPv6, numeric host encodings and DNS rebinding.
4. Disable redirects by default for authenticated STT uploads; if required, enforce same-origin or strip authorization/API-key headers on origin change.
5. Add unit/integration tests covering all custom endpoint entry points, redirects, DNS rebinding, IPv6/private addresses, auth-header forwarding, and intended local endpoint success.
6. Keep findings open until the relevant IPC sender/frame controls, settings import paths, package HTTP client behavior and regression tests have been inspected.


21. **NET-002 / NET-003 — Complete transport-level endpoint policy before repairs.** Re-verify the custom OpenAI STT REST endpoint, cURL Axios transport, and both custom LLM fetch transports as separate sinks. Decide explicit trust semantics for user-approved localhost/LAN endpoints versus imported or renderer-controlled endpoints. Add per-hop redirect and DNS/IP-family tests before selecting an implementation. Do not claim Axios forwards credentials on cross-origin redirects until the lock-resolved adapter implementation is inspected.
22. **STT-005 / STT-003 — Reconcile custom STT bridge and persistence.** The renderer calls an API absent from preload; the test call's fourth argument is dropped by preload; the main handler calls methods not found in CredentialsManager and the credential schema has no matching custom-STT fields. First decide whether this is an intended supported feature. If yes, align types, preload, IPC, storage, provider factory, transport and tests as one acceptance-tested slice. If no, explicitly scope the UI/IPC remnants. No repair authorized.
23. **IPC-001 — Sender/frame authorization.** The shared safeHandle wrapper is registration-only; complete the per-channel privilege matrix and prove each sensitive handler's own sender/frame policy before proposing a common guard. No blanket policy without mapping legitimate launcher/overlay/settings/model-selector callers.


## Run 13 roadmap refinement — custom STT and Axios redirects (2026-12-17)
1. STT-003/STT-005 — Custom STT feature slice is not operational in current source. Decide whether custom STT remains supported. If yes, implement the missing CredentialsManager schema/accessors, expose typed preload methods, preserve test extraParams, pass endpoint/model/payload/header configuration into an explicit RestSTT custom transport, and add full renderer-to-preload-to-IPC-to-storage-to-factory-to-HTTP integration tests. If not, scope out the UI/IPC/runtime remnants. Do not repair only one layer.
2. NET-002 — Redirect policy: Axios 1.21.0 inspected Node adapter strips Authorization/Cookie on cross-origin redirects, so do not state these headers are forwarded cross-origin. Still require tests and policy for same-origin redirects, redirect-to-private/internal targets, IPv6, DNS rebinding and every redirect hop. Prefer explicit redirect restrictions for authenticated audio uploads unless product requirements dictate otherwise.
3. NET-003 — Custom LLM transport: centralize executeCustomProvider and streamWithCustom fetch sinks with destination policy and explicit user-approved localhost/LAN support; validate every redirect hop and DNS result at connection time.
4. Keep IPC-001 open until sender/frame authorization is mapped per handler and active window, including custom STT, provider save/switch/import and credential retrieval.

No repair is authorized or applied. Runtime tests, typecheck, build and live network validation remain prerequisites for closure.


## Run 14 roadmap refinement — IPC and shared-preload trust boundary (2026-12-18)
1. **IPC-001 — Per-channel authorization before common guard.** The active launcher/overlay, settings, model selector and cropper BrowserWindows share the same preload API. `safeHandle` is registration-only. Build a table for every handler and direct/event listener: allowed window/frame, actual renderer caller, input validation, data read/write, external side effects, and tests. Prioritize credential mutation/retrieval, custom provider save/delete/switch, STT configuration, screenshot/file access, code execution, RAG query/cancel, and phone mirror controls. Add targeted sender + main-frame/origin checks only after legitimate multi-window callers are mapped.
2. **IPC-002 — Cropper sender binding.** Verify `event.sender` equals the current cropper BrowserWindow's webContents for both confirm and cancel events; reject all other senders. Preserve rectangle validation. Add cross-window spoof/cancel tests and cropper lifecycle tests.
3. **STT-003/STT-005 — Credential model inconsistency.** Current CredentialsManager schema and provider unions omit custom STT fields and `custom-stt`, while IPC reads/writes them and main/test handlers call missing accessors. Treat this as one cross-layer feature decision and add typecheck + renderer/preload/IPC/storage/factory tests; no isolated patch.
4. **NET-003 — Custom provider IPC trust.** URL shape/destination is not validated at save time; the save handler accepts a template after basic shape and {{TEXT}} checks. Keep endpoint validation at the final transport sink too, because saved/imported configuration can change. Explicitly preserve user-approved local/LAN endpoints.
5. No source repairs authorized or applied. Runtime cross-window tests, typecheck, build, navigation tests and Windows validation are still required before closure.


## Run 15 refinement — screenshot/file IPC and cropper sender binding (2026-12-19)
1. **SEC-001 — Remove raw renderer path from preview IPC.** Prefer opaque screenshot IDs resolved against an app-owned queue; otherwise canonicalize with realpath at the IPC boundary, enforce an approved screenshot root, reject symlink escapes, constrain file type/size, and bind the request to intended windows. Add tests for traversal, symlinked parent, replaced symlink, arbitrary outside file and legitimate screenshot preview.
2. **SEC-002 — Apply canonical enforcement to analysis and deletion.** Replace lexical `startsWith(userDataDir)` checks in `analyze-image-file` and `delete-screenshot` with an app-owned file identity/realpath policy. For deletion, explicitly test final-component symlink vs symlinked parent behavior and guard races between validation and operation. Preserve intended queue-owned screenshot operations.
3. **IPC-002 — Bind cropper confirm/cancel to active cropper webContents and main frame.** Reject all other window senders; preserve rectangle validation; add cross-window spoof/cancel and lifecycle tests.
4. **IPC-001 — Continue per-channel authorization matrix.** The shared preload exposes screenshot, cropper, credential, provider and window-control capabilities to multiple windows. Map every actual renderer caller before choosing per-channel allowed-window policy; do not blanket-block legitimate launcher/overlay/settings flows.
5. **AUD-CSV-001 — Repair audit manifest integrity before relying on its statuses.** Preserve every original path, size, blob SHA, classification, status and evidence/notes content; parse with a standards-compliant CSV parser; compare the resulting row set to the branch tree and import report; report duplicate/missing/extra paths and status counts. Do not silently drop historical evidence or mark files audited during normalization.

No application repair is authorized or applied. These are audit-only recommendations.


### AUD-CSV-001 status update — run 15
<badge>Resolved as an audit-document integrity issue</badge>
The nine rows flagged by the first post-write parser were the nine rows normalized in this batch; each was corrected to the seven-column schema. A final full-file parse verified 2,925 data rows, all seven columns, balanced quoting and no malformed rows. Statuses: 65 IN_PROGRESS, 2,860 NOT_STARTED, 0 AUDITED. This closes the CSV syntax/column-count issue only. It does not close manifest-to-Git-tree/import-report reconciliation or authorize any application repair.


## Run 16 refinement — screenshot capability and queue ownership (2026-12-20)
1. **SEC-001:** Prefer opaque screenshot IDs resolved against active ScreenshotHelper queues. If raw paths remain, validate sender/window/main frame, canonical realpath under exact screenshot roots, regular-file status, image signature and strict byte limit before reading. Preserve main-owned capture-and-return-preview flow.
2. **SEC-002:** Restrict deletion to queue-owned IDs/entries. Canonicalize parent and use race-resistant operations; test final symlink versus symlinked parent and concurrent replacement.
3. **IPC-001:** Map actual allowed window/frame for preview, analysis and deletion before adding guards. Locate the parent onDeleteScreenshot owner and all uses of getImagePreview/analyzeImageFile.
4. **TEST-001:** Add executable filesystem/IPC tests for valid queue entries, arbitrary path rejection, oversized/non-image files, parent/final symlink, replacement race and unauthorized window/frame.
5. Audit only; no source repairs authorized or applied.

## Run 17 refinement — screenshot caller ownership and manifest reconciliation (2026-12-21)
1. Trace ScreenshotQueue parent and index-to-path deletion callback; map all renderer call sites for preview/analyze/delete/get-screenshots. Do not infer global absence from one component or incomplete code search.
2. Preserve main-owned capture-and-return-preview as preferred flow. Constrain raw path APIs only after mapping legitimate caller windows and main-frame identities.
3. Complete screenshot IPC policy: approved queue identity, sender/window/frame, canonical path, regular-file/type/size constraints, symlink/race behavior and queue membership for deletion; add executable tests.
4. AUD-CSV-001 reopened: fetched manifest shows malformed row serialization and a recorded size mismatch against current tree. Perform lossless standards-compliant parse, compare all path/blob SHA/size/classification/status fields against recursive tree, report duplicates/missing/extra entries, reconcile import report. Do not publish file coverage until resolved.
5. Compare current tree against initialization tree; classify six-entry delta (3,396 vs 3,390).

No source repairs authorized or applied.

## Run 18 refinement — screenshot queue parent and inventory reconciliation (2026-12-22)
1. **SEC-001 reachability:** retain the raw getImagePreview(path) concern, but distinguish ordinary use: NativelyInterface calls it only as fallback for a main-generated capture path. The Queue page's ScreenshotQueue import is not rendered; its handleDeleteScreenshot function is defined but not wired. Continue all-renderer caller/window mapping before assigning exploitability beyond the shared-preload capability.
2. **SEC-002 / IPC-001:** getImagePreview, analyzeImageFile, deleteScreenshot and getScreenshots remain exposed through shared preload. The inspected IPC handlers lack sender/frame checks; analysis/deletion use lexical userData checks. Complete actual caller-to-window matrix and executable symlink/TOCTOU tests.
3. **AUD-CSV-001:** current manifest parsed as 2,925 seven-column records with no duplicates or syntax errors. All manifest paths and blob SHAs match the current tree. Corrected Cropper.tsx size from 12,612 to Git tree's 12,626 bytes. Five additional tree blobs are exactly the five audit documents and are intentionally not manifest records. This closes current tracked tree/manifest path+SHA+size reconciliation and source-root extracted count reconciliation; do not confuse it with source-file audit completion.
4. **Artifact gate:** import report's 337 skipped entries reconcile as 335 generated/dependency, one possible-secret .env (not opened), and one 130,672,026-byte Sherpa decoder. Verify model provenance and release packaging separately; it remains a release blocker.
5. Resume with active route/mount tracing for Queue.tsx, exhaustive renderer API caller mapping, then privileged IPC matrix for credentials/licensing/code execution/RAG/audio/window control. No source repair authorized.


## Run 19 refinement — renderer reachability and IPC matrix (2026-12-23)
1. **SEC-001 reachability:** App.tsx selects only Cropper, Settings, ModelSelector, Overlay/NativelyInterface and Launcher roots. The inspected Launcher has no Queue route; Queue.tsx remains unmounted through this inspected root. NativelyInterface's getImagePreview call is a fallback for a main-generated capture path. Preserve this distinction in severity/exploitability; do not infer global absence without branch-wide search.
2. **Caller inventory blocker:** GitHub code search is default-branch-only and returned no usable current-branch results; connector lacks recursive tree/grep. Obtain a read-only checkout/archive scan or branch-capable code search before closing global screenshot caller inventory.
3. **IPC-001:** 269 safeHandle registrations confirmed in current ipcHandlers.ts. Build and retain per-channel allowed window/frame, caller, payload validation, data/side-effect, and test columns. safeHandle is registration-only. Include direct ipcMain.on listeners and outbound event channels; do not equate registration count with complete IPC coverage.
4. **LEAD-001 licensing:** force-unlocked behavior is explicit in current source. Determine intended source-build distribution policy before classifying as a defect or proposing entitlement enforcement.
5. No repairs authorized or applied. Runtime tests, typecheck/build, live cross-window spoof tests and Windows validation remain open.


## Run 20 repair-roadmap refinement — credential and STT contracts
1. STT-003/STT-005/STT-006/STT-007: resolve custom STT as one complete contract across StoredCredentials, getters/setters, preload types/API, IPC payload validation, main factory, RestSTT provider config, endpoint/auth/header/payload/response extraction, UI callers and tests. Current source lacks the required credential schema/accessors and RestSTT custom provider configuration; main reads but does not pass the endpoint. Do not patch only one layer.
2. IPC-001: add credentials, STT config, provider save/delete/switch and model-fetch channels to the per-window/frame authorization matrix. safeHandle provides no shared sender/frame authorization. Map legitimate settings/launcher callers before proposing role restrictions.
3. Credential privacy: preserve masked-key responses. Verify whether the renderer needs the raw Google service-account path returned by get-stored-credentials; minimize or replace it with a presence/status value if not needed.
4. Provider persistence validation: make save-curl-provider payload validation consistent with save-custom-provider, then validate again at the execution sink. Preserve intentional local/self-hosted endpoints while defining explicit redirect and per-hop destination policy.
5. No source changes authorized or applied. Typecheck, executable IPC tests, runtime spoof tests and network tests remain required.


## Run 21 repair-roadmap refinement — credentials, trial and code execution (2026-12-25)

24. **CRED-001 — Propagate credential persistence failures to UI.** Make safeStorage-unavailable and write/encrypt/rename failures distinguishable from durable success. Do not add plaintext fallback. UI should retain the entered value/show a persistence warning instead of clearing it on non-durable success. Tests: safeStorage unavailable, encrypt/write/rename failure, restart persistence, successful encrypted round-trip.

25. **CRED-002 — Protect execution-engine secrets at rest.** Move Judge0/custom authToken and secret-bearing headers out of plaintext settings.json into safeStorage-backed or OS-protected secret storage; keep only non-secret engine metadata in settings.json. First resolve the missing active preload bridge and all legitimate callers. Tests: disk inspection, encrypted round-trip, rotation/deletion and migration/cleanup of any existing plaintext values.

26. **EXEC-001 — Restore a complete execution-engine feature contract.** Add typed active preload/electron.d.ts APIs or explicitly remove disconnected UI/handlers after product decision; validate payloads and sender/frame at IPC; pass stored config into live CodeExecutor factory; ensure testConnection uses intended auth headers. Acceptance: settings load/save/test works and live interview uses configured enabled engine; integration tests for Judge0/custom endpoint.

27. **NET-004 — Apply destination policy at every custom-provider sink.** Centralize guard/transport so executeCustomProvider, streamWithCustom and chatWithCurl share scheme, hostname/IP, DNS-rebinding, IPv6, redirect-hop and auth-header policy. Preserve explicitly user-approved localhost/LAN endpoints. Tests: public HTTPS, approved local, private unapproved, IPv6, numeric/IPv4-mapped forms, DNS rebinding and redirects to loopback/link-local/private.

28. **TRIAL-001 — Scope trial polling to one authoritative window/service.** Keep the timer in launcher/main-owned state and broadcast safe status as needed. Make expiry wipe idempotent and invoked once. Tests: multi-window mount, poll count, expiry, unmount cleanup, no duplicate destructive IPC.

29. **Trial status projection — allowlist response fields.** Confirm server API contract, project only required status/usage/expiry fields before returning to renderer, and add status token-redaction tests. No leak is currently confirmed.

No repair authorized or applied. These are recommendations pending audit closure and explicit repair authorization.


### Run 22 refinement — execution-engine bridge, result normalization and isolation (2026-12-26)
30. EXEC-001 — Restore or formally scope the execution-engine feature. Settings UI calls methods absent from active preload and ElectronAPI types; live execute-code IPC is also not exposed through preload and constructs CodeExecutor without persisted configuration. Decide whether supported. If yes, add a typed, role-authorized bridge and a single configured executor factory; pass validated persisted configuration to live execution. If no, scope the dead UI/IPC only in a separately authorized repair. Acceptance: settings load/save/test and live execution use the same selected enabled engine; integration tests cover reload, selection and invalid config.
31. EXEC-002 — Correct custom-engine exit-code normalization. CodeExecutor.ts:126 currently maps numeric exit code 1 to 0 and numeric 0 to 1 because of nullish-coalescing/conditional precedence. Preserve numeric exitCode/exit_code directly; derive 0/1 from textual status only when numeric fields are absent. Test zero, nonzero, nullish, status success/failure and malformed responses.
32. EXEC-003 — Decide and enforce local execution isolation. CodeExecutor.ts:160-180 runs submitted JavaScript in Node vm and Python via execSync after remote Judge0 failure. Establish whether source can be renderer/AI/provider-controlled and whether local fallback is intended. If retained, use OS/container isolation with restricted filesystem/network/process access and explicit opt-in; do not treat Node vm as a security boundary. Test caller provenance, host access, timeout and resource limits.
33. CRED-002 — Keep execution-engine secrets out of plaintext settings. Continue treating SettingsManager.ts:30-38,94,180-185 authToken/headers as conditional plaintext-at-rest exposure until active callers and legacy settings migration are resolved. Store secret values in OS-protected storage and leave non-secret metadata in settings.json. Add migration, rotation and deletion tests.

No repair is authorized or applied. These items remain recommendations; branch-capable caller search, tests, typecheck/build and runtime sandbox validation are still outstanding.



### Run 23 refinement — Google service-account path minimization and lifecycle (2026-12-27)

34. **CRED-003 — Stop returning the absolute service-account path to renderer.** Evidence: `ipcHandlers.ts:1589-1613` returns googleServiceAccountPath through `get-stored-credentials`; `preload.ts:77,687` exposes it; `SettingsOverlay.tsx:402,461-464,1435` uses only truthiness for the Saved badge. Return a boolean/status field and keep the actual path main-process-only. Acceptance: renderer receives no absolute path; UI still reports configured state; test verifies path redaction; channel authorization is covered in IPC matrix.

35. **Google service-account lifecycle — resolve only after global caller inventory.** The selected JSON path is stored encrypted in credentials.enc and applied to GOOGLE_APPLICATION_CREDENTIALS/GoogleSTT. The external JSON file is not copied into the app store. The inspected UI has no selector/removal control; CredentialsManager.clearAll exists but no caller was found in inspected main/IPC/preload/SettingsOverlay, and clearAll does not delete the external file. First establish all renderer/service callers and product expectations. If a removal feature is required, clear only the stored path and reset active GoogleSTT/env state deliberately; do not delete a user-owned external JSON file without explicit confirmation. Add tests for select, restart restore, missing/moved file, clear, and no deletion of external key file.

No repair is authorized or applied. Branch-wide caller search and runtime credential validation remain blockers.


## Run 24 refinement — credential response minimization and STT key-entry contract (2026-12-28)
36. **CRED-003 — Minimize service-account path returned to renderer.** Keep the selected absolute JSON path in main-process state/credential storage; expose only configured/present status to renderer. Review both get-stored-credentials and select-service-account response contracts, then map legitimate callers and add tests asserting neither response exposes a filesystem path. Do not delete the user-owned JSON file when clearing the reference.
37. **STT-008 — Separate masked key status from editable key value.** Do not initialize editable STT key state with suffix-only masked previews. Render a placeholder/status separately; submit a key only when the user enters a new value, and use an explicit clear operation for removal. Acceptance: loading existing credentials leaves the input empty while showing configured status; Save/Test with no new value does not send a mask or overwrite the stored key; new key and removal flows have component + IPC tests.
38. **Credential verification gate:** test safeStorage encryption/decryption, persistence failures, startup restore, missing/moved service-account files, path redaction, and renderer response schema. Existing CredentialStorage.test.mjs is static text matching only; no runtime tests were executed in run 24.

No source repair authorized or applied. These recommendations remain audit-only.


## Run 25 repair-roadmap refinement — RAG deletion and lifecycle validation (2026-12-29)

39. **RAG-001 — Delete summary text and summary vectors with meeting RAG data.** Evidence: `RAGManager.ts:328-344` invokes `VectorStore.deleteChunksForMeeting` while describing deletion of chunks and summaries; `VectorStore.ts:353-378` deletes only chunks/vec_chunks; `DatabaseManager.ts:183-190` summary FK cascade only applies when the meeting row itself is deleted; `RAGManager.reprocessMeeting` retains the meeting row. Proposed direction: add an atomic summary deletion path, including dimension-specific vec_summaries rows, and ensure queue/chunk/summary deletion is consistent. Tests: reprocess with no replacement summary, explicit RAG deletion with meeting metadata retained, native vec and JS fallback paths, summary search after deletion. Acceptance: no old summary text or vector remains searchable/persisted after RAG deletion/reprocess; ordinary meeting metadata remains intact where intended.

40. **Audio/STT sidecar activation gate.** Establish all callers of SidecarIntegration, utilityProcess startup and worker messages using a branch-capable checkout. Current inspected main.ts does not reference SidecarIntegration; do not treat it as active or dead globally. Confirm selected Sherpa path, model resolution, stop/finalization and status wiring before any repair proposal.

41. **Knowledge Base persistence gate.** Test concurrent add/remove/clear operations, failed temp-file writes/renames, corrupt index recovery and renderer/IPC role authorization. The shared `index.json.tmp` write strategy and in-memory mutation rollback behavior need fault/concurrency tests; no confirmed defect is recorded in run 25.

No source repair authorized or applied. These are audit recommendations only; final repair batch requires audit closure and explicit user authorization.


## Run 26 repair-roadmap refinement — persistence and deletion correctness (2026-12-30)

42. **KB-001 — Make Knowledge Base remove/clear persistence failure-atomic.** Evidence: KnowledgeBaseService.ts:190-218 mutates the singleton index before saveIndex and has no rollback on rejection, unlike addDocument at 80-190. Persist an immutable next-state snapshot successfully before swapping in-memory state, or restore the prior state on any mkdir/write/rename failure. Serialize concurrent mutations and use unique temporary paths. Acceptance: injected write/rename failures leave memory and disk consistent; concurrent add/remove/clear operations do not overwrite or lose updates.

43. **RAG-002 — Explicitly enable and verify SQLite foreign-key enforcement.** Evidence: DatabaseManager.ts:55-120 opens the connection and configures WAL/extension but no PRAGMA foreign_keys; schema uses ON DELETE CASCADE at 146-190; deleteMeeting at 1218-1228 relies on deleting only the parent row. SQLite default enforcement is off unless enabled per connection. Before changing source, run a probe against the packaged native SQLite build and record PRAGMA foreign_keys. If off, enable immediately after connection creation and test meeting deletion cascades; if intentionally off, replace cascade assumptions with explicit child cleanup. Acceptance: no orphan transcript/interaction/chunk/summary records or vec entries after deletion, verified by database queries.

44. **RAG-001 — Expand atomic deletion to summaries and summary vectors.** In addition to chunks/vec_chunks, delete chunk_summaries and all matching vec_summaries_<dimension> rows in a transaction for ordinary reprocessing and explicit RAG deletion while retaining meeting metadata. Verify live transient deletion and full meeting deletion separately. Add tests for reprocess with no summary, summary search after delete, native vec and JS fallback, and queue cleanup.

45. **Knowledge Base/IPC validation gate.** Add fault-injection tests for mkdir/write/rename and cross-window/frame tests for get/update/add/remove/clear channels. Do not infer authorization from safeHandle registration. No source changes authorized by this audit.


## Run 27 repair-roadmap refinement — evidence preservation and runtime proof (2026-12-31)

46. AUD-002 — Recover manifest evidence without destructive normalization. The current manifest parses to 2,925 records with seven columns and valid statuses (88 IN_PROGRESS, 2,837 NOT_STARTED, 0 AUDITED), but 2,911 rows have at least one evidence/notes field beginning with literal quote-run artifacts. The prior run-26 claim of extra columns was incorrect and is withdrawn. Do not rewrite until a trusted pre-serialization copy, source commit, or independently reconstructable evidence mapping is available. Acceptance: byte-preserving recovery or documented cell-by-cell reconstruction; all path/size/blob SHA/classification/status/notes fields reconciled against the recursive tree; standards-compliant parse with exact record counts.
47. RAG-002 runtime gate — do not remediate from assumption. Confirm PRAGMA foreign_keys against the packaged native SQLite connection, then test deleteMeeting() with transcript, interaction, chunk, summary and vector fixtures. Record the actual SQLite/better-sqlite3 versions and pragma result. Only if enforcement is off or cascades fail should the source repair be selected. Separately test clearAllData() and transient RAG deletion.
48. KB-001 failure-atomicity tests. Inject mkdir, writeFile and rename failures for removeDocument and clear; compare in-memory getSettings()/search state with the durable index before and after restart. Add overlapping add/remove/clear tests to establish whether the shared temporary filename causes lost updates. Audit only; no source change is authorized.
49. RAG-001 summary cleanup tests. Exercise ordinary reprocess with and without a replacement summary; verify chunk_summaries and every vec_summaries dimension table are cleared or replaced consistently, and confirm summary search cannot return stale meeting content. Test native sqlite-vec and JS fallback separately.

## Run 28 refinement — SQLite default and manifest history (2027-01-01)

50. **AUD-002 — Reconstruct, do not roll back, the manifest.** A clean seven-column snapshot exists at commit `92fe937a1f8c0f4bba4b52467f5674cc5c3cff09` (blob `ef8dcd99d9cc4703fdd5ece73698490c300a4a5b`). Later run-19-to-run-27 evidence-bearing snapshots are quote-contaminated. Use the clean snapshot as the base and reconcile each later commit's intended row updates from commit diffs and the contemporaneous tracker/findings/architecture/roadmap. Preserve current file and all later evidence until a deterministic row-by-row merge validates path, size, blob SHA, classification, status, evidence and notes. Do not restore the older snapshot wholesale.
51. **RAG-002 — downgrade pending packaged-runtime proof.** Locked better-sqlite3 is 13.0.3; upstream tag v13.0.3 bundled compilation docs specify SQLite 3.53.4 and SQLITE_DEFAULT_FOREIGN_KEYS=1. Thus standard bundled build defaults foreign keys ON, making the previous SQLite-default-OFF hypothesis insufficient. Because the project's postinstall invokes Electron rebuild and exact packaged binary provenance is not verified, retain only a release check: inspect PRAGMA compile_options and PRAGMA foreign_keys in the packaged app and test meeting deletion/cascade/vector cleanup. Do not apply a source fix based solely on absent explicit PRAGMA.
52. **RAG-001 and KB-001** remain static findings as previously scoped; run 28 did not perform runtime fault injection or data deletion tests.

## Run 29 refinement — preserve evidence before continuing (2027-01-02)

53. **AUD-002 — Manifest reconstruction remains the blocking next task.** Pin source baseline at `1464fa12b49c80357bf47cf430279ed00fd2393f`; preserve the current raw CSV and clean historical baseline at `92fe937a1f8c0f4bba4b52467f5674cc5c3cff09`. Reconstruct later evidence changes from run-19 through run-28 commit diffs and contemporaneous audit records, with provenance per cell. Validate all 2,925 expected records, seven fields, unique paths, exact path/size/blob SHA/classification/status preservation, and valid CSV quoting before replacing the current file. Do not restore the old snapshot wholesale or normalize contaminated cells heuristically.
54. **Runtime verification gate remains open.** Once an isolated read-only checkout and packaged application are available, record `better-sqlite3` version, SQLite `PRAGMA compile_options`, `PRAGMA foreign_keys`, and meeting deletion/cascade/vector results. No source remediation is justified by the currently available dependency documentation alone.

No repair authorized or applied. No manifest or application source file was changed in run 29.
