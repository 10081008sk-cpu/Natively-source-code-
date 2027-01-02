# Security and Bug Findings

This is the authoritative findings register for the Natively independent source audit.

## Evidence rules
A finding is **VERIFIED** only when current source at a recorded commit has been inspected and the behavior is supported by exact file/line or symbol evidence, with relevant data/control flow traced. Historical notes and search hits are leads, not proof. Never claim a vulnerability is exploitable without demonstrating the trust boundary and attacker-controlled input.

## Severity
- **Critical:** readily exploitable compromise, arbitrary code execution, or catastrophic data exposure.
- **High:** serious security/privacy compromise or core functionality failure with practical impact.
- **Medium:** meaningful but constrained security, reliability, or data-integrity issue.
- **Low:** limited impact, hardening, or edge-case defect.
- **Informational:** design concern, cleanup, or non-defect observation.

## Findings

| ID | Status | Severity | Subsystem | Affected path:symbol/lines | Evidence and reproduction | Impact | Confidence | Recommended direction |
|---|---|---|---|---|---|---|---|---|
| LEAD-001 | HISTORICAL_LEAD_UNVERIFIED | TBD | Licensing/entitlements | To re-locate | Prior conversation noted possible premium/licensing enforcement concerns; current source not yet re-verified. | Unknown until verified | Low | Trace entitlement checks across UI, IPC, and privileged operations. |
| LEAD-002 | HISTORICAL_LEAD_UNVERIFIED | TBD | Image preview/file access | To re-locate | Prior conversation noted possible arbitrary local-file access via image preview; current source not yet re-verified. | Potential local file disclosure | Low | Trace renderer input to preload/main handlers and filesystem reads. |
| LEAD-003 | HISTORICAL_LEAD_UNVERIFIED | TBD | Filesystem path validation | To re-locate | Prior conversation noted symlink validation weakness; current source not yet re-verified. | Potential path boundary escape | Low | Trace canonicalization, symlink resolution, allowed roots, and TOCTOU. |
| LEAD-004 | HISTORICAL_LEAD_UNVERIFIED | TBD | Custom provider networking | To re-locate | Prior conversation noted custom provider SSRF/URL-validation concerns; current source not yet re-verified. | Potential access to internal/local network | Low | Trace URL parsing, redirects, DNS/IP resolution, protocol restrictions, and request origin. |
| LEAD-005 | HISTORICAL_LEAD_UNVERIFIED | TBD | STT/legacy dependencies | To re-locate | Prior conversation noted Local Whisper remnants despite intended removal; current source/import report includes Whisper-named files/models as a lead. | Packaging, privacy, maintenance, or fallback-policy mismatch | Low | Inventory imports, runtime references, package dependencies, assets/models, workers, build scripts, and UI settings. |
| LEAD-006 | HISTORICAL_LEAD_UNVERIFIED | TBD | Sherpa STT | To re-locate | Prior conversation noted language selection and packaging inconsistencies. | Recognition and release reliability | Low | Trace settings to runtime/provider initialization and packaged resources. |

## Verified findings
No findings have yet been re-verified under the current tracker protocol. Promote a lead only after inspecting current source and recording evidence. Keep rejected leads with rationale rather than silently deleting them.


## Findings verified during audit run 1

### SEC-001 — Renderer-exposed arbitrary local file read through image preview
- Status: VERIFIED_CAPABILITY; severity: Medium; confidence: High for the unbounded read capability, conditional exploitability if untrusted renderer code executes.
- Source baseline: `7411883da6c8ae05ae56a07af6549dd632292969`.
- Evidence:
  - `electron/preload.ts:588`: exposes `getImagePreview(path)` to renderer and invokes `get-image-preview`.
  - `electron/ipcHandlers.ts:242-248`: handler accepts arbitrary `filepath` and passes it to AppState without canonical-path, allowlist, or sender/frame checks.
  - `electron/main.ts:3860-3862`: delegates directly to ScreenshotHelper.
  - `electron/ScreenshotHelper.ts:766-787`: checks existence, stats, reads the supplied path with `fs.promises.readFile`, and returns all bytes as a base64 data URL.
- Impact: a renderer compromise or script injection can request files readable by the application process, including files outside screenshot/userData folders. This is not evidence of a standalone remote exploit; renderer compromise is a precondition for abuse.
- Recommended direction: replace arbitrary paths with opaque screenshot IDs or enforce canonical realpath allowlists in main; validate sender WebContents/frame and reject non-image/oversized files. Review symlink and TOCTOU behavior.
- Reproduction status: source-level data flow confirmed; no runtime exploit test performed.

### STT-001 — Sherpa model package is missing a required decoder file
- Status: VERIFIED; severity: High for the imported source package's Sherpa feature; confidence: High.
- Source baseline: `7411883da6c8ae05ae56a07af6549dd632292969`.
- Evidence:
  - Import workflow `.github/workflows/import-release-source.yml` excludes archive files larger than 95 MiB.
  - `NATIVELY_IMPORT_REPORT.md` lists `Natively Source Code/resources/models/sherpa-multilingual-auto/base-decoder.int8.onnx` as SKIPPED: OVER 95 MiB, size 130,672,026 bytes.
  - Current Git tree has only `base-encoder.int8.onnx` (29,120,534 bytes), `base-tokens.txt` (816,730 bytes), and `silero_vad.onnx` (643,854 bytes) in this model directory; the decoder is absent.
  - `src/main/services/SherpaAutoService.ts:149-157` requires all four model files; `160-169` fails initialization when model dir is incomplete.
  - `electron/audio/SherpaSTT.ts:32-41` throws if service initialization fails.
- Impact: the imported source tree cannot initialize the expected Sherpa model from this resource directory. Package build copies `resources/models` as a whole (package.json extraResources), so the missing file also blocks the expected packaged model unless provisioned separately.
- Recommended direction: preserve large model assets using Git LFS or a checksum-verified release download/artifact flow; verify the actual packaged installer includes all four files. Do not commit a large binary blindly.
- Runtime verification: not run; source-level prerequisites establish the missing-file failure path.

### STT-002 — Sherpa failure automatically switches to Web Speech without visible notice and reports stale provider identity
- Status: VERIFIED; severity: High (privacy/consent and provider correctness); confidence: High for code path.
- Source baseline: `7411883da6c8ae05ae56a07af6549dd632292969`.
- Evidence:
  - `electron/main.ts:1211-1223`: Sherpa constructor failure is caught and `new WebSpeechSTT(...)` is selected; only `console.warn` reports fallback; `effectiveSttProvider` becomes `web-speech`.
  - `electron/audio/SherpaSTT.ts:32-41`: missing model makes constructor throw.
  - `electron/main.ts:1382-1391`: connected event reports `provider: sttProvider` rather than `effectiveSttProvider`.
  - `electron/audio/WebSpeechSTT.ts:79-128`: fallback creates a hidden BrowserWindow, constructs browser `SpeechRecognition`, and starts recognition; the supplied audio chunks are ignored by `write()` (61-63).
- Impact: selected offline Sherpa mode can become browser Web Speech without a visible fallback notification in the traced code path; status may continue to identify Sherpa. The exact network/data handling of Chromium's SpeechRecognition backend is not established by this source audit and must not be assumed.
- Requirement conflict: user specified that provider failure must either stop with a visible error or switch to Web Speech only with a clear notification; never silently switch.
- Recommended direction: default to stop-and-visible-error or implement an explicit user-configured fallback policy, surface the effective provider before recognition begins, and report the effective provider in all status events.
- Runtime verification: not run.

### REQ-001 — Local Whisper remains a selectable runtime provider despite the recorded removal requirement
- Status: VERIFIED_REQUIREMENT_MISMATCH; severity: Medium; confidence: High.
- Source baseline: `7411883da6c8ae05ae56a07af6549dd632292969`.
- Evidence: `electron/main.ts:388-405,1224-1243`; `electron/preload.ts:88-97,724-731`; `electron/services/CredentialsManager.ts:35-36,119-128,274-278`; `package.json:62-63,246,255`.
- Impact: Local Whisper remains reachable as a provider and remains included in dependency/package configuration. The user requirement recorded in project context was to remove Local Whisper dependencies, workers, model directories, and legacy paths while retaining Sherpa.
- Clarification: Sherpa-ONNX itself uses a Whisper architecture/model (`SherpaAutoService.ts:22-27,174-187`); this is distinct from the separate `local-whisper` provider. The scope of removal must preserve the Sherpa implementation if the intended decision is to remove only the standalone Local Whisper provider.
- Recommended direction: during repair planning, remove the standalone provider and its artifacts only after full cross-reference inventory; retain Sherpa-ONNX Whisper model assets if intended.

### REQ-002 — Sherpa adapter ignores configured recognition-language override
- Status: VERIFIED_REQUIREMENT_MISMATCH; severity: Medium; confidence: High.
- Source baseline: `7411883da6c8ae05ae56a07af6549dd632292969`.
- Evidence: `electron/main.ts:1108-1109,1211-1217,1251` obtains the configured language, creates Sherpa without passing it, and calls `setRecognitionLanguage`; `electron/audio/SherpaSTT.ts:89-91` implements that method as a no-op; `src/main/services/SherpaAutoService.ts:174-187` hardcodes empty Whisper language for auto-detection.
- Impact: the requested explicit English/Hindi/Marathi override is not applied by Sherpa; only automatic detection is configured in the recognizer.
- Recommended direction: thread the selected language into the shared recognizer safely, or explicitly expose/document auto-only behavior and update acceptance criteria.

### OBS-001 — License IPC is hardcoded to an unlocked build
- Status: VERIFIED_BEHAVIOR_POLICY_UNRESOLVED; severity: Informational pending product decision; confidence: High.
- Evidence: `electron/ipcHandlers.ts:97-114` always returns true/unlocked and ignores activation/deactivation.
- Impact: entitlement checks in this process cannot enforce a paid/free distinction. This may be intentional for this source build; do not classify as a vulnerability until product/licensing intent and server-side checks are traced.

## Open leads (not verified)
- LEAD-003 symlink/path canonicalization: analyze-image-file and delete-screenshot use lexical `path.resolve` containment checks; inspect downstream reads and symlink behavior before confirming.
- LEAD-004 custom provider SSRF: not yet traced.
- IPC sender/frame authorization and other privileged handler exposure: only partial review; no final conclusion yet.
- BrowserWindow navigation/window-open restrictions and explicit sandbox configuration: pending.


### STT-003 — Custom STT provider path is internally inconsistent and fails at construction
- Status: VERIFIED_SOURCE_DEFECT; severity: Medium; confidence: High.
- Source baseline: `d0d77a731fccea099deb88ac973c01ac2cfa437b` (unchanged application source).
- Evidence:
  - `electron/ipcHandlers.ts:1699-1705` accepts `custom-stt` in the set-stt-provider IPC signature and persists it via CredentialsManager.
  - `electron/main.ts:1182-1205` contains a custom-stt branch and reads the configured endpoint into `endpoint`, but constructs `new RestSTT(sttProvider, apiKey || '', modelOverride, region)` without passing `endpoint`.
  - `electron/audio/RestSTT.ts:19-33` defines RestSttProvider and PROVIDER_CONFIGS without a `custom-stt` entry.
  - `electron/audio/RestSTT.ts:147-156` invokes `PROVIDER_CONFIGS[provider](...)` directly. For `custom-stt`, that lookup is undefined and construction throws.
  - CredentialsManager's declared provider union/getter/setter at `electron/services/CredentialsManager.ts:36,119,274-277` also omit `custom-stt`, while IPC accepts it. Runtime validation of this union is not present in the inspected setter.
- Impact: the exposed custom STT selection/configuration path cannot successfully construct RestSTT for the custom provider value; configuration endpoint is read but unused.
- Recommended direction: implement a distinct validated custom endpoint config in RestSTT (with URL policy, auth-header handling and response extraction), or remove the dead option if unsupported. Align runtime validation and TypeScript unions.
- Runtime verification/typecheck: not run.

### SEC-002 — analyze-image-file lexical containment check does not resolve symlinks
- Status: VERIFIED_PATH_VALIDATION_GAP; severity: Medium; confidence: High for the missing canonicalization.
- Evidence:
  - `electron/ipcHandlers.ts:389-399` uses `path.resolve(filePath)` and a string-prefix check against userData, then passes the result to LLMHelper.
  - `electron/LLMHelper.ts:967-994` reads the path using `fs.promises.readFile` (and Sharp) without resolving a real path.
  - `electron/preload.ts:590` exposes this handler to renderer code.
- Impact: a symlink located beneath userData can resolve to a target outside userData; the lexical prefix test does not detect the target. The downstream file read follows the symlink. Cloud disclosure remains subject to the configured provider-data scope policy and selected provider.
- Reproduction status: source-level path flow confirmed; no filesystem exploit test performed.
- Recommended direction: resolve realpath, enforce canonical allowlisted root after resolution, guard symlink/TOCTOU, and validate sender/frame and image file type/size.

### STT-004 — Provider fallback policy is implicit and effective-provider status is stale
- Status: VERIFIED_REQUIREMENT_MISMATCH; severity: High for privacy/consent expectations; confidence: High.
- Evidence:
  - `electron/main.ts:1121-1180`: missing Natively, Deepgram, Soniox, ElevenLabs or OpenAI credentials can select GoogleSTT if Google credentials exist.
  - `electron/main.ts:1182-1209`: missing credentials for Groq/Azure/IBM can select WebSpeechSTT.
  - `electron/main.ts:1211-1223`: Sherpa initialization failure selects WebSpeechSTT.
  - `electron/main.ts:1382-1391`: connected status reports original `sttProvider`, not `effectiveSttProvider`.
  - `electron/audio/WebSpeechSTT.ts:79-128`: Web Speech runs in a hidden BrowserWindow and uses browser SpeechRecognition.
- Impact: configured STT selection can change automatically without a visible, pre-switch user notice; connected status may still identify the originally selected provider. Exact remote processing characteristics of browser SpeechRecognition are not proven by source inspection.
- Requirement conflict: user's stated policy requires explicit configurable behavior and a clear notice before Web Speech fallback; no silent provider switch.
- Recommended direction: centralize fallback policy; default to stop-and-error or require explicit opt-in to each fallback; broadcast effective provider and notice before any audio is sent to a different provider.

### NET-001 — User-defined provider endpoints have no inspected host/scheme allowlist
- Status: OPEN_THREAT_MODEL_REVIEW; severity: TBD; confidence: High that validation is absent in inspected call path, not that it is exploitable by an external attacker.
- Evidence: `electron/ipcHandlers.ts:1459-1484` validates custom-provider shape and requires `{{TEXT}}`, but does not validate the parsed destination; `electron/LLMHelper.ts:2076-2151` parses the saved cURL template and calls `fetch(url)`; `electron/ipcHandlers.ts:1792-1805` stores arbitrary OpenAI-compatible STT base URL; `OpenAIStreamingSTT.ts:28-36,131-142` derives REST endpoint by string concatenation.
- Impact: endpoints may target localhost/private networks or non-default schemes supported by the runtime. However, user-configured local/self-hosted endpoints are an intended feature, so this is not yet classified as a vulnerability.
- Next: establish whether custom profiles can be imported/synced/controlled by untrusted parties; inspect redirect handling, URL parsing, DNS rebinding and allowed local-provider cases.

### IPC-001 — Broad IPC handler surface lacks a common sender/frame authorization wrapper
- Status: OPEN_CHANNEL_BY_CHANNEL_REVIEW; severity: TBD.
- Evidence: `electron/ipcHandlers.ts:33-37` safeHandle directly registers ipcMain.handle; 269 safeHandle call sites were counted in the current file. Explicit sender WebContents checks are present in a small subset (e.g. lines 154-195); many handlers use ignored event parameters.
- Impact: authorization relies on individual handler implementation and window trust. A complete per-channel privilege inventory is required before deciding whether any exploitable channel is exposed.
- Next: classify every channel by privilege, renderer caller, allowed window/frame, input validation, and authorization.

### WIN-001 — Navigation/window-open policy not located in reviewed window helpers
- Status: OPEN_REVIEW.
- Evidence: launcher/overlay, settings, model-selector and cropper BrowserWindow helpers configure nodeIntegration=false and contextIsolation=true; targeted inspection did not find setWindowOpenHandler, will-navigate or will-redirect handlers in those files.
- Impact: if a privileged window can navigate to untrusted content, its preload bridge may be exposed to that content. No remote navigation exploit has been demonstrated.
- Next: search all BrowserWindow creation and app-wide webContents hooks, trace external-link handling, and test navigation behavior.


## Audit run 2 — renderer, tests, filesystem validation and custom STT bridge

### SEC-002 clarification — the realpath helper is bypassed and has a symlink fallback flaw
- Status: VERIFIED_PATH_VALIDATION_GAP; severity: Medium; confidence: High for source behavior.
- Source baseline: `92fe937a1f8c0f4bba4b52467f5674cc5c3cff09` (application source unchanged from `d0d77a731fccea099deb88ac973c01ac2cfa437b`).
- Evidence:
  - `electron/ipcHandlers.ts:388-403` handles `analyze-image-file` with a lexical `path.resolve` + prefix test and never calls `validateImagePath`.
  - `electron/utils/curlUtils.ts:289-321` calls `fs.realpathSync` but if the canonical path is outside the allowed root, it still accepts the original path when that original lexical path is under userData. A symlink inside userData pointing outside therefore passes the fallback check.
  - `electron/ipcHandlers.ts:242-248` `get-image-preview` accepts a renderer-supplied path and forwards it without any path validation.
  - `electron/ScreenshotHelper.ts:766-787` reads the path as supplied.
- Test review:
  - `electron/utils/__tests__/validateImagePath.test.mjs:24-78` tests traversal, outside roots and invalid values but contains no symlink-escape test.
  - `electron/services/__tests__/ImagePathValidation.test.mjs:14-166` is largely static source-text assertions; it does not execute a symlink test. Some regex logic is weak and can pass without proving the desired validation path.
- Impact: the shared helper's comment promises symlink protection but the original-path fallback defeats it for an existing symlink; two IPC paths also bypass the helper. SEC-001 remains the direct arbitrary image-preview read path; SEC-002 covers image-analysis path validation and the misleading helper.
- Runtime exploit reproduction not performed.

### STT-005 — Custom STT settings/test UI is not wired through the preload bridge
- Status: VERIFIED_INTEGRATION_DEFECT; severity: High for custom STT feature; confidence: High.
- Evidence:
  - `src/components/SettingsOverlay.tsx:767-792` calls `window.electronAPI.setCustomSttConfig`.
  - No `setCustomSttConfig` property or bridge mapping exists in `electron/preload.ts` (reviewed API interface and exposed object, lines 1-220 and 700-760); main does have `set-custom-stt-config` at `electron/ipcHandlers.ts:1719-1745`.
  - `src/components/SettingsOverlay.tsx:746-753` passes custom endpoint/model/payload configuration as the fourth argument to `testSttConnection`.
  - Preload's `testSttConnection` type/implementation at `electron/preload.ts:110,720` accepts/forwards only provider, key and region. Main handler accepts `extraParams` at `electron/ipcHandlers.ts:1924`; the fourth argument is discarded by the preload wrapper.
  - `electron/preload.ts:88,707` and `src/types/electron.d.ts:138` omit `custom-stt` from setSttProvider's declared provider union, while the Audio UI includes it at `SettingsOverlay.tsx:326,1441` and main IPC accepts it at `ipcHandlers.ts:1699`.
  - Main factory also fails to construct custom RestSTT (STT-003).
- Impact: Custom STT configuration save cannot invoke its main-process IPC handler through the exposed API; the connection test cannot send endpoint/model/payload settings; provider type contracts disagree across UI, preload, IPC and CredentialsManager.
- No runtime UI test or build was run.

### NET-001 update — SSRF helper exists but is not wired to custom provider fetch
- `electron/utils/curlUtils.ts:149-236` defines `validateUrlForSsrf`, but a repository search of the inspected source found only its definition and no call site.
- `electron/LLMHelper.ts:2086-2088,2111-2132` parses the saved custom cURL template, substitutes the URL and calls `fetch(url)` without invoking that helper or setting an explicit redirect policy. Default fetch redirect handling remains in effect.
- `src/components/settings/AIProvidersSettings.tsx:445-472` exposes explicit user-saved custom provider profiles. Local/self-hosted endpoints are intended, so do not label this an externally exploitable SSRF without a stronger threat model (e.g. untrusted imported/synced profiles, attacker-controlled profile writes, or remote control of config).
- The existing helper itself rejects loopback/private addresses and therefore cannot simply be applied wholesale without breaking supported local endpoints. Review allowlist/opt-in local exceptions, DNS resolution/rebinding and redirect destination validation in a future security pass.

### TEST-001 — tests inspected; no execution evidence
- Inspected `ImagePathValidation.test.mjs`, `validateImagePath.test.mjs`, `ProviderGatewayPolicy.test.mjs`, `LocalWhisperStopFlush.test.mjs`, `CredentialStorage.test.mjs`, `TrialIpcRedaction.test.mjs`, and `ExternalUrlIpc.test.mjs`.
- These files contain useful source assertions, but they do not prove the full runtime behavior. No test runner, build, typecheck or installer test was executed in this remote source review.


### IPC-001 update — preliminary handler authorization inventory
- Source baseline: `411840ec163449fd8d59952aec57a67a7d9cd927`.
- Corrected count: `electron/ipcHandlers.ts` contains **267** `safeHandle` registrations (the earlier note of 269 was an overcount and is superseded).
- `safeHandle` at `ipcHandlers.ts:33-37` only removes and registers the handler with `ipcMain.handle`; it does not validate sender WebContents, frame URL, origin or window role.
- Of 16 handlers whose callbacks accept an event parameter, only two explicit sender-to-window membership checks were identified: `update-content-dimensions` at `154-181` and `update-content-dimensions-centered` at `183-195`. The other event-parameter handlers inspected use sender primarily for streaming/progress replies, not authorization. Full 267-channel classification remains incomplete; do not infer every channel is exploitable.
- Additional IPC registrations are outside this wrapper: platform-conditional `stealth-tap:*` handlers in `electron/main.ts:423-450`, `get-ollama-models` in `main.ts:3531-3553`, and `forward-log-to-file` event listener in `ipcHandlers.ts:860-867`.
- `SafeIPC` registers `ipc:message`, `ipc:response`, and `ipc:port` listeners at `electron/main/SafeIPC.ts:92-107`, but no `new SafeIPC`/constructor use was found in main.ts. Active use is unverified; the alternate `electron/preload/index.ts` was not identified as the preload configured by active WindowHelper.
- Positive control: `open-external` at `ipcHandlers.ts:2773-2792` restricts destinations to a specific Gmail URL or the Apple system-preferences protocol; `ExternalUrlIpc.test.mjs:14-37` tests this handler's allowlist/logging behavior.
- Risk conclusion remains OPEN: authorization should be classified by each channel's capability, caller, sender window, payload and consequences. The wrapper's lack of a common guard is a design concern, not by itself proof that all handlers are vulnerable.


### IPC-001 — Revalidation of handler inventory
- **Status:** OPEN_DESIGN_REVIEW; no global vulnerability conclusion.
- **Count correction:** Current branch source contains 269 direct `safeHandle` invocations in `electron/ipcHandlers.ts` (258 double-quoted, 9 single-quoted, 2 multiline). The prior 267 count omitted the two multiline resize handlers.
- **Evidence:** `electron/ipcHandlers.ts:33-37` wrapper only removes/registers handlers; explicit sender-window checks at `154-195` are limited to the two resize channels. Direct channel samples show path operations, app/window controls, credentials, trial/profile, custom providers, audio, RAG, and code-execution capabilities; their complete caller and input-validation matrix is still being built.
- **Separate IPC surfaces:** `electron/CropperWindowHelper.ts:100-136` has two direct `ipcMain.on` listeners; `ipcHandlers.ts:860-867` has `forward-log-to-file`; `electron/main.ts:423-450` registers platform-conditional stealth-tap channels and `main.ts:3531-3553` registers Ollama discovery. Do not conflate these with the 269 safeHandle count.

### IPC-002 — Cropper selection events are not bound to the cropper sender
- **Status:** VERIFIED_AUTHORIZATION_GAP; **severity: Low** (active-selection interference / UI availability); **confidence: High** for the missing sender binding. Runtime reproduction not performed.
- **Evidence:**
  - `electron/CropperWindowHelper.ts:100-136` registers `cropper-confirmed` and `cropper-cancelled` listeners. The confirmation listener validates rectangle shape and screen bounds, and both listeners check active-selection state through `resolveCurrentSelection` / `rejectCurrentSelection`; neither verifies that `event.sender` is the active cropper window's `webContents`.
  - `electron/preload.ts:382-384,1438-1440` exposes `cropperConfirmed` and `cropperCancelled` on the shared `electronAPI` object. The active app uses this preload for multiple windows.
  - `src/App.tsx:43-52` conditionally renders the Cropper component for the cropper route, but the preload methods are not scoped to that route/window.
- **Impact:** A compromised or otherwise misbehaving renderer that has the shared preload API can submit an in-bounds rectangle or cancel an in-progress crop selection. The impact is limited to the cropper selection flow; this finding does not establish arbitrary file access or code execution.
- **Recommended direction:** Bind both events to the current cropper window's `webContents` (and expected frame/origin) before accepting a selection or cancellation. Add tests proving other renderer windows cannot complete/cancel a crop.


### INT-001 — Premium KnowledgeOrchestrator modules are absent from the tracked checkout
- **Status:** VERIFIED_MISSING_RUNTIME_DEPENDENCY; **severity:** Medium for feature availability; **confidence:** High that the expected files are absent from this branch's tracked tree. Whether this is an intentional premium distribution boundary is unresolved.
- **Evidence:**
  - `.gitmodules:1-3` declares a submodule at root path `premium` with URL `https://github.com/Natively-AI-assistant/natively-premium.git`.
  - The recursive tree for the current branch contains no root `premium/electron/knowledge/KnowledgeOrchestrator` or `KnowledgeDatabaseManager`; only `electron/premium/featureGate.ts` and `src/premium/index.tsx` are present.
  - `electron/main.ts:238-245` dynamically requires `../premium/electron/knowledge/KnowledgeOrchestrator` and `KnowledgeDatabaseManager`, then catches failure and logs that profile intelligence is disabled. `main.ts:805-817` only creates the orchestrator if both imported classes are available.
  - `package.json:39-60` lists `dist`, `dist-electron`, `native-module`, `package.json`, and `node_modules` as build files; it does not include a root `premium` directory.
  - Exposed profile handlers return “Knowledge engine not initialized” when the orchestrator is null (`electron/ipcHandlers.ts:3650-3655,3758-3763`).
- **Impact:** Profile Intelligence operations (resume/JD ingestion, profile mode, company research and negotiation) are unavailable in the tracked checkout unless the missing module is supplied externally by a build/release step not evidenced here.
- **Recommended direction:** Confirm whether the premium submodule is intentionally excluded. If required, restore a pinned submodule revision and include it in the build/package; if intentionally excluded, disable or clearly scope the profile UI/API. Do not modify source during audit.
- **Validation:** Source/tree evidence only; no build or runtime test was run.

### RAG cross-window cancellation — open IPC-001 design review
- `electron/ipcHandlers.ts:3587-3600` cancels entries in a process-global `activeRAGQueries` map using only `meetingId` or a global key; it does not associate a query with its initiating `webContents`. The API is exposed through `preload.ts:1242`.
- This can allow one renderer window to cancel another window's RAG stream for the same meeting. Because the app is local/single-user and global search is intentionally available, this is recorded as a cross-window state-isolation concern, not a cross-user data exposure or confirmed security vulnerability.


### AUD-001 — Native audio ring-buffer overflow is not surfaced (open reliability review)
- **Status:** OPEN_RELIABILITY_REVIEW; **severity:** Low/Medium pending load evidence; **confidence:** High that producer return values are not surfaced in the inspected paths, but no overflow event has been reproduced.
- **Evidence:**
  - `native-module/src/audio_config.rs:36-48` sets 32,768-sample ring buffers and 3-frame batching with a 100ms flush timeout.
  - `native-module/src/microphone.rs:233-234,354-376` uses the ring buffer; CPAL callback ignores `try_push` results.
  - `native-module/src/speaker/windows.rs:111-112,271-273` uses the 32,768-sample ring and ignores the result of `push_slice`.
  - `native-module/src/speaker/core_audio.rs:112-113,200-213` and `native-module/src/speaker/sck.rs:211-212` use 131,072-sample rings and do not surface push/overflow outcomes.
- **Impact:** If the DSP consumer falls behind and a ring fills, incoming audio may be dropped without an explicit counter or UI/log signal. The ring capacities and 5ms consumer polling provide headroom; actual loss is unproven.
- **Recommended validation:** stress the capture consumer under CPU load, measure overflow/drop counts and end-to-end STT continuity on Windows 10 low-spec hardware; decide whether to add bounded overflow telemetry or adjust capacity/policy. No fix is authorized or applied.


### AUD-002 — Microphone recovery reattaches an incomplete audio-processing path
- **Status:** VERIFIED_CODE_PATH_DEFECT; **severity:** Medium (conditional functional regression after microphone capture error); **confidence:** High from direct source comparison. Runtime reproduction and platform tests were not run.
- **Evidence:**
  - The normal microphone path in `electron/main.ts:1636-1720` applies optional microphone noise suppression, routes microphone audio to the interviewer STT channel in Mock Interview Mode, and suppresses user-channel writes in Only Interviewer Mode. It also maintains the zero-fill watchdog and capture diagnostics.
  - The microphone recovery path in `electron/main.ts:2586-2644` recreates the capture and manually attaches only `data`, `sample_rate_changed`, `speech_ended`, and error-recovery listeners. Its data callback writes the raw chunk directly to `googleSTT_User`.
  - Consequently, after a microphone capture error and successful recreation, the replacement capture no longer follows the same routing/processing rules as the normal `wireMicCapture` path: Mock Interview Mode may stop feeding the interviewer STT channel; Only Interviewer Mode may begin feeding user STT; configured mic noise suppression is bypassed; and the replacement instance lacks the standard no-chunks/zero-fill watchdog and normal chunk diagnostics.
- **Impact:** A transient microphone device failure can change transcription behavior for the remainder of the meeting even though the recovery log reports success. The precise user-visible effect depends on active mode and noise-cancellation setting.
- **Recommended direction:** Reuse the shared `wireMicCapture` method when wiring a recovered capture, rather than maintaining a second hand-written subset of listeners. Before any repair, add regression tests covering normal and post-recovery behavior in Mock Interview Mode, Only Interviewer Mode, noise cancellation on/off, and watchdog reporting. No source change was made.
- **Validation limits:** Static source comparison only; no runtime reproduction, unit test, build, or Windows hardware test was performed.


### REQ-003 — Sherpa initialization failure unconditionally switches to Web Speech
- **Status:** VERIFIED_REQUIREMENT_MISMATCH; **severity:** Medium; **confidence:** High for the inspected factory path.
- **Evidence:** `electron/main.ts:1211-1223` constructs `SherpaSTT`; if its constructor throws because the native addon/model is unavailable, the catch block unconditionally constructs `WebSpeechSTT` and sets `effectiveSttProvider = 'web-speech'`. The branch logs a console warning but contains no explicit user-facing fallback-policy choice or immediate fallback notification. The inspected `CredentialsManager.ts:35-36,119-128,274-278` persists the selected provider/language, while this factory path does not consult a Sherpa-failure policy.
- **Impact:** Selecting offline Sherpa can switch transcription to browser Web Speech when initialization fails, changing the processing path and potentially sending audio to a different service/runtime than expected. This conflicts with the requirement that fallback behavior be explicitly chosen and clearly disclosed.
- **Recommended direction:** Persist an explicit policy: stop and surface an error, or switch to Web Speech with an immediate visible notification and effective-provider state update. No source change was made.
- **Validation limits:** Static source trace only; no runtime test of missing native module/model.

### REST-001 — REST STT flush discards a final buffer below the minimum upload size
- **Status:** VERIFIED_CODE_PATH_DEFECT; **severity:** Low; **confidence:** High for the buffer-threshold path.
- **Evidence:** `RestSTT.ts:119-120` sets `MIN_BUFFER_BYTES = 4000`. `stop()` marks the provider inactive and calls `flushAndUpload()` (`223-236`); `finalize()` also calls it (`259-263`). But `flushAndUpload()` returns immediately when `totalBufferedBytes < MIN_BUFFER_BYTES` (`268-270`), before copying or clearing the chunks. A later `start()` resets the buffer (`209-211`), discarding the residual data.
- **Impact:** A short final phrase may be omitted when the REST provider's remaining PCM buffer is below 4,000 bytes at meeting stop. The duration represented depends on sample rate and channel count.
- **Recommended direction:** On terminal finalize/stop, upload any non-empty valid PCM buffer (or merge it with the preceding buffer); retain the threshold only for ordinary streaming flushes. Add tests for below-threshold final buffers and stop-during-upload queueing. No source change was made.
- **Validation limits:** Static source trace only; no provider API call or test was run.


### STT-006 — Speechmatics is offered as a provider but is not wired into the runtime provider factory
- **Status:** VERIFIED_FEATURE_WIRING_GAP; **severity:** Medium (selected provider is not used); **confidence:** High for the tracked branch.
- **Evidence:**
  - `src/config/stt.constants.ts:8,123-137` declares `speechmatics` in `SttProviderId` and `STT_PROVIDERS`, making it an advertised provider option.
  - `electron/services/CredentialsManager.ts:35-36,119-128,274-278` includes `speechmatics` in the persisted provider type and getter/setter union.
  - The active `electron/main.ts` factory handles `groq`, `azure`, `ibmwatson`, and `custom-stt` in its REST branch (`1175-1210`), but has no `speechmatics` branch. It then reaches the unknown-provider fallback, which calls `_safeGoogleSTT` (`1228-1235` and `1100-1104`).
  - The tracked source tree contains no Speechmatics-specific STT provider implementation. The Speechmatics conditional inside `RestSTT.ts` only adds a request form field if a configured endpoint contains that string; it does not add Speechmatics to the provider union/config map.
- **Impact:** Selecting Speechmatics does not create a Speechmatics connection. It instead attempts Google STT (or fails if Google credentials are unavailable), so the effective provider differs from the selected provider.
- **Recommended direction:** Either implement and wire Speechmatics end-to-end (credentials, provider config/transport, runtime factory, status reporting and tests), or remove/disable the advertised option until it is supported. No source change was made.
- **Validation limits:** Static source/tree inspection only; no UI selection, build, or live provider test was run.


### STT-007 — ElevenLabs streaming STT can discard buffered audio on stop during disconnect (static finding)
- **Status:** VERIFIED_CONDITIONAL_DATA_LOSS; **severity:** Low/Medium; **confidence:** High for the inspected control flow; no runtime reproduction.
- **Evidence:** `electron/audio/ElevenLabsStreamingSTT.ts:115-137` returns from `finalize()` unless the socket is OPEN and the session is ready. Audio received while disconnected/not session-ready is queued in `buffer` at lines 150-164; connected audio below the 4,000-sample send threshold remains in `pcmAccumulator` at lines 190-220. `stop()` at lines 87-112 clears both `buffer` and `pcmAccumulator` without draining them.
- **Caller/lifecycle:** `electron/main.ts:1156-1165` constructs this provider for the ElevenLabs selection. The meeting-stop path calls `finalize()` at `main.ts:3020-3021`, waits a fixed 250ms, then calls `stop()` at approximately `main.ts:3045`; it does not retry finalization or wait for a disconnected WebSocket to become session-ready.
- **Impact/conditions:** If Stop occurs while the WebSocket is connecting/reconnecting or not yet session-ready, pending audio can be discarded instead of transmitted. Even with an open session, a final sub-threshold accumulator can be lost if finalization is not accepted. This is conditional transcription loss during network/session interruption, not a security exposure.
- **Recommended direction:** Add an explicit drain/flush completion contract that handles disconnected state (bounded retry or explicit dropped-audio status) and make meeting teardown await it within a bounded deadline. Add deterministic tests for stop-before-session-start, stop-during-reconnect, and a sub-threshold final chunk.
- **Validation limits:** Static inspection only. No ElevenLabs integration test, mocked WebSocket lifecycle test, build, or runtime network test was run. No source change was made.



### REST-002 — Persisted Groq model override is lost when recognition language is applied
- Status: VERIFIED_SOURCE_DEFECT; severity: Low/Medium (configured model choice is silently ignored); confidence: High for the inspected construction path.
- Evidence:
  - electron/audio/RestSTT.ts:147-156 constructs the provider config and applies modelOverride to this.config.model.
  - electron/audio/RestSTT.ts:188-191 implements setRecognitionLanguage by replacing the entire config with PROVIDER_CONFIGS[this.provider](this.apiKey, this.region, key); it does not reapply or retain the model override.
  - electron/main.ts:1182-1191,1203-1205,1251 reads the persisted Groq model, passes it as the constructor override, then unconditionally calls stt.setRecognitionLanguage(sttLanguage) before returning the provider.
  - CredentialsManager exposes persisted getGroqSttModel(), and the Settings UI loads/saves the selected Groq model.
- Impact: The selected Groq transcription model is replaced by the default whisper-large-v3-turbo during provider initialization, even though settings retain the user's chosen model. The same reset can occur after setApiKey rebuilds the config.
- Recommended direction: Keep model override as provider instance state and apply it whenever the provider config is rebuilt; add a deterministic test asserting selected model survives language changes and API-key rotation.
- Validation limits: Static cross-file trace only. No test, typecheck, build, or live Groq request was run. No source change was made.


## NET-002 — Custom OpenAI-compatible STT endpoint destination is not constrained
- **Status:** Verified source-level validation gap; exploitability conditional.
- **Severity:** Medium (provisional; depends on renderer/IPC and settings trust boundary).
- **Evidence:** `electron/audio/OpenAIStreamingSTT.ts`: `deriveRestEndpoint`, constructor, REST upload path; `electron/audio/dnsHelpers.ts`: `streamingStttWsOptions` applies only to WebSocket creation; `electron/main.ts`: OpenAI STT factory reads `getOpenAiSttBaseUrl()`; `electron/ipcHandlers.ts`: `set-openai-stt-base-url` persists supplied URL and reconfigures provider without visible validation.
- **Behavior:** A configured base URL is concatenated into the REST transcription endpoint and used by axios. The custom REST path does not use the IPv4-only lookup helper or a private-address/destination policy. Audio and the configured bearer credential are sent to the destination. Custom/self-hosted endpoints are an intentional feature, so private/local destinations cannot simply be prohibited without a documented allowlist/consent policy.
- **Exploitability / confidence:** High confidence in the missing validation at this call path; no live request or remote exploit demonstrated. Requires attacker influence over the saved endpoint or access to the relevant settings/IPC capability. Redirect target handling and whether credentials are forwarded across redirects remain unresolved.
- **Recommendation:** Validate scheme/host and resolved destination at connection time; explicitly model approved loopback/private self-hosted endpoints; pin validated DNS results for the request; disable redirects by default or validate every redirect hop and strip credentials on origin changes; add tests for IPv4/IPv6, IPv4-mapped IPv6, alternate numeric forms, DNS rebinding, redirect-to-private, and auth-header leakage.

## NET-003 — Custom LLM provider paths bypass existing SSRF helper
- **Status:** Verified inconsistent enforcement; conditional exploitability.
- **Severity:** Medium (provisional).
- **Evidence:** `electron/LLMHelper.ts`: `chatWithCurl` validates the interpolated URL using `validateUrlForSsrf` before axios; `executeCustomProvider` interpolates URL and invokes global `fetch` directly; `streamWithCustom` separately interpolates URL and invokes global `fetch` directly. `electron/utils/curlUtils.ts`: `validateUrlForSsrf` checks URL syntax, selected literal host patterns and HTTPS but performs no DNS resolution/pinning and no redirect-hop validation.
- **Impact:** The two active custom-provider paths do not receive even the existing literal-URL checks. Default fetch redirect behavior can also move a validated initial request to a different destination unless redirect handling is explicitly constrained. User-configured custom providers are intentional; determine which principals can create/import/select them and whether renderer compromise is in scope before final severity.
- **Recommendation:** Centralize all outbound provider requests behind one validated transport; enforce protocol/host policy after interpolation and at every redirect; resolve and pin destination IPs; preserve deliberate local-provider support through explicit opt-in; add tests for redirect and DNS rebinding cases. Do not treat the helper's current IPv4 string checks as complete SSRF protection.


## Audit run 12 evidence refinement — 2026-12-16

### NET-002 — Custom OpenAI-compatible STT REST endpoint (refined)
- Current source HEAD: `e28476ffbeb21698f44a8eaa726e90ba803cc84d`.
- Evidence: `electron/audio/OpenAIStreamingSTT.ts` symbols `deriveRestEndpoint()` and `_restUpload()`; custom REST call uses Axios multipart upload, adds `Authorization: Bearer <apiKey>`, and sets a 30-second timeout. It does not apply the WebSocket-only `streamingStttWsOptions` resolver or an explicit destination validation step.
- Configuration flow: `electron/preload.ts` exposes `setOpenAiSttBaseUrl`; `electron/ipcHandlers.ts` handles `set-openai-stt-base-url` and persists via `CredentialsManager.setOpenAiSttBaseUrl()`, then reconfigures the active STT pipeline. Setter does not validate URL syntax/scheme/host in the inspected path.
- Impact: configured audio and bearer credential are sent to the selected endpoint. Since self-hosted/private endpoints are an intended feature, this is a conditional endpoint trust-boundary issue, not proof of remotely exploitable SSRF. Redirect/DNS/IPv6 behavior remains unresolved; do not assert credential forwarding across redirects without adapter-level evidence.

### NET-003 — Custom LLM provider URL validation gap (refined)
- Evidence: `electron/LLMHelper.ts`, `executeCustomProvider()` and `streamWithCustom()`: both interpolate the configured cURL template URL and issue global `fetch` without calling `validateUrlForSsrf`. `chatWithCurl()` separately validates the substituted URL before Axios.
- `electron/ipcHandlers.ts` save-custom-provider handler checks object shape and `{{TEXT}}` presence, not URL/destination policy; switch handler retrieves saved provider by ID and activates it in LLMHelper.
- The current validator in `electron/utils/curlUtils.ts` checks literal host patterns and protocol/path strings only; no DNS resolution/pinning or redirect-hop policy was found in the inspected helper. Intentional localhost/LAN endpoints mean policy must distinguish explicitly trusted local providers from untrusted imported/configured destinations.
- Tests: `electron/services/__tests__/SsrfProtection.test.mjs` statically checks `chatWithCurl`/helper text patterns only; it does not cover the two unvalidated methods, STT REST, redirects or DNS rebinding. Tests were not executed.

### STT-005 / STT-003 — Custom STT UI and persistence bridge (refined)
- Evidence: `src/components/SettingsOverlay.tsx`, `handleCustomSttSave()` calls optional `window.electronAPI.setCustomSttConfig`; `electron/preload.ts` has no corresponding exposed property or IPC wrapper. The SettingsOverlay test passes a fourth custom endpoint/options argument to `testSttConnection`, while the preload method signature and invocation forward only three arguments.
- `electron/ipcHandlers.ts` does register `set-custom-stt-config`, but calls six `setCustomStt*` methods absent from the inspected complete `electron/services/CredentialsManager.ts`; no customStt fields appear in its `StoredCredentials` interface. The handler catches exceptions and returns `success:false`. The IPC set-provider union includes `custom-stt`, but the CredentialsManager setter union does not.
- This is a source-level broken bridge/configuration mismatch. No runtime or typecheck was performed; exact compiler/runtime effects beyond the missing method invocation are not claimed.

### IPC-001 — Shared sender authorization wrapper (additional evidence)
- `electron/ipcHandlers.ts` local `safeHandle` wrapper removes an existing handler and calls `ipcMain.handle(channel, listener)`; it does not apply common `event.sender`, frame URL, or owning BrowserWindow authorization. A small number of individual handlers may enforce their own checks; all 269-channel authorization decisions remain to be inventoried individually. This is not, by itself, proof that every channel is remotely reachable or exploitable.



## Run 13 re-verification addendum — 2026-12-17

### STT-003 / STT-005 — Custom STT bridge and runtime factory remain disconnected
- Status: VERIFIED_SOURCE_DEFECT; high confidence for the inspected path; runtime/typecheck not executed.
- Evidence: src/components/SettingsOverlay.tsx:746-779 calls testSttConnection with a fourth configuration object and optionally calls setCustomSttConfig. electron/preload.ts:110,720 declares/implements neither setCustomSttConfig nor custom-stt in the test provider union, and forwards only three arguments. electron/ipcHandlers.ts:1719-1745 calls custom STT methods on CredentialsManager; current electron/services/CredentialsManager.ts:25-58 has no custom STT fields and the full file contains none of the called custom STT getter/setter identifiers. Main calls missing getters at electron/main.ts:1197-1203; it reads endpoint but omits it from new RestSTT(sttProvider, apiKey || '', modelOverride, region) at 1205. electron/audio/RestSTT.ts:16-24 restricts provider union/config map to groq/openai/elevenlabs/azure/ibmwatson; constructor indexes that map at 147-156. Selecting custom-stt therefore cannot successfully construct the declared REST provider in this source snapshot.
- Impact: Custom STT UI save/test and runtime selection are not a complete functioning feature. Renderer save resolves to undefined because the preload method is absent; direct IPC save/test calls reach nonexistent CredentialManager methods; if main factory reaches RestSTT with custom-stt, its config factory lookup is undefined. The test endpoint supplied by UI is also dropped at preload.
- Remediation direction: treat as one coordinated feature-slice decision: either implement typed credential schema/accessors, preload bridge, IPC contract, custom REST transport config and endpoint wiring together, or explicitly scope the feature as unavailable. Add renderer-preload-main-CredentialsManager-factory integration tests before marking resolved.

### NET-002 — Axios redirect credential behavior narrowed, destination safety still open
- Status: VERIFIED_DESTINATION_POLICY_GAP; cross-origin credential-forwarding concern narrowed by dependency source.
- Evidence: repository lockfile resolves Axios 1.21.0. Axios upstream tag v1.21.0 Node adapter installs beforeRedirect: dispatchBeforeRedirect in lib/adapters/http.js (around line 1082); dispatchBeforeRedirect removes Authorization and Cookie headers when redirect origin differs (around line 300). The custom STT Axios upload still has no explicit maxRedirects: 0, same-origin redirect restriction, per-hop host/IP validation or DNS pinning. Cross-origin header stripping reduces credential leakage but does not prevent a redirect to an internal/private destination. No live request was run.
- Required validation: inspect exact installed package artifact if available in build environment, confirm resolved follow-redirects version, test same-origin and cross-origin redirects, and test redirect-to-loopback/private IPv4/IPv6 plus DNS rebinding. Do not claim Axios forwards Authorization cross-origin based on the current inspected adapter source.


## Run 14 re-verification addendum — 2026-12-18

### IPC-001 — Shared preload and missing per-channel sender/frame authorization (refined)
- **Status:** VERIFIED_AUTHORIZATION_GAP; exploitability depends on renderer compromise/window trust model; no cross-window exploit reproduced.
- **Evidence:** `electron/ipcHandlers.ts:34-37` defines `safeHandle` as remove/register only. Inspected handlers `get-custom-providers` 1444, `save-custom-provider` 1459, `switch-to-custom-provider` 1504, `switch-to-curl-provider` 1566, `get-stored-credentials` 1589, `set-custom-stt-config` 1719, and `test-stt-connection` 1924 use no sender/frame guard (most ignore the event parameter). The active launcher/overlay, settings, model-selector and cropper helpers all load the same `preload.js`: `WindowHelper.ts:208-224,359-380`; `SettingsWindowHelper.ts:180-210`; `ModelSelectorWindowHelper.ts:137-180`; `CropperWindowHelper.ts:422-437`. Each window therefore receives the same exposed API surface. The inspected helpers set `nodeIntegration:false` and `contextIsolation:true`, which are positive controls, but do not provide channel-level sender authorization.
- **Impact:** A renderer context that is compromised or unintentionally navigated may have access to privileged APIs beyond its intended window role, including provider configuration changes, credential metadata, STT configuration and custom-provider activation. This is a trust-boundary weakness, not proof that a remote attacker can reach those APIs.
- **Required follow-up:** Complete per-channel caller/window matrix; inspect all navigation, frame and permission paths; only then determine severity and whether capability separation or targeted sender/frame checks are appropriate.

### IPC-002 — Cropper events are not bound to cropper webContents (refined)
- **Status:** VERIFIED_SOURCE_GAP; low severity for selection integrity/availability; runtime exploitability not tested.
- **Evidence:** `electron/CropperWindowHelper.ts:106-135`: `confirmedListener(event,bounds)` validates rectangle structure and bounds but never compares `event.sender` with `this.cropperWindow?.webContents`; `cancelledListener` accepts no event argument and always rejects the active selection. Both are registered using `ipcMain.on`. Active preload exposes `cropperConfirmed` and `cropperCancelled` and the same preload path is used by all active BrowserWindows.
- **Impact:** Another renderer using the shared preload can potentially submit a crop rectangle or cancel an in-progress cropper selection. This does not establish arbitrary file access or screen capture outside the cropper's existing permission model.

### STT-003 / STT-005 — Credential schema mismatch independently reconfirmed
- **Evidence:** `CredentialsManager.ts:25-58` StoredCredentials and `119-128,274-278` provider getter/setter unions omit custom STT fields/provider. Nevertheless `ipcHandlers.ts:1589-1644` reads customStt fields from the credentials object; `1719-1745` invokes six missing setter methods; and `1924+` custom-stt test branch invokes missing getters. This makes the prior feature-slice finding stronger; typecheck/runtime behavior remains untested.

### NET-003 — Custom provider save/switch IPC caller boundary (additional evidence)
- **Evidence:** `ipcHandlers.ts:1444-1578` exposes get/save/delete/switch custom/cURL provider handlers. Save validates basic shape and prompt placeholder but not URL/destination. Switch resolves the provider by renderer-supplied ID and activates it in LLMHelper. These handlers do not inspect event.sender/frame. Preload exposes save/get/delete methods. The exact renderer switching call path was not found in the inspected preload API, so caller mapping remains open; do not infer reachability beyond the exposed methods.


## Audit run 15 — screenshot and file IPC re-verification (2026-12-19)

### SEC-001 / SEC-002 — path-capability clarification
- `electron/ipcHandlers.ts:242-248`: `get-image-preview` accepts a renderer-provided path and calls `appState.getImagePreview(filepath)` without path validation or sender/frame authorization.
- `electron/ScreenshotHelper.ts` `getImagePreview` (current method, previously mapped at lines 766-787) uses `existsSync`, `stat`, then `readFile` and returns file bytes as a base64 PNG data URL. This confirms the preview path is a local-file read sink.
- `electron/ipcHandlers.ts:389-399`: `analyze-image-file` uses `path.resolve` and a lexical `startsWith(userDataDir + path.sep)` test, then passes the path to `LLMHelper.analyzeImageFiles`. `LLMHelper.ts` `analyzeImageFiles` routes paths to `generateWithVisionFallback`; provider/image processing uses filesystem reads (including `processImage`). A symlink or symlinked parent under userData can make a lexically in-root path resolve outside; this is a conditional local-file exposure, not a demonstrated remote exploit.
- `electron/ipcHandlers.ts:203-212`: `delete-screenshot` applies the same lexical prefix check and delegates to `ScreenshotHelper.deleteScreenshot`, which calls `fs.promises.unlink(path)`. A final-component symlink is unlinked itself, while a symlink in a parent component can redirect the unlink to a different directory entry; do not conflate those cases. No filesystem exploit test was run.
- Correction: `electron/utils/curlUtils.ts` `validateImagePath` resolves existing paths with `fs.realpathSync` and checks the resolved path against allowed roots. A successful resolution outside the roots is rejected. Historical text claiming that a successful outside realpath is accepted was inaccurate. The exposed IPC handlers above do not call this helper; the bypass at the enforcement point is the confirmed gap. The helper's lexical fallback occurs only when realpath throws and requires separate error/race analysis.
- No renderer sender/frame authorization is performed in the three inspected handlers. `safeHandle` at `ipcHandlers.ts:33-37` only registers the callback.

### IPC-002 — cropper event sender binding
- Renderer caller confirmed in `src/components/Cropper.tsx`: selection completion calls `electronAPI.cropperConfirmed(bounds)`; Escape calls `electronAPI.cropperCancelled()`.
- `electron/preload.ts` exposes these as `ipcRenderer.send` wrappers without per-window scoping.
- `electron/CropperWindowHelper.ts:106-135` process-wide listeners validate rectangle structure/bounds for confirm but do not compare `event.sender` to the active cropper webContents; cancel ignores sender. Static cross-window interference risk remains; no runtime test.

These are source-level findings. No test, build, typecheck, live exploit, or Windows validation was performed.


## Audit run 16 refinement — screenshot caller and queue ownership (2026-12-20)

### SEC-001 — Raw preview path versus main-owned capture
- `preload.ts:57-60,588-590` exposes `getImagePreview(path)` and `analyzeImageFile(path)`; capture APIs at `preload.ts:45-47,451-480` use main-owned capture. `ipcHandlers.ts:242-248` accepts arbitrary path for preview; ScreenshotHelper performs exists/stat/readFile and returns complete contents as base64. No visible byte limit or image-signature check in the inspected method.
- `ScreenshotItem.tsx` renders `screenshot.preview` and invokes `onDelete(index)`; `ScreenshotQueue.tsx` passes preview/path/index but has no direct preview/delete IPC. Parent callback and exhaustive renderer call sites remain unresolved. Shared preload exposure is confirmed, but normal UI use of the raw path API is not established.
- Normal capture handlers create UUID paths in app-owned screenshot directories, obtain preview in main, and return path+preview. `get-screenshots` builds previews from internal queues. This is a positive control and safer existing flow.
- Impact: compromised/untrusted renderer with shared preload may read a local file; unbounded read/base64 also creates memory pressure. No runtime exploit/read demonstrated.

### SEC-002 — Delete/analysis ownership
- `delete-screenshot` at `ipcHandlers.ts:203-212` performs lexical userData containment but no membership check against ScreenshotHelper queues. Final-component symlink unlink differs from traversal through symlinked parent; parent symlink and TOCTOU not tested.
- `analyze-image-file` at `ipcHandlers.ts:389-399` applies lexical containment and passes path to vision processing; it does not invoke canonical `validateImagePath`.
- Internal `clearQueues` only unlinks paths in the two app-maintained queues; public delete IPC accepts any lexical userData path.

### Test coverage
- `validateImagePath.test.mjs` checks traversal/common outside paths but not real symlinked parents or TOCTOU.
- `ImagePathValidation.test.mjs` is largely source-regex inspection; a permissive fallback can count absence of traversal syntax as validation evidence. Not executed.
- Add executable tests for queue-owned preview, arbitrary path rejection, size/type limits, queue-ID deletion, parent/final symlink, replacement race, analyze canonicalization and sender/frame authorization.
No runtime exploit, tests, typecheck or build performed.

## Audit run 17 — renderer screenshot caller refinement (2026-12-21)
- NativelyInterface.tsx:852-875 (handleCodingHelp) calls captureAndProcessScreenshot and consumes its returned path/preview; getImagePreview(path) is fallback only when returned preview is absent. This ordinary call uses a path returned by main.
- No direct analyzeImageFile, deleteScreenshot, getScreenshots, ScreenshotQueue, or onDeleteScreenshot references in NativelyInterface.tsx; App.tsx also has no screenshot queue reference. Global absence is not established; parent callback remains unresolved.
- Raw path APIs remain exposed in shared preload. get-image-preview passes path to ScreenshotHelper; analyze/delete handlers apply lexical userData checks. ScreenshotHelper reads the full file and returns PNG-labelled data without visible byte/signature validation.
- SEC-001/SEC-002 remain open. No runtime exploit or test performed.

## Audit run 18 — screenshot queue parent and reachability refinement (2026-12-22)
- **Renderer parent:** `src/_pages/Queue.tsx:3` imports ScreenshotQueue. `Queue.tsx:48-64` loads screenshots via getScreenshots; `75-92` defines handleDeleteScreenshot and invokes deleteScreenshot(path). The component's returned JSX at `311-475` never renders ScreenshotQueue; the imported symbol has no use beyond line 3, and handleDeleteScreenshot is not passed or called elsewhere in this file. This means the ScreenshotQueue/ScreenshotItem delete button chain is not wired from this page. Do not describe this as a demonstrated active UI exploit.
- **Component chain:** `ScreenshotQueue.tsx:9-35` maps screenshots to ScreenshotItem and passes onDeleteScreenshot(index); `ScreenshotItem.tsx:10-25,48-58` calls onDelete(index) on the delete button. This chain works if a parent mounts it, but no active mount was established in this run.
- **Current actual use:** `Queue.tsx:48-64` invokes getScreenshots; `Queue.tsx:239-270` uses the returned queue paths for streamGeminiChat. `NativelyInterface.tsx:852-875` uses captureAndProcessScreenshot and calls getImagePreview only if the main-returned preview is absent. No direct analyzeImageFile call was found in these inspected renderer files. Repository-wide absence is not claimed.
- **IPC exposure remains:** preload exposes getScreenshots/deleteScreenshot at 456-459 and getImagePreview/analyzeImageFile at 588-590. IPC handlers at 203-248 and 389-399 do not validate event.sender/main-frame identity. get-image-preview forwards a caller path to ScreenshotHelper; analyze/delete apply lexical userData checks. ScreenshotHelper's getImagePreview reads the full file and labels it image/png without visible size/signature validation.
- **Severity/reachability refinement:** SEC-001 remains a local-file read capability available to renderer contexts sharing preload, but normal NativelyInterface call supplies a main-generated screenshot path. The Queue page's deletion function is presently not connected to its imported queue component. Exploitability depends on another caller or compromised renderer; no runtime reproduction was performed.
- **No tests executed.** Existing screenshot tests remain inspected-only; symlink, oversized file, unauthorized sender and queue-membership behavior are untested.


## Run 19 evidence refinement — renderer reachability and IPC denominator (2026-12-23)

### SEC-001 — Reachability refinement (not a new finding)
- Current branch: `05df69b68f6d67dfb5caba43e3a464eb856bbe14` at run start.
- `src/App.tsx:29-43,475-535` selects Cropper/Settings/ModelSelector/Overlay/Launcher roots; it does not import or render `src/_pages/Queue.tsx`.
- Full `src/components/Launcher.tsx` (1,208 lines) contains no Queue/ScreenshotQueue reference and no screenshot path API calls.
- `src/components/NativelyInterface.tsx:859` calls `getImagePreview(path)` only as a fallback when the main-owned capture result lacks a preview; the path is returned by `captureAndProcessScreenshot()` in the inspected caller.
- `src/_pages/Queue.tsx:52,79` contains getScreenshots/deleteScreenshot calls, but the page is not mounted by inspected App/Launcher roots; its ScreenshotQueue import is unused and deletion callback is not wired. This narrows practical reachability for that page but does not remove the shared-preload capability.
- No analyzeImageFile caller found in the inspected App, Launcher, NativelyInterface, Queue, ScreenshotQueue or ScreenshotItem files. Global caller absence is unproven because branch-capable code search is unavailable.

### IPC-001 — Handler inventory denominator verified
- `electron/ipcHandlers.ts:34-37`: safeHandle only removes and registers handlers; no shared sender/frame policy.
- Full current file has 4,702 lines and exactly 269 safeHandle registrations. The per-handler authorization matrix is not complete.
- `electron/CropperWindowHelper.ts:106-135`: cropper-confirmed validates rectangle structure/bounds but does not verify event.sender; cropper-cancelled ignores sender and cancels the current selection.

### LEAD-001 — Licensing policy distinction
- `electron/ipcHandlers.ts:48-50,97-114`: helper is always true and license handlers report an unlocked build/no-op activation/deactivation. This is verified behavior, but whether it is a defect depends on the intended distribution policy. Keep policy classification unresolved; do not infer premium bypass from this behavior alone.

No runtime exploit, cross-window spoof, build or tests were run. These are source-level findings only.


## Audit run 20 — credential, custom STT and provider IPC trace (2026-12-24)

### Confirmed cross-layer STT contract gaps
- electron/services/CredentialsManager.ts:25-58,119-128,274-278: persisted STT provider union/getter/setter exclude custom-stt; no custom STT schema fields or accessors exist in the inspected full class (lines 1-520).
- electron/ipcHandlers.ts:1540-1625,1719-1757: credential response reads custom STT fields; set-stt-provider and set-custom-stt-config invoke missing custom accessors. Treat as one cross-layer contract defect, not independent duplicate findings.
- electron/preload.ts:705-770: exposed setSttProvider type excludes custom-stt; no setCustomSttConfig API appears in the inspected STT bridge section.
- electron/main.ts:1182-1205 reads custom endpoint/model/key but passes only provider, key, model and region to RestSTT. electron/audio/RestSTT.ts:19-33,147-156 excludes custom-stt from its provider union/config map and constructor indexes that map. The custom endpoint is not injected into RestSTT. Static contract failure confirmed; runtime/typecheck not run.

### IPC / credential controls and gaps
- Positive control: get-stored-credentials returns presence flags and masked key previews, not raw API key values (ipcHandlers.ts:1540-1625). It does return a local Google service-account path; renderer need and exposure are not yet established.
- save-custom-provider validates object shape and requires {{TEXT}} (ipcHandlers.ts:1460-1495). save-curl-provider persists its argument without equivalent visible shape validation (1540-1554). Trace callers and execution sinks before severity assignment.
- Shared safeHandle remains registration-only (ipcHandlers.ts:34-37); no common sender/frame check is applied to these handlers. Per-channel policy remains open.
- No tests, typecheck, build, runtime spoofing or network probe performed. No source repair applied.


## Audit run 21 — credentials, trial and execution-engine evidence (2026-12-25)

### CRED-001 — Credential persistence can fail while IPC reports success (conditional)
- **Evidence:** `CredentialsManager.ts:545-560` returns after warning if safeStorage encryption is unavailable and catches encryption/write/rename errors without propagating them. Setter methods call this void method. `ipcHandlers.ts:1004-1023` calls `setGeminiApiKey()` then returns `success:true`; `AIProvidersSettings.tsx:340-390` clears the input and marks the key saved on success.
- **Impact:** the process can retain the key in memory while no durable encrypted file exists; it may be lost on restart despite success UI. Conditional on safeStorage unavailable or persistence error. Source behavior confirmed; no fault injection. Severity Medium reliability/data-loss, conditional.

### CRED-002 — Execution-engine auth tokens are included in plaintext settings persistence (conditional reachability)
- **Evidence:** `SettingsManager.ts:30-38` includes Judge0/custom-engine `authToken` and custom `headers`; line 94 sets `userData/settings.json`; lines 180-185 serialize the full settings object to disk without safeStorage. `ipcHandlers.ts:2501-2520` copies authToken/headers into `executionEngines`; `CodeExecutor.ts:97-108,145-153` sends them as outbound auth headers.
- **Reachability qualification:** active `preload.ts` and `src/types/electron.d.ts` do not expose get/set execution-engine methods. The handler/schema can persist plaintext secrets if invoked, but normal active renderer invocation is not established. Do not classify as actively exploitable disclosure until a legitimate caller or legacy persisted config is confirmed. Severity Medium conditional at-rest exposure.

### EXEC-001 — Code execution engine settings are disconnected from active bridge/runtime
- **Evidence:** `SettingsOverlay.tsx:11,1607` mounts `ExecutionEnginesSettings`; `ExecutionEnginesSettings.tsx:26-40,49-65` calls `getExecutionEngines`, `setExecutionEngines`, and `testExecutionEngine`. Full active `preload.ts` and `src/types/electron.d.ts` have no corresponding methods. IPC handlers exist at `ipcHandlers.ts:2490-2538`.
- The live-interview `execute-code` handler at `ipcHandlers.ts:4557-4560` constructs `new CodeExecutor()` without loading `SettingsManager.executionEngines`; `CodeExecutor.ts:51-108` defaults to local Judge0 and only uses custom engines when constructor config is supplied.
- **Impact:** settings component cannot load/save/test via the active preload and the inspected live execution path ignores stored custom engine configuration. Confirmed static integration gap; no runtime/typecheck/build.

### NET-004 — Custom provider URL validation bypass
- **Evidence:** `LLMHelper.ts:1930-1982` `chatWithCurl` calls `validateUrlForSsrf`; `2076-2135` `executeCustomProvider` and `3863-3925` `streamWithCustom` call fetch without that guard. Callers at `1411-1418,1683-1689,2416-2434,2923-2938` reach those paths.
- `curlUtils.ts:162-235` checks literal hostname forms only; no DNS resolution/pinning or redirect-hop validation was observed. This is an enforcement inconsistency, not proof of exploit. Custom provider trust semantics and intentional localhost/LAN support must be resolved. Severity Medium conditional.

### TRIAL-001 — Duplicate trial status polling per renderer window
- **Evidence:** `App.tsx:234-270` creates a 30-second status poll without a window-role guard; trial UI renders only in launcher/default contexts at `688-734`; interval cleanup is at `341-347`.
- **Impact:** Settings, Overlay and Model Selector windows can also poll and issue expiry wipe calls while open. Low severity; no runtime measurement.

### Trial response projection review — unresolved, not a confirmed leak
- `trial:start` strips `trial_token` at `ipcHandlers.ts:1255-1256`; `trial:get-local` returns presence/timestamps at `1287-1301`; `trial:status` returns server JSON unchanged at `1264-1284`.
- `TrialIpcRedaction.test.mjs` covers start/local only. Server response schema not inspected; no token disclosure is claimed. Review with API contract and add allowlisted projection/test.

Trial destructive handlers `trial:end-byok` and `trial:wipe-profile-data` at `ipcHandlers.ts:1328-1441` perform privileged profile deletion and trial/license cleanup without a sender/frame check in their handler bodies; include in IPC-001.


## Findings refined during audit run 22 — execution-engine bridge and adapter

### EXEC-001 — Execution-engine UI and IPC bridge are disconnected (re-verified)
- Status: VERIFIED_STATIC_INTEGRATION_GAP; severity Medium; confidence High.
- Evidence: SettingsOverlay.tsx:1607 mounts ExecutionEnginesSettings; ExecutionEnginesSettings.tsx:26-40,49-65 calls getExecutionEngines, setExecutionEngines and testExecutionEngine through optional window.electronAPI methods. Full electron/preload.ts and src/types/electron.d.ts contain none of these methods. Main IPC registrations exist at ipcHandlers.ts:2490-2538. Optional chaining means missing calls resolve as undefined; load silently retains defaults and save does not persist.
- Separate runtime path: full active preload contains no live-interview:execute-code API. ipcHandlers.ts:4557-4566 constructs new CodeExecutor() without persisted settings. CodeExecutor.ts:51-108 therefore defaults to localhost Judge0 and an empty custom-engine list. No repository-wide caller absence is claimed because code search returned no results and the index is incomplete.
- Impact: settings load/save/test cannot reach the registered handlers through the inspected active bridge, and the inspected live execution handler does not receive saved custom-engine configuration. No runtime/build/typecheck was run.

### EXEC-002 — Custom execution-engine exit-code mapping reverses numeric success/failure
- Status: VERIFIED_STATIC_DEFECT; severity Medium for custom-engine consumers; confidence High in expression semantics, conditional reachability.
- Evidence: electron/live-interview/CodeExecutor.ts:126 uses result.exitCode ?? result.exit_code ?? result.status === 'success' ? 0 : 1.
- Behavior: nullish coalescing binds more tightly than the conditional operator. Numeric exitCode 1 is truthy and maps to 0; numeric exitCode 0 is falsy and maps to 1. The textual status fallback is reached only when both numeric fields are nullish.
- Reachability: custom dispatch requires enabled engines supplied to the executor. The live handler currently constructs the executor without config and the active preload exposes no execution API. No runtime test was run.
- Recommendation: preserve numeric exit codes directly and derive 0/1 from textual status only when numeric fields are absent. Test zero, nonzero, absent and status-only payloads.

### EXEC-003 — Local execution fallback is an unresolved isolation boundary, not a confirmed exploit
- Evidence: CodeExecutor.ts:85-90 falls back after Judge0 failure; CodeExecutor.ts:160-180 runs JavaScript in vm.runInContext and Python through execSync.
- Assessment: supplied source executes locally with application-user privileges; Node vm is not a security boundary and Python is launched through a shell command string. This may be intentional functionality, but this run did not establish caller provenance, opt-in policy or OS/container isolation. The active preload lacks the live-interview:execute-code bridge, so renderer reachability was not confirmed. Keep as a conditional high-impact design risk, not a demonstrated vulnerability.
- Required verification: identify all code suppliers/callers, whether remote failure silently triggers local execution, and whether local execution is opt-in. Require OS-level isolation and resource/network/filesystem restrictions if retained.

### CRED-002 — Plaintext execution-engine credentials (reachability qualification retained)
- Re-verified SettingsManager.ts:30-38,94,180-185 and ipcHandlers.ts:2501-2520: authToken and custom headers are serialized in plaintext settings.json. Active renderer bridge lacks get/set/test methods, so ordinary UI reachability is not established; legacy settings may still contain values. Keep conditional at-rest exposure, not confirmed disclosure.

### Negative/false-lead correction
- test-execution-engine does not ignore the supplied base URL: it constructs CodeExecutor with that URL as judge0.baseUrl, and testConnection() defaults to the instance's _judge0BaseUrl. No finding is recorded for that behavior.



## Findings verified during audit run 23 — Google service-account path lifecycle

### CRED-003 — Absolute Google service-account path unnecessarily disclosed to renderer
- **Status:** VERIFIED_LOW_IMPACT_INFORMATION_DISCLOSURE; **severity:** Low; **confidence:** High for the response shape and inspected consumer.
- **Source snapshot:** `e7971b558102e5280bc28762306a9ea01b5ad2de` (branch `source-audit-NativelyTrial-1`).
- **Evidence:** `electron/ipcHandlers.ts:1589-1613` returns `googleServiceAccountPath: creds.googleServiceAccountPath || null` from get-stored-credentials. The shared `electron/preload.ts:77,687` exposes getStoredCredentials to renderer code. `src/components/SettingsOverlay.tsx:402,461-464` copies this absolute path into renderer state, but the inspected consumer at approximately line 1435 uses only truthiness to show a “Saved” badge; it does not render or otherwise use the path. The safeHandle wrapper at `ipcHandlers.ts:33-37` is registration-only and does not impose a sender/frame policy.
- **Impact/qualification:** the value can disclose the local account name and directory layout to renderer code. It is not the Google service-account JSON, private key, or token. Abuse requires a compromised or otherwise untrusted renderer that can call the shared preload API. No standalone remote exploit is established.
- **Recommended direction:** return a boolean such as `hasGoogleServiceAccount` or a minimal status value rather than the absolute path; retain the path only in the main process. Apply a channel-specific sender/main-frame policy after legitimate window callers are mapped. Add a contract test asserting the raw path is absent from renderer-facing responses.

### Google service-account lifecycle — verified flow and unresolved removal/caller inventory
- `CredentialsManager.ts` stores `googleServiceAccountPath` in its encrypted `credentials.enc` payload; getter/setter are present (StoredCredentials declaration, getGoogleServiceAccountPath, setGoogleServiceAccountPath). The credential JSON file itself remains at the user-selected external path and is not copied into credentials.enc.
- `ipcHandlers.ts:3293-3315` opens a native JSON file picker, passes the chosen path to AppState.updateGoogleCredentials, then persists the path. `main.ts:3374-3386` sets GOOGLE_APPLICATION_CREDENTIALS and calls setCredentials on existing GoogleSTT instances. Startup restores the stored path or GOOGLE_APPLICATION_CREDENTIALS fallback before window creation at `main.ts:4507-4515`. `GoogleSTT.ts:18-55` supplies that path as SpeechClient keyFilename and replaces the client when setCredentials is called.
- The inspected SettingsOverlay consumes the returned path only for a Saved badge and contains no selectServiceAccount invocation or clear control. AIProvidersSettings also contains no selector reference. The preload/type declaration exposes selectServiceAccount, but global renderer call sites cannot be ruled out: branch-specific code search returned zero with incomplete results. Do not claim the selector is globally unused.
- CredentialsManager.clearAll deletes the encrypted credential file and legacy plaintext fallback after memory scrubbing, but no caller was found in inspected main.ts, ipcHandlers.ts, preload.ts or SettingsOverlay.tsx. No dedicated Google service-account clear method is present in the inspected CredentialsManager/preload/type contract. clearAll does not delete the external JSON file. This is a lifecycle/UX review item, not a confirmed defect absent a product requirement.
- `CredentialStorage.test.mjs:14-50` uses static source-text assertions; it does not execute safeStorage, test write failures or exercise selector/removal flows. Tests were not run.


## Findings refined during audit run 24 — credential projection and STT key masking

### CRED-003 — Absolute Google service-account path returned to renderer (re-verified)
- Source snapshot: branch `source-audit-NativelyTrial-1`, starting HEAD `c40c15c0ec8619733c11a842a8accf7a8d9630e6`.
- `electron/ipcHandlers.ts:1589-1613` returns `googleServiceAccountPath` in `get-stored-credentials`; `electron/preload.ts:77,687` exposes that response to the shared renderer API. `SettingsOverlay.tsx:461-464,1435` uses it only as truthy state for a Saved badge. This remains a low-impact local-path disclosure, not service-account JSON/private-key disclosure.
- Additional path flow: `ipcHandlers.ts:3293-3315` returns `{ success: true, path: filePath }` from `select-service-account`; `preload.ts:68,678` exposes the selected path in its API result type. The inspected SettingsOverlay has no call to this selector. Do not infer global call absence: branch-wide content search is still unavailable.
- `main.ts:3374-3386,4507-4515` sets/restores the path in process environment and updates existing GoogleSTT objects; `GoogleSTT.ts:18-55` passes it as SpeechClient `keyFilename`. The JSON file contents are not copied into credentials.enc.

### STT-008 — Masked STT key preview is reused as editable credential input
- **Status:** VERIFIED_STATIC_UI_CONTRACT_DEFECT; **severity:** Low; **confidence:** High for static data flow; runtime not executed.
- **Evidence:** `ipcHandlers.ts:1628-1644` returns suffix-only placeholders such as `sk-...last4` for STT keys (and documents them as masked). `SettingsOverlay.tsx:461-490` assigns these preview strings into `sttKeys` state. The input at approximately `1451-1465` binds its editable `value` directly to `sttKeys[sttProvider]`; its placeholder is separate. `handleSttKeySubmit` (approximately `665-705`) sends the supplied value to `testSttConnection` and, if successful, persists that same value. `handleTestSttConnection` (approximately `738-765`) likewise sends the state value as the API key.
- **Impact:** when a saved key is loaded, the field contains a masked preview rather than an empty value. Clicking Save/Test without replacing it sends the masked text, not the stored secret, and can fail validation or overwrite only if an endpoint incorrectly accepts it. The main application can still use the real key held in CredentialsManager; this finding concerns settings UI actions, not exposure of the underlying key.
- **Recommended direction:** keep key input state empty; render a masked preview only as a placeholder/status, and distinguish “leave existing key unchanged” from an explicit new key or clear action. Add component/IPC contract tests proving masked values are never submitted or persisted.

### Credential response security positive control (re-verified)
- `get-stored-credentials` masks LLM/STT key values; the response includes suffix-only STT previews, not the stored raw STT API keys. CRED-003 concerns the separate absolute file path. Do not describe this response as returning raw provider API keys.
- CredentialStorage.test.mjs:14-50 remains static source-pattern assertions only; no Electron safeStorage runtime or renderer contract test was executed.


## Findings verified during audit run 25 — RAG deletion and retained summaries

### RAG-001 — RAG deletion path leaves meeting summary rows and summary vectors behind
- **Status:** VERIFIED_STATIC_DATA_RETENTION_DEFECT; **severity:** Medium; **confidence:** High for the inspected call/data flow; runtime behavior not reproduced.
- **Source snapshot:** `f04219be0acd045381018ea9236bc4a7901360dd`, branch `source-audit-NativelyTrial-1`.
- **Evidence:**
  - `electron/rag/RAGManager.ts:328-344` documents deletion of chunks and summaries but calls only `this.vectorStore.deleteChunksForMeeting(meetingId)`, then clears embedding_queue rows.
  - `electron/rag/VectorStore.ts:353-378` deletes IDs from `vec_chunks_<dim>` tables (when native vec is enabled) and deletes rows from `chunks`; it does not delete from `chunk_summaries` or `vec_summaries_<dim>`.
  - `electron/db/DatabaseManager.ts:183-190` defines `chunk_summaries` with `meeting_id` FK `ON DELETE CASCADE`. That cascade only occurs if the meeting row is deleted.
  - `electron/rag/RAGManager.ts:369+` calls `deleteMeetingData(meetingId)` during `reprocessMeeting`, then fetches and retains the existing meeting row. The FK cascade therefore does not remove the summary during this reprocess path.
  - `VectorStore.ts:425-438` saves/replaces a summary only when a new summary is provided; `VectorStore.ts:440+` retains a summary search path, and `RAGRetriever.ts` calls `searchSummaries` during global retrieval.
- **Impact/qualification:** an explicit RAG data deletion/reprocess can leave old summary text and its embedding persisted for an existing meeting row. The old summary can remain eligible for summary search and may influence global retrieval ranking. The inspected RAGRetriever uses summary results to boost chunk results; this run did not establish that stale summary text itself is inserted into the final prompt. Normal deletion of the meeting row may trigger FK cascade, so do not overstate all meeting deletion paths.
- **Recommended direction:** provide a transactional VectorStore operation that deletes summary rows and their dimension-specific vec_summaries entries alongside chunks; verify FK behavior and queue cleanup. Add a regression test for reprocess with no replacement summary and for explicit RAG deletion while meeting metadata remains.
- **Reproduction:** static source trace only; tests and SQLite runtime not executed.

### Run 25 negative/qualification notes
- The separate `electron/sidecar/audioRingBuffer.ts` was inspected but was not imported by the inspected `sttSidecarWorker.ts`, which defines its own queue class. No standalone bug is promoted; global callers remain unsearched.
- `SidecarIntegration.ts` and its workers are present, but no import/call was found in inspected `electron/main.ts`. Do not claim global dead code or active runtime use without whole-repository caller search.
- LocalWhisperSTT remains actively selected in `main.ts` and its stop/final-drain path has a source-structure test. This contradicts any assumption that all Whisper-named implementation is merely stale; distinguish standalone Local Whisper provider from Sherpa's Whisper-derived model family.
- KnowledgeBaseService uses basename normalization, extension allowlist, decoded-byte cap, extracted-character/chunk/file limits and userData-only index persistence. No confirmed path traversal was found in the inspected ingestion path. Shared-index concurrent mutation and write-failure atomicity remain untested hypotheses, not findings.


## Findings verified during audit run 26 (2026-12-30)

### KB-001 — Knowledge Base remove/clear do not roll back in-memory state when persistence fails
- **Status:** VERIFIED_STATIC_FAILURE_ATOMICITY_DEFECT; **severity:** Medium; **confidence:** High for inspected control flow; runtime fault injection not performed.
- **Source snapshot:** `390598c1c8f84d13839332c4cbad4add00f6bd06`, branch `source-audit-NativelyTrial-1`.
- **Evidence:**
  - `electron/services/KnowledgeBaseService.ts:80-190`: addDocument mutates arrays and explicitly restores its file/chunks in a catch if saveIndex fails.
  - `KnowledgeBaseService.ts:190-218`: removeDocument filters this.index.files/chunks and then awaits saveIndex without restoring prior arrays on rejection; clear similarly empties both arrays before awaiting saveIndex with no rollback.
  - `KnowledgeBaseService.ts:403-411`: saveIndex writes a shared `index.json.tmp` then renames it over `index.json`.
  - `src/components/KnowledgeBaseTab.tsx:120-155`: UI reports failure when IPC returns unsuccessful result, but does not reload the service state.
  - `electron/ipcHandlers.ts:4688-4701`: remove/clear handlers catch persistence errors and return `success:false`.
- **Impact:** after write/rename failure, the in-memory singleton may have removed documents while the durable index remains unchanged. The user sees a failure even though the running service has lost those documents; restart can restore the old durable records. This is a consistency/availability defect, not a confirmed data-loss-on-disk event.
- **Recommended direction:** snapshot prior index state and roll back on save failure for remove/clear, or perform immutable next-state persistence before swapping in-memory state. Serialize mutations through one queue/lock and use unique temporary files for concurrent writes. Add injected mkdir/write/rename failure and concurrent add/remove/clear tests.
- **Reproduction:** static source trace only; no runtime test executed.

### RAG-002 — Meeting deletion relies on SQLite foreign-key cascades without explicit per-connection enablement
- **Status:** UNRESOLVED_RUNTIME_CONFIRMATION; **severity:** Medium if FK enforcement is off; **confidence:** High that DatabaseManager contains no explicit foreign_keys pragma, conditional impact.
- **Source snapshot:** `390598c1c8f84d13839332c4cbad4add00f6bd06`.
- **Evidence:**
  - `electron/db/DatabaseManager.ts:55-120`: opens `new Database(this.dbPath)`, sets WAL, loads sqlite-vec and runs migrations; full-file search found no `PRAGMA foreign_keys` enablement or readback.
  - `DatabaseManager.ts:134-190`: transcripts, ai_interactions, chunks and chunk_summaries declare foreign keys to meetings with ON DELETE CASCADE.
  - `DatabaseManager.ts:1218-1228`: deleteMeeting issues only `DELETE FROM meetings WHERE id = ?`.
  - `electron/ipcHandlers.ts:603-605`: inspected renderer IPC route directly calls DatabaseManager.deleteMeeting.
  - `DatabaseManager.ts:1268-1285`: clearAllData explicitly deletes child tables before meetings, rather than relying solely on cascades.
  - SQLite documentation states foreign-key enforcement is disabled by default and must be enabled per connection: https://www.sqlite.org/foreignkeys.html (section “Enabling Foreign Key Support”).
- **Impact if runtime enforcement is off:** deleting a meeting can leave transcript, interaction, chunk and summary rows orphaned. Depending on vector-table cleanup and later retrieval queries, retained content/embeddings may remain persisted and searchable. Do not claim this impact as confirmed until the packaged SQLite connection reports `PRAGMA foreign_keys = 0` or a runtime deletion test demonstrates it.
- **Recommended direction:** explicitly set and assert `PRAGMA foreign_keys = ON` immediately after opening every relevant connection; add runtime tests for deleteMeeting cascade, clearAllData, RAG reprocess, and native vec cleanup. If product semantics require retained child data, implement explicit deletion instead of relying on implicit cascade.
- **Reproduction:** not performed; runtime setting and deployed SQLite compile-time default remain unknown.

### RAG-001 — Run-26 refinement
The prior finding remains verified for `RAGManager.reprocessMeeting()`: it invokes deleteMeetingData while retaining the meeting row; deleteMeetingData calls only deleteChunksForMeeting and queue deletion. The special transient live-meeting path deletes the meeting row, but ordinary reprocessing does not. Summary row/vector cleanup is therefore still absent on the ordinary reprocess path. No claim is made that every meeting deletion path behaves identically.

### Run-26 negative/qualification notes
- KnowledgeBase concurrent mutations share `index.json.tmp`; this is an unverified race hypothesis, not a separate confirmed finding.
- No sender/frame authorization is present in the inspected safeHandle wrapper, but Knowledge Base channel exploitability still requires the active-window/caller matrix.
- No tests, SQLite runtime probe, typecheck or build were run.


## Audit run 27 — evidence re-verification and qualification (2026-12-31)

- RAG-002: Re-fetched the complete current-branch electron/db/DatabaseManager.ts at checkpoint d1b1d6c0abbd241782c2ad02e06b1122433e6797 (blob 95f9a0a710f37c5f2def3e4d075304c1fcce4c09). The full 66,090-character file contains no foreign_keys or PRAGMA foreign_keys occurrence. Initialization at lines 55-120 opens better-sqlite3, enables WAL, loads sqlite-vec and runs migrations. deleteMeeting() at 1218-1228 deletes only the meeting row; clearAllData() at 1268-1285 explicitly deletes child tables. This confirms the static configuration observation only. The packaged connection's runtime pragma and cascade behavior remain untested; retain status UNRESOLVED_RUNTIME_CONFIRMATION and do not report orphaned rows as observed.
- KB-001: Re-fetched KnowledgeBaseService.ts (blob cf61d9c348ce595c107a638a277dccf3d89109b4), KnowledgeBaseTab.tsx (blob 64572da140d2be7515dac7507a09bb9887402f50), and the relevant ipcHandlers.ts blob. removeDocument() and clear() mutate singleton arrays before saveIndex() and do not restore state on rejection; the renderer reports failure and returns. addDocument() has a catch rollback. Static defect remains confirmed; no write/rename failure injection was possible.
- RAG-001: Re-fetched RAGManager.ts (blob 8862a8df955de4cf697e0622d51495f4450da410) and VectorStore.ts (blob c22233adf14fe7c53e465d3ff1c94bf10d749f7c). The ordinary reprocess path calls deleteMeetingData() and retains the meeting row; deleteChunksForMeeting() removes chunk vectors/chunks but not summary records or summary vectors. Finding remains limited to that traced path.
- Manifest correction: the current file is syntactically parseable as CSV: 2,925 data records, seven fields each, status counts 88 IN_PROGRESS / 2,837 NOT_STARTED / 0 AUDITED, no unknown status values. The earlier run-26 wording malformed rows/additional columns is withdrawn. There is still semantic quote pollution: 2,911 rows have at least one evidence/notes field beginning with literal quote-run artifacts, and no trusted original evidence snapshot was found to reconstruct them. No manifest edit or status change was made.
- No runtime reproduction, automated test, typecheck, build, native compilation, or Windows packaging test was performed. No application source was modified.

## Audit run 28 — RAG-002 dependency-level correction (2027-01-01)

### RAG-002 — Foreign-key enforcement: previous risk materially downgraded
- **Prior status:** UNRESOLVED_RUNTIME_CONFIRMATION; possible Medium if foreign keys disabled.
- **Run-28 disposition:** NOT A VERIFIED DEFECT; standard locked dependency's upstream bundled configuration indicates foreign keys default ON. Retain only a packaging/runtime verification task.
- **Repository evidence at branch HEAD `c0e70dc4fb7599c394c1360cc09f94633fe9ceb7`:**
  - `natively-source/Natively Source Code/package.json`: `better-sqlite3` declared `^13.0.3`; postinstall runs `@electron/rebuild -f -w better-sqlite3,keytar`.
  - `package-lock.json`: `node_modules/better-sqlite3` resolves exactly to 13.0.3.
  - `electron/db/DatabaseManager.ts:88-90`: opens `new Database(this.dbPath)` and configures WAL; no explicit foreign_keys pragma in this file.
  - `DatabaseManager.ts:1218-1228`: deleteMeeting() deletes the meeting parent row and relies on declared cascade relationships.
- **External dependency evidence:** upstream `WiseLibs/better-sqlite3` tag `v13.0.3`, `docs/compilation.md`, lists SQLite 3.53.4 bundled compile option `SQLITE_DEFAULT_FOREIGN_KEYS=1`. This means the standard upstream prebuilt distribution is configured to enable foreign keys by default. It supersedes the generic SQLite-default-only inference in the earlier RAG-002 entry.
- **Remaining uncertainty:** this repository runs Electron rebuild in postinstall. The exact packaged native binary, its `PRAGMA compile_options`, and live `PRAGMA foreign_keys` result were not inspected. A custom/local build could differ. No orphan rows were observed and no deletion test was executed.
- **Conclusion:** do not describe RAG-002 as an established application defect. Keep a low-priority release-validation check: query `PRAGMA compile_options` and `PRAGMA foreign_keys` from the exact packaged app, then test deleteMeeting() cascade and vector cleanup. If result is ON and cascade test passes, close this risk; if OFF, investigate build provenance before recommending code changes.

## Audit run 29 — verification boundary (2027-01-02)

No new source-level finding was added. The current branch remained exactly at `1464fa12b49c80357bf47cf430279ed00fd2393f`, matching the run-28 recorded final checkpoint. The run-28 classifications remain unchanged: KB-001 and RAG-001 are static findings limited to their traced paths; RAG-002 is not a verified defect and remains a packaged SQLite runtime verification task. Manifest evidence contamination blocked further source review; no additional severity or exploitability claim is made. No runtime tests or application changes were performed.
