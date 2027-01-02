# Architecture and Dependency Audit

## Scope
Document the actual architecture from current source, not assumptions. Trace entry points and data flow across Electron main, preload, renderer, native modules, audio/STT, LLM providers, persistence, RAG, packaging, and CI.

## Baseline facts
- Repository baseline: `d0d77a731fccea099deb88ac973c01ac2cfa437b`.
- Source root: `natively-source/Natively Source Code/`.
- Import report indicates 2,922 extracted and 337 skipped files.
- Git recursive tree has 2,925 blobs and 465 directories.
- Existing source import contains engineering/testing reports and multiple Whisper-named source files; presence does not alone establish runtime use.
- Architecture map: NOT STARTED.
- Dependency inventory/risk review: NOT STARTED.
- Runtime call graph: NOT STARTED.
- Packaging/resource graph: NOT STARTED.

## Required architecture maps
1. Process/window lifecycle: launcher, overlay, main, preload, renderer.
2. IPC map: channel, sender authorization, payload validation, privilege, response/error handling.
3. Audio pipeline: microphone/system audio → buffers → STT provider → transcript events → consumers.
4. STT provider lifecycle: settings → provider factory → initialization → streaming → reconnect/fallback → teardown.
5. LLM pipeline: trigger → prompt/context assembly → provider selection → streaming/cancel → UI.
6. Knowledge/RAG pipeline: file intake → parsing → chunking → embeddings → retrieval → prompt injection boundary.
7. Persistence: settings, database, secrets, transcripts, logs, retention and deletion.
8. Network: all outbound destinations, custom endpoints, redirects, proxies, DNS, and sensitive payloads.
9. Build/release: package scripts, native builds, CI, installers, updater, signed artifacts, models/resources.

## Dependency review requirements
Capture direct/transitive dependency, version range and lockfile resolution, purpose, native/prebuilt components, install scripts, known advisories at audit time, license, maintenance signals, and whether shipped in production. Distinguish dependency risks from application defects.

## Progress
All sections NOT STARTED. Record source evidence and exact commit SHA for every conclusion.


## Evidence-based architecture notes — audit run 1
- **Source baseline:** `7411883da6c8ae05ae56a07af6549dd632292969`; source files are unchanged from imported baseline `d0d77a731fccea099deb88ac973c01ac2cfa437b`.
- **Electron entry:** `package.json:7` sets `dist-electron/electron/main.js`. `electron/main.ts` creates AppState, initializes IPC handlers before window creation (around 4488-4490), creates windows after app readiness (4520), and prewarms STT providers asynchronously (4522-4531).
- **Window layer:** `electron/WindowHelper.ts:208-228` configures launcher with `nodeIntegration:false`, `contextIsolation:true`, preload path and `webSecurity:!isDev`; overlay at 359-384 also disables Node integration and enables context isolation. Neither explicitly sets `sandbox`; confirm effective Electron 45 defaults and preload compatibility. Navigation/window-open restrictions were not located in this file during initial targeted review; search the complete app lifecycle before concluding.
- **Preload/API:** `electron/preload.ts:430-432` exposes a large API through contextBridge. It maps many renderer functions directly to named `ipcRenderer.invoke` channels. The separate `electron/preload/index.ts` uses a different custom `ipc:invoke`/event protocol and is not the preload path referenced by WindowHelper; whether it is used elsewhere remains to be established.
- **IPC:** `electron/ipcHandlers.ts:34-37` registers direct `ipcMain.handle` listeners via a thin `safeHandle` wrapper that removes and registers handlers; it does not itself apply a shared sender/frame policy. Some handlers perform their own sender-window checks, but channel-by-channel authorization inventory remains open. `electron/main/SafeIPC.ts` is a separate schema-based message protocol and activation/use has not yet been traced.
- **Screenshot path:** renderer API `getImagePreview` → IPC `get-image-preview` → AppState → ScreenshotHelper → filesystem read/base64. See SEC-001.
- **STT:** CredentialsManager setting → AppState.createSTTProvider → provider adapter → transcript/status events. Sherpa adapter delegates to shared SherpaAutoService; Local Whisper is a separate provider and remains active. Sherpa fallback can instantiate WebSpeechSTT.
- **Sherpa resources:** expected folder `resources/models/sherpa-multilingual-auto` must contain VAD, encoder, decoder, and tokens. Imported Git tree lacks decoder due import size cap; see STT-001.
- **Dependency baseline:** package version 2.6.0; Electron `^45.2.3`; React/React DOM `^19.2.6`; TypeScript `^5.6.3`; Vite `^5.4.21`; package-lock lockfileVersion 3. Full resolved/transitive inventory and advisory review pending.
- **Build packaging:** package.json build.files includes dist, dist-electron, native-module, package.json and node_modules; asarUnpack includes sherpa packages and whisper-node; extraResources copies resources/models to assets/models. Windows targets NSIS x64/ia32 and portable x64. Linux/macOS targets also remain configured; Windows-only pruning decision requires full dependency/platform reference analysis.
- **Import integrity:** import report and Git tree match exactly at 2,922 files under the source root. The archive workflow skips 335 generated/dependency files, one .env possible secret, and one 130,672,026-byte Sherpa decoder model. No source-root file count mismatch.
- **Submodules:** .gitmodules declares path `premium` and a remote URL; no root premium gitlink is present in the imported tree. Nested `electron/premium` and `src/premium` are tracked. Determine whether this declaration is stale or release ZIP flattening omitted a dependency.

## Audit progress
- Architecture maps: PARTIAL / IN PROGRESS.
- Dependency review: IN PROGRESS (manifest/lockfile header only).
- IPC and window security: IN PROGRESS.
- STT architecture: IN PROGRESS; model package blocker confirmed.
- Other required architecture maps: NOT STARTED.


## Additional architecture/security trace — continuation of audit run 1
- **Image analysis path:** `analyze-image-file` IPC → lexical userData prefix check → `LLMHelper.analyzeImageFiles` → `generateWithVisionFallback` and provider-specific image reads. `LLMHelper.processImage` uses `fs.promises.readFile` and Sharp without realpath canonicalization. Provider outbound scopes are checked in the provider path; screenshot-scope policy must be considered in exploitability. SEC-002 remains a source-level path validation gap pending runtime reproduction.
- **Custom LLM endpoint path:** `save-custom-provider` validates basic object shape and requires `{{TEXT}}`; execution parses cURL text into URL/headers/body and invokes `fetch(url)`. No host/scheme allowlist was located in the inspected code. Local/self-hosted provider support is intentional, so SSRF classification remains threat-model dependent.
- **OpenAI-compatible STT endpoint:** credentials store a raw base URL; `OpenAIStreamingSTT.deriveRestEndpoint` appends the transcription route by string manipulation and the REST path uses Axios. No URL/host validation was located. Local endpoints are an intended use case; validate accepted schemes, redirects and private-network policy without breaking explicitly supported local services.
- **Custom STT defect:** IPC accepts `custom-stt`, but CredentialsManager declared provider type excludes it; main factory reads endpoint but does not pass it to RestSTT; RestSTT provider map has no custom-stt key. Source-level construction failure confirmed.
- **Fallback behavior:** multiple provider branches fall back to Google or WebSpeech when credentials/models are unavailable. The effective provider is computed but connected status reports the originally selected setting. See STT-004.
- **IPC inventory:** 269 direct `safeHandle` calls were counted in `electron/ipcHandlers.ts`. The wrapper itself only removes/registers the handler; no global sender/frame guard. A small number of handlers perform per-window sender checks. All 269 channels need classification before drawing a global security conclusion.
- **Window security:** launcher, overlay, settings, model-selector and cropper windows all set `nodeIntegration:false` and `contextIsolation:true`; no explicit `sandbox` option was observed in the inspected option blocks. Navigation/window-open event policy was not found in the five reviewed helpers. This is an open review item, not a confirmed vulnerability.
- **Standalone Local Whisper:** LocalWhisperSTT uses worker_threads, Whisper-specific worker modules and a persistent userData whisper-models cache; NodeWhisperSTT separately requires whisper-node. Main runtime factory explicitly selects LocalWhisperSTT for `local-whisper`. Sherpa's Whisper architecture is a separate implementation.


## Audit run 2 — renderer and integration paths
- **Renderer entry:** the application-rendered root is `src/App.tsx` (not the 556-byte `renderer/src/App.tsx) and the settings surface is `src/components/SettingsOverlay.tsx`. App bootstraps license/trial state and meeting start/end handlers; full renderer lifecycle trace remains open.
- **STT settings path:** Audio tab → provider select → `setSttProvider` preload → IPC → AppState reconfigure. Audio UI exposes `custom-stt`, Local Whisper and Sherpa; Local Whisper panel remains reachable and WhisperSettings legacy component is still rendered inside Audio. See REQ-001 and STT-005.
- **Custom STT bridge:** Audio UI calls `setCustomSttConfig` and passes extra params to `testSttConnection`; neither capability is fully exposed by preload. The main IPC handler exists, but the bridge has no `setCustomSttConfig` mapping and its testSttConnection wrapper forwards only three args. Main factory still lacks a custom provider RestSTT implementation.
- **Custom LLM URL:** `AIProvidersSettings.tsx:445-472` lets the user explicitly save custom cURL profiles. LLMHelper parses template and uses fetch without the defined SSRF helper; local endpoints are a supported use case. Treat as a threat-model gap, not a confirmed remote SSRF.
- **Filesystem validation:** `curlUtils.validateImagePath` calls realpath but accepts an original in-root lexical path when realpath resolves outside; symlink escape therefore survives. `analyze-image-file` and `get-image-preview` IPC do not call the helper. Tests cover traversal and path classes but not symlink escapes.
- **Provider data scopes:** inspected ProviderGatewayPolicy tests confirm outbound-scope checks for LLM provider routes and embedding provider resolver. They do not establish safety of custom endpoints or all data categories; broader RAG/provider call graph remains open.
- **Local Whisper UI:** `SettingsOverlay.tsx:1439,1503-1505` exposes Local Whisper and its model panel. `LocalWhisperModelPanel.tsx:97-220` exposes model downloads, per-channel selection and config. Standalone implementation/worker/model cache and whisper-node remain in code. This directly conflicts with the recorded request to remove standalone Local Whisper.
- **Legacy Whisper UI:** `SettingsOverlay.tsx:7,1603` imports/renders `WhisperSettings`; `WhisperSettings.tsx:77-136,140-260` stores model/path/endpoint config in localStorage and calls optional `whisperDownloadModel`/custom endpoint test methods. Preload exposure and runtime use remain to be traced.
- **WindowManager distinction:** `electron/WindowManager.ts:66-85` sets sandbox true, but `electron/main.ts` imports/instantiates WindowHelper, SettingsWindowHelper, ModelSelectorWindowHelper and CropperWindowHelper; it does not import WindowManager. WindowManager should not be used as evidence that active app windows are sandboxed.
- **Tests:** inspected selected image-path, provider-data-scope, Local Whisper stop/flush, credential encryption, trial redaction and external URL IPC tests. These were read only; tests were not run. No selected test exercises symlink escapes or the custom STT preload bridge defect.


## IPC audit run 2 continuation — preliminary registration inventory
- `electron/ipcHandlers.ts:33-37` defines a `safeHandle` wrapper that only calls `ipcMain.removeHandler` and `ipcMain.handle`; it has no common sender/frame authorization.
- Parsed 267 `safeHandle` registrations. Sixteen callback declarations accept an event parameter; only two explicit sender-window membership checks were found in the targeted inventory (`update-content-dimensions`, `update-content-dimensions-centered`, lines 154-195). Other event parameters are used for streaming/progress or are not obviously security validation. Per-channel matrix is not closed.
- Separate registrations: platform-conditional `stealth-tap:*` handlers in main.ts 423-450; `get-ollama-models` at 3531-3553; `forward-log-to-file` ipcMain.on at ipcHandlers.ts 860-867.
- SafeIPC's `ipc:message`, `ipc:response`, `ipc:port` channels exist at SafeIPC.ts 92-107; no construction/activation was found in main.ts. The alternate preload/index.ts is not the preload path used by WindowHelper.
- Positive control: `open-external` is allowlisted to specific Gmail and Apple settings URLs; a dedicated source-level test exists.


## IPC architecture — audit run 3 first priority batch
- **Handler inventory:** 269 direct `safeHandle` invocations in `electron/ipcHandlers.ts` (258 double-quoted, 9 single-quoted, 2 multiline). This supersedes the previous 267 count, which omitted two multiline resize handlers.
- **Authorization model:** `safeHandle` at `ipcHandlers.ts:33-37` is registration plumbing only. Only `update-content-dimensions` and `update-content-dimensions-centered` explicitly compare the invoking `webContents.id` to an expected app window in the inspected file. Per-channel privilege classification is still in progress.
- **Path/file capabilities:** screenshot preview and analysis accept renderer-supplied paths; delete and analysis use lexical userData containment checks. Profile resume/JD upload accept paths and pass them to the knowledge orchestrator; its internal canonicalization and selected-file provenance have not yet been traced.
- **Credentials/trial:** credential setters write provider secrets and reconfigure active clients; credential retrieval returns masked previews. License IPC is force-unlocked in this source build; `isProOrTrialActive` always returns true, so profile gates are not effective enforcement.
- **RAG:** query handlers stream chunks to the invoking `event.sender`; meeting IDs and cancellation keys are passed from renderer input. RAG manager access/ownership and cancellation isolation need further tracing.
- **Audio:** native pipeline audio IPC base64-decodes renderer input and passes the buffer to NativePipelineManager without a handler-level size check; actual upstream bounds, source-type validation, and pipeline state checks remain open.
- **Code execution:** `live-interview:execute-code` constructs CodeExecutor without persisted engine configuration. The active preload API did not contain a wrapper for this channel. CodeExecutor supports remote Judge0/custom HTTP calls and local JavaScript VM/Python child-process fallback; reachability and safety assumptions remain unresolved.
- **Phone mirror positive controls:** PhoneMirrorService defaults to loopback, enables 0.0.0.0 only on explicit LAN opt-in, authenticates HTTP/WS with a 24-byte random token and timing-safe comparison, applies rate limiting, and ignores inbound application messages.
- **Cropper:** direct cropper-confirmed/cancelled events are not sender-bound despite rectangle validation; see IPC-002.
- **Window security:** active launcher/overlay/settings/model-selector helpers use nodeIntegration=false and contextIsolation=true; launcher/overlay set webSecurity outside development. No explicit sandbox or navigation/window-open/permission hook was located in the inspected helper files. Complete app-wide navigation and permission coverage remains open.


## RAG, Knowledge Base and audio lifecycle — audit run 4
- **Premium profile dependency:** `.gitmodules` declares root `premium`, but the current tree lacks `premium/electron/knowledge/KnowledgeOrchestrator` and `KnowledgeDatabaseManager`; `main.ts` catches the failed require and leaves the orchestrator null. Package build file patterns do not include a root premium folder. Profile IPC therefore reports the knowledge engine as uninitialized in this checkout. See INT-001.
- **RAG API:** Active preload exposes meeting/live/global queries, cancellation, processed status and queue controls. Query handlers stream chunks back to the invoking renderer. Meeting IDs are passed from the renderer into RAGManager; there is no separate account/tenant model in this local desktop application. Cancellation uses a process-global map keyed by meeting/global ID rather than the initiating renderer; cross-window cancellation is possible.
- **Knowledge Base:** The separate local KnowledgeBaseService stores its index under userData and accepts base64 documents rather than arbitrary paths. It normalizes names with basename, allowlists .txt/.md/.json/.csv/.pdf, and enforces 10 MiB/file, 100 files, 500,000 extracted characters, 500 chunks/file and 5,000 total chunks.
- **NativePipelineManager:** The inspected processAudioChunk method uses incoming bytes for silence detection and speaker diarization only; it does not store raw audio. IPC handler has no size limit, but no matching method is exposed by the active preload; reachability is unestablished.
- **Meeting/audio lifecycle:** Start returns to renderer before audio initialization; a deferred task creates/wires capture and STT, starts system+mic channels and starts live RAG indexing. Stop immediately flips session state and stops captures/finalizes STT, then background teardown drains trailing finals, stops STT, flushes/stops JIT RAG, processes the completed meeting, destroys native captures and clears listeners.
- **Still open:** Native capture implementation and buffer sizing, chunk formats, thread/resource ownership, error recovery, STT transport writes, and provider data-scope enforcement across RAG embeddings and retrieval.


## Native audio capture and buffering — audit run 5
- **Main-process flow:** SystemAudioCapture and MicrophoneCapture emit Buffer chunks; `wireSystemCapture` and `wireMicCapture` set the STT sample rate from the actual capture device, apply optional JS noise suppression, and call the selected STT provider's `write()`. Mock Interview Mode routes mic audio to interviewer STT; Only Interviewer Mode drops mic chunks before user STT.
- **System capture:** Rust NAPI SystemAudioCapture starts a background thread and selects CoreAudio Tap/SCK on macOS or WASAPI loopback on Windows. Linux/other platforms use an unsupported stub. SystemAudioCapture creates the monitor lazily in start().
- **Microphone capture:** Rust NAPI MicrophoneCapture creates a CPAL stream eagerly in its constructor and starts it later. The CPAL callback only pushes samples to a lock-free SPSC ring and signals a DSP thread.
- **Frames and batching:** native capture processes 20ms frames at the device's native sample rate. Three frames are batched per NAPI callback (60ms) with a 100ms partial-batch flush timeout; DSP poll fallback is 5ms. WebRTC VAD receives a decimated 16kHz view, but the emitted audio remains at native rate and main updates the STT provider's sample rate.
- **Ring capacities:** microphone and Windows WASAPI use 32,768 f32 samples (~680ms at 48kHz); macOS CoreAudio and SCK use 131,072 samples (~2.73s at 48kHz). These are bounded low-latency transport queues, not long-term audio retention.
- **Overflow observability:** producer push outcomes are ignored in CPAL/WASAPI/CoreAudio/SCK paths; if the ring is full, dropped samples may not be surfaced. This is an open reliability review (AUD-001), not a reproduced failure.
- **Windows device-role note:** WASAPI implementation comments describe default eMultimedia/eConsole or explicit device selection and do not separately track eCommunications. Validate Teams/Zoom/communications endpoint routing on Windows hardware.
- **Stop/release:** TypeScript wrappers flip recording state immediately, defer native stop to setImmediate, and clear event listeners during destroy. Rust stop joins its capture thread; microphone stop pauses/drops CPAL stream so a later start recreates it.
- **Open:** inspect audio recovery after device unplug/route changes, STT adapter buffering/write/flush/stop semantics, exact memory bound under stalled JS/NAPI queues, and whether a separate 30-second RAM audio history buffer exists elsewhere in the repository.


## Additional STT provider lifecycle — audit run 9
- Inspected `electron/audio/ElevenLabsStreamingSTT.ts` (390 lines), `src/config/stt.constants.ts`, relevant `electron/main.ts` provider-factory and meeting-stop ranges, and the REST STT implementation.
- ElevenLabs has two implementation paths in the repository: a realtime WebSocket class selected by the active `main.ts` factory (line 1156), and a REST configuration path in `RestSTT.ts` (provider union/config and multipart upload). The UI provider constants describe the REST endpoint/model while the runtime factory selects the separate realtime class; this dual-path arrangement needs settings/test reconciliation.
- Verified static lifecycle gap STT-007: `ElevenLabsStreamingSTT.finalize()` returns without flushing when the socket/session is unavailable (lines 115-137); `stop()` clears pre-session `buffer` and the partial `pcmAccumulator` (lines 87-112). Main's Stop path finalizes at lines 3020-3021, waits 250ms, then stops at ~3045. A reconnect/session-not-ready window can therefore discard queued audio. No matching ElevenLabs-specific test file exists in the recursive tree.
- Speechmatics remains advertised in `src/config/stt.constants.ts:126-135`, but the active runtime factory inspected in `main.ts:1106-1248` has no Speechmatics branch; this supports the existing STT-006 wiring-gap finding. `RestSTT.ts` contains a Speechmatics endpoint-specific form injection, but this alone does not wire a provider into the factory.
- No tests/build/typecheck/provider integration or network test was run. Provider audit remains partial; no source files were changed.

## STT configuration bridge and REST provider audit — audit run 10
- Re-read all five audit records and the full manifest before source work. Branch source-audit-NativelyTrial-1 HEAD at start: b86a5e18603be2f007191e7960c2971a1224eefc; this matched the prior run-9 documented current HEAD. Compared run-9 checkpoint b6557f225de5aa22ee5abac4c873c9593d0da9eb to current HEAD: five commits ahead, and the compare API lists exactly the five AUDIT documents; no source/config/test/workflow changes occurred. Recursive tree is 3,396 entries, not truncated.
- Inspected full electron/audio/RestSTT.ts (provider map, constructor, language/key setters, buffers, flush/upload and WAV conversion); electron/audio/ElevenLabsStreamingSTT.ts (active WebSocket provider); relevant ranges in electron/main.ts (factory, status broadcasts and meeting Stop), electron/ipcHandlers.ts (provider/config/test handlers), electron/preload.ts, src/types/electron.d.ts, src/config/stt.constants.ts, src/components/SettingsOverlay.tsx, and electron/services/CredentialsManager.ts.
- REST-002 added: Groq model override is applied by RestSTT constructor but lost when setRecognitionLanguage() reconstructs the provider config; main.ts unconditionally invokes that setter after passing the stored model override. This is a verified static configuration defect; no runtime test.
- STT-003/STT-005 cross-trace refined: SettingsOverlay saves custom STT through setCustomSttConfig and invokes testSttConnection with an extra params object; active preload has no setCustomSttConfig wrapper and its test wrapper forwards only provider/key/region. Even if invoked directly, main's custom-stt branch reads endpoint but omits it from RestSTT constructor; RestSTT's provider union/config map excludes custom-stt, and its constructor indexes the map without a guard. CredentialsManager and preload provider unions also omit custom-stt while IPC accepts it.
- Speechmatics nuance: stt.constants.ts advertises Speechmatics, but SettingsOverlay migrates a stored Speechmatics selection to Sherpa when loading settings (454-460). Direct IPC still accepts it; main factory has no Speechmatics branch and unknown-provider path falls back to Google. Thus the user-facing settings migration partially masks, but does not remove, the underlying IPC/runtime mismatch.
- ElevenLabs dual-path note: main.ts actively selects ElevenLabsStreamingSTT; the separate RestSTT and constants declarations describe the REST /v1/speech-to-text multipart path. Settings labels it Scribe Realtime. This is an implementation/configuration split requiring explicit UI and test contract reconciliation; no dedicated ElevenLabs test file was found in the recursive tree.
- REST-001 reconfirmed: terminal stop() sets inactive then calls async flush; if residual PCM is below 4,000 bytes the flush returns without consuming it, and a later start() resets the buffer. finalize() also uses the same threshold. This is a conditional short-final-utterance loss path.
- Manifest changed only the inspected stt.constants.ts row from NOT_STARTED to IN_PROGRESS; RestSTT and SettingsOverlay evidence notes were refined. No file was marked AUDITED. No source files were modified; no tests/build/typecheck/network/hardware test was run.
- Exact next checkpoint: inspect OpenAIStreamingSTT custom-base-URL construction, URL validation, redirects, DNS/private-address handling and caller-supplied endpoint flow; trace equivalent custom LLM endpoint policy and dnsHelpers protections; then reconcile custom STT UI bridge with its tests and provider-data-scope rules. Continue only with source evidence and keep every source/test file read-only.

## Current status (after audit run 10)
- Overall: NOT COMPLETE; no defensible overall percentage established.
- Manifest: 62 IN_PROGRESS, 2,863 NOT_STARTED, 0 AUDITED (2,925 rows). IN_PROGRESS remains partial inspection only.
- New finding: REST-002 (Groq model override lost when language config is rebuilt). Existing STT-003/STT-005 custom-STT defects received additional cross-layer evidence; STT-006 Speechmatics behavior was refined; REST-001 was reconfirmed.
- Category gates remain open. Runtime tests, builds, provider network tests, Windows hardware tests and full IPC matrix are not complete.
- No Natively source/configuration/test/workflow changes or repairs were made.


### 2026-12-14 — Custom endpoint / outbound transport observations
- `OpenAIStreamingSTT.ts`: custom base URL becomes a REST endpoint; the REST axios request is not wired to `dnsHelpers.streamingStttWsOptions`. DNS helper is only passed to WebSocket construction for the fixed vendor endpoint.
- `LLMHelper.ts`: `chatWithCurl` uses `validateUrlForSsrf`; `executeCustomProvider` and `streamWithCustom` duplicate interpolation and use global `fetch` without the helper. These are separate live paths, not protected by the cURL-only validation call.
- `curlUtils.ts`: helper blocks selected literal IPv4 private/loopback patterns and certain schemes, but does not resolve/pin DNS or validate redirect hops; IPv6/private representations require test coverage. A URL-only precheck is not a complete network boundary.
- `ipcHandlers.ts`: custom OpenAI STT URL setter persists the supplied string and triggers provider reconfiguration; custom provider save handler checks payload shape / placeholder presence but not outbound destination. Full sender authorization matrix remains open.
- These findings are static path observations; no network tests, DNS manipulation, redirect tests, or runtime exploit attempts were performed.


## Audit run 12 — custom provider and STT configuration architecture
- Current branch HEAD inspected: `e28476ffbeb21698f44a8eaa726e90ba803cc84d`.
- Custom OpenAI-compatible STT uses a distinct configuration path: SettingsOverlay → preload `setOpenAiSttBaseUrl` → IPC `set-openai-stt-base-url` → CredentialsManager `setOpenAiSttBaseUrl` → STT pipeline reconfiguration → `OpenAIStreamingSTT.deriveRestEndpoint()` → Axios multipart `_restUpload()`. The endpoint is user-configurable; the REST transport does not inherit WebSocket DNS options.
- A separate UI concept for `custom-stt` exists in SettingsOverlay and an IPC `set-custom-stt-config` handler exists, but the active preload does not expose `setCustomSttConfig`; its test wrapper also truncates the renderer's fourth options argument. CredentialsManager does not define the custom-STT setters/fields referenced by that handler. Treat this as an incomplete feature bridge, distinct from the OpenAI base-URL setting.
- Custom LLM providers are stored as cURL templates and selected through IPC. `executeCustomProvider` and `streamWithCustom` are distinct fetch transports; `chatWithCurl` is a separate Axios transport with a URL validator. Do not assume the validator covers all three.
- Outbound provider data-scope enforcement is present and has tests in `ProviderGatewayPolicy.test.mjs`; these tests do not provide destination-network/SSRF coverage.
- Lockfile records Axios 1.21.0; package adapter/redirect internals were not inspected in this batch. No runtime tests were executed.


## 2026-12-17 — Custom STT/HTTP transport cross-layer re-verification
- Custom STT has a multi-layer contract mismatch: renderer configuration methods are absent from preload; test parameters are truncated at preload; IPC and main call CredentialManager custom-STT accessors that do not exist in its current class/schema; main reads the custom endpoint but does not pass it to RestSTT; RestSTT provider union/config map has no custom-stt entry. Evidence: SettingsOverlay.tsx:746-779, preload.ts:110,714-724, ipcHandlers.ts:1719-1745,1924+, CredentialsManager.ts:25-58, main.ts:1182-1205, RestSTT.ts:16-24,147-156.
- Axios lock resolution is 1.21.0. Its matching upstream Node adapter installs a redirect callback that strips Authorization/Cookie on cross-origin redirects. This narrows credential-forwarding risk but does not enforce destination policy or block redirect-to-private-network. The custom STT REST request does not configure explicit redirect restrictions or per-hop DNS/IP validation.
- Custom LLM non-streaming and streaming custom-provider methods remain independent global-fetch sinks; cURL validation is not a shared transport boundary.
- No test execution, live redirect, DNS rebinding, IPv6 probe or build was performed. Treat dependency-source review as static evidence only.


## IPC trust-boundary review — run 14 (2026-12-18)
- Active BrowserWindow families reviewed: launcher/overlay (`WindowHelper.ts:208-224,359-380`), settings (`SettingsWindowHelper.ts:180-210`), model selector (`ModelSelectorWindowHelper.ts:137-180`), cropper (`CropperWindowHelper.ts:422-437`). All use `path.join(__dirname,"preload.js")`; nodeIntegration is disabled and contextIsolation enabled in each inspected configuration. Launcher additionally sets webSecurity to `!isDev`; remaining helpers rely on Electron's default because no explicit value appears in their constructor options. No explicit sandbox value was found in those inspected options; do not interpret omission as sandbox disabled without checking Electron 45 defaults/runtime.
- Shared preload means window roles are not capability-separated at the bridge layer. The same API declaration/object contains provider management, credential metadata, screenshots, cropper, audio and other privileged IPC wrappers. Per-channel main-process authorization must therefore be reviewed against the invoking BrowserWindow/frame.
- `safeHandle` does not implement sender authorization. The selected custom STT/provider handlers ignore their event argument. Cropper direct event listeners also do not bind the event sender to the active cropper window. IPC-001 and IPC-002 remain open pending complete matrix and runtime validation.
- Positive controls observed: nodeIntegration:false and contextIsolation:true in all five active helper configurations; API key values returned by get-stored-credentials are masked; custom provider save has basic shape and {{TEXT}} checks. These do not replace origin/window authorization or endpoint validation.
- Navigation/window-open/permission review is incomplete. No explicit `setWindowOpenHandler`, `will-navigate`, or permission request/check hook was found in the bounded active helper/main inspection. Need complete global registration search and test actual packaged/dev navigation behavior.


## Audit run 15 — file/screenshot boundary and cropper flow (2026-12-19)
- Reverified the active path: renderer preload `getImagePreview(path)` → `ipcHandlers.ts:get-image-preview` → `AppState.getImagePreview` → `ScreenshotHelper.getImagePreview` → `fs.promises.readFile`. The IPC handler has no path policy; the service trusts the path. `take-screenshot` and `capture-and-process-screenshot` generate app-owned paths internally, but the separately exposed get-preview method accepts arbitrary renderer input.
- Analysis path: `Settings/renderer` can invoke the shared preload `analyzeImageFile(path)`; main checks only lexical userData prefix before calling `LLMHelper.analyzeImageFiles`. Vision fallback routes image paths into provider-specific reads / `processImage`. Provider-data-scope checks govern outbound screenshot sharing but do not canonicalize local path access.
- Delete path: `delete-screenshot` uses lexical userData prefix then `ScreenshotHelper.deleteScreenshot` calls `unlink`. Parent symlinks and concurrent path replacement were not tested. A final symlink component is unlinked as a link rather than following its target; distinguish this from parent-component traversal.
- The reusable `validateImagePath` helper in `curlUtils.ts` does successful realpath resolution and rejects a resolved path outside the allowed roots. The active IPC paths inspected do not call it. Correct prior notes that attributed the primary gap to successful-realpath acceptance; the evidence supports bypassed enforcement in the handlers.
- Cropper flow: `src/components/Cropper.tsx` calls `cropperConfirmed` on valid pointer selection and `cropperCancelled` on Escape; preload sends global IPC channels; `CropperWindowHelper.ts` handles them process-wide without sender identity checks. Confirm has rectangle validation; cancel has no payload/sender validation. This is distinct from screenshot file access.
- No tests were run. Test file inventory/caller coverage remains incomplete; no runtime sender spoof or symlink tests were performed.

### Manifest integrity blocker
The fetched manifest has 2,925 physical data lines but is not valid seven-column CSV globally: inspected examples show quote runs, stray separators, and notes split across apparent columns. Nine inspected rows were rewritten as valid seven-column records, preserving status as IN_PROGRESS and consolidating the evidence summary. All other rows remain untouched; do not infer that global manifest integrity is restored.


### Manifest final parse verification — run 15
The initial run-15 post-write parse identified nine six-column records, all among the nine rows rewritten for this batch. Those rows were corrected with a seventh notes column. A final full-file parse now confirms 2,925 data rows, seven columns in every row, balanced quoting, and zero malformed rows. Status counts are 65 IN_PROGRESS, 2,860 NOT_STARTED, and 0 AUDITED. The earlier statement that nine malformed rows remained elsewhere is superseded and withdrawn. Inventory-to-tree reconciliation remains open independently of CSV syntax.


## 2026-12-20 — Screenshot capture, queue ownership and renderer bridge
- ScreenshotHelper owns userData/screenshots and userData/extra_screenshots. UUID paths are generated internally; queues cap at five and unlink oldest. Selective captures enter screenshotQueue.
- Capture IPC and main shortcut capture-and-process create and preview files in main. get-screenshots maps internal queue entries to previews.
- Shared preload exposes safer main-owned capture APIs and raw getImagePreview(path)/analyzeImageFile(path). All active windows use the same preload; bridge does not constrain caller role.
- ScreenshotQueue/ScreenshotItem are presentation components; they consume path/preview and delegate deletion by index. Neither directly invokes preview/delete IPC. Parent callback owner remains untraced.
- getImagePreview reads and base64-encodes the complete file without a visible byte cap or image-type check. delete-screenshot checks lexical userData prefix but not queue membership; clearQueues only removes internally maintained queue entries.
- Existing tests lack actual symlink/TOCTOU, oversized preview and sender tests; one service test is largely static source assertions. No tests run.
- Seven already-IN_PROGRESS manifest rows updated with evidence; no statuses changed. Full CSV parser confirms 2,925 data rows and seven fields each.

## Audit run 17 — screenshot renderer flow and inventory reconciliation (2026-12-21)
- Recursive tree at branch tree SHA 5574c9c8799eb522f156b225d4e06e7c29ac2ac8 is complete/non-truncated and contains 3,396 entries, six more than initialization count 3,390. Tree-to-tree comparison and classification of the six entries are outstanding.
- NativelyInterface.tsx is a current caller of captureAndProcessScreenshot; raw getImagePreview is fallback only. No direct analyze/delete/getScreenshots/ScreenshotQueue references in that component; repository-wide absence is not established.
- Fetched manifest contains malformed serialization in inspected rows despite prior run-16 parse-success claim. NativelyInterface manifest size 121528 vs tree 120672 while SHA matches. Full syntax/path/SHA/size reconciliation reopened; do not rely on status totals until independently parsed.
- No test/build/typecheck/runtime validation was run.

## 2026-12-22 — Run 18: screenshot queue wiring and inventory reconciliation
- `src/_pages/Queue.tsx` is the immediate parent candidate for ScreenshotQueue: import at line 3; React Query getScreenshots at 48-64; handleDeleteScreenshot at 75-92 calls deleteScreenshot(path). The returned JSX does not render ScreenshotQueue, and the callback is not passed. The component is therefore disconnected in this page; page routing and other mounts remain to be traced.
- ScreenshotQueue maps its first five items and forwards index deletion callback; ScreenshotItem displays preview and invokes callback. No IPC is called by either leaf component.
- Queue page uses getScreenshots data for QueueCommands and passes screenshot paths to streamGeminiChat on screenshot-taken. NativelyInterface coding-help path uses main-owned captureAndProcessScreenshot and only falls back to getImagePreview for the returned path.
- Shared preload still exposes raw-path getImagePreview/analyzeImageFile/deleteScreenshot methods; inspected IPC handlers do not bind sender/frame. The main-owned capture path returns path+preview and is the safer ordinary flow.
- Tree/manifest/import inventory reconciliation: baseline tree 3,390 entries vs current 3,396; all six additions are the AUDIT directory and five audit documents. Current tree has 2,930 blobs; manifest has 2,925 records. All manifest paths exist, all blob SHAs match, and the five unmanifested blobs are exactly the five AUDIT files. One manifest size was stale for Cropper.tsx (12,612 vs tree 12,626) and corrected. Import report 2,922 extracted equals current source-root blob count; 337 skipped entries are 335 generated/dependency, one possible-secret .env (not opened), and one 130,672,026-byte Sherpa decoder model. Model inclusion/provenance remains open.
- No tests/build/typecheck/runtime security tests/native/Windows validation. No application files changed.


## Run 19 architecture trace — active renderer roots and screenshot APIs (2026-12-23)
- Current branch at run start: `05df69b68f6d67dfb5caba43e3a464eb856bbe14`.
- `src/App.tsx:29-43` identifies window roles from query parameters and early-returns Cropper, Settings and ModelSelector; overlay/default renders NativelyInterface; launcher branch renders Launcher (approximately lines 475-535). No router or Queue import is present in App.tsx.
- Complete `src/components/Launcher.tsx` inspection found no Queue/ScreenshotQueue import, route, dynamic import, or screenshot API calls. The Queue page is not mounted through the inspected App/Launcher component graph. Repository-wide reachability remains open because GitHub code search indexes only the default branch and the connector has no recursive tree search action.
- Screenshot API flow currently established: NativelyInterface fallback → preload.getImagePreview → get-image-preview IPC → AppState/ScreenshotHelper; main-owned captureAndProcessScreenshot returns path+preview. Queue.tsx uses getScreenshots/deleteScreenshot but is not mounted in the inspected root. ScreenshotQueue and ScreenshotItem form a valid leaf component chain but have no established active parent.
- Preload API at `electron/preload.ts:454-459,588-590` exposes getScreenshots/deleteScreenshot/getImagePreview/analyzeImageFile; the same shared preload is configured for multiple BrowserWindow roles (previously documented in WindowHelper/SettingsWindowHelper/ModelSelectorWindowHelper). Role-scoped API separation is not present in this inspected preload surface.
- IPC handler registration count independently verified: exactly 269 safeHandle registrations in `electron/ipcHandlers.ts` (4,702 lines). `safeHandle` at 34-37 is registration-only. Full channel-to-window/frame policy matrix remains incomplete.
- Licensing: `isProOrTrialActive` at 48-50 returns true; license IPC handlers at 97-114 return force-unlocked/no-op results. This is behavior, not yet a defect classification; source distribution policy must be confirmed.

### Open evidence limitations
- Branch-specific whole-repository code search/tree enumeration unavailable through current GitHub connector; default-branch code search cannot prove current branch caller absence.
- No executable tests, typecheck, production build, runtime IPC tests, symlink tests, or Windows validation performed.


## 2026-12-24 — Run 20: credential and STT provider architecture
- Current branch resolved to checkpoint 8e7c5a74ba4d370cad9998d05b353f7351fa01c6; compare reports identical, no intervening commits.
- CredentialsManager stores typed provider state in StoredCredentials; the declared STT union excludes custom-stt and there is no custom STT schema/accessor implementation in inspected class lines 1-520. IPC currently assumes such accessors exist. This is a cross-layer schema/API mismatch.
- Main STT factory reads custom endpoint/model/key but RestSTT constructor accepts only provider/key/model/region. RestSTT provider union/config map lacks custom-stt and uses fixed endpoint definitions. Endpoint is not propagated. Custom STT path is not operationally coherent in this source snapshot.
- Preload STT bridge also omits custom-stt from setSttProvider type and has no setCustomSttConfig bridge in lines 705-770.
- Credentials IPC masks key values, which is a positive control. The Google service-account path is returned in the same response; its renderer consumer and necessity remain unverified.
- Custom provider persistence is asymmetric: save-custom-provider has basic payload shape and placeholder checks; save-curl-provider lacks equivalent visible validation. Both are privileged persistence and later execution paths; trace renderer callers and downstream command construction before concluding exploitability.
- No execution/typecheck/tests/build or network probe; findings are source-only.


## 2026-12-25 — Run 21: credential storage, trial lifecycle and execution-engine integration
- Encrypted credential store: `CredentialsManager.ts:545-616` uses safeStorage for `credentials.enc`, avoids plaintext fallback and removes legacy plaintext files. Main initializes it before helper credential loading and calls scrubMemory on before-quit. Save failures are swallowed while representative IPC setter returns success; see CRED-001.
- Separate `SettingsManager` persists `settings.json` as plaintext JSON. Its schema includes execution-engine authToken and custom headers. The registered set handler stores these values and CodeExecutor uses them in outbound auth headers. However, active preload lacks get/set/test execution-engine methods; storage reachability is conditional pending other callers. See CRED-002 / EXEC-001.
- Execution-engine feature: SettingsOverlay mounts ExecutionEnginesSettings, but component API calls are absent from active preload and electron.d.ts. IPC endpoints exist. Live-interview execute-code creates CodeExecutor with no stored engine config, so inspected execution path defaults to local Judge0 and ignores custom engine configuration. Static integration gap; tests/build not run.
- Custom provider networking: chatWithCurl calls validateUrlForSsrf; executeCustomProvider and streamWithCustom do not. The helper checks literal URL/hostname forms and does not resolve/pin DNS or validate redirects. Preserve user-approved local endpoints as explicit policy but enforce destination policy at every actual sink. See NET-004.
- Trial lifecycle: trial token is stored in encrypted CredentialsManager; start response strips trial_token and local status returns presence/timestamps. Live trial status returns server JSON unchanged and lacks test coverage. App.tsx polling effect is not role-gated, so each non-cropper App renderer may poll every 30 seconds although trial UI is launcher/default-only. See TRIAL-001 and open response-projection review.
- License settings UI reads license details and offers activation/deactivation, while current IPC returns force-unlocked/no-op results. Intended distribution policy still required before classifying behavior as a defect.
- No tests/build/typecheck/runtime validation executed.

### Run 21 branch inventory
- Recursive Git tree retrieved from the branch HEAD tree object: 3,396 entries, `truncated=false`. This is branch-specific path inventory; it does not substitute for content-wide source search.
- Compare from run-19 checkpoint to run-20 final checkpoint contains only the five authorized AUDIT document changes; inspected source blobs match current branch tree SHAs.


## Execution-engine architecture re-verification — run 22 (2026-12-26)
- Active settings path: SettingsOverlay.tsx:1607 mounts ExecutionEnginesSettings; the component calls optional getExecutionEngines/setExecutionEngines/testExecutionEngine methods (ExecutionEnginesSettings.tsx:26-65). These are absent from the full active electron/preload.ts and src/types/electron.d.ts. Main handlers exist at ipcHandlers.ts:2490-2538. Missing methods resolve as undefined; UI state changes do not persist through this bridge.
- Live execute path: ipcHandlers.ts:4557-4566 registers live-interview:execute-code and constructs CodeExecutor with no config. The full active preload contains no method/channel for this handler. CodeExecutor.ts:51-108 therefore uses defaults: Judge0 at localhost:2358 and empty custom-engine list. execute() only selects enabled custom engines passed into the constructor; otherwise it attempts Judge0 and then local fallback.
- CodeExecutor.ts:126 has a numeric exit-code normalization precedence defect: numeric 1 maps to 0 and numeric 0 maps to 1 in the custom response path. The custom adapter path is latent until custom-engine configuration is wired.
- Local fallback at CodeExecutor.ts:160-180 uses vm.runInContext for JavaScript and execSync for Python. No OS/container isolation was established. Treat this as a conditional trust-boundary risk, not proof of exploitability.
- SettingsManager.ts:30-38,94,180-185 includes auth tokens and arbitrary custom headers in plaintext userData/settings.json. This is distinct from CredentialsManager's safeStorage-backed store. Reachability remains conditional because the active execution-engine bridge is absent.
- Full-file inspection found only two CodeExecutor instantiations in ipcHandlers.ts: the test handler and live execution handler. GitHub code search returned no additional matches, but index availability is insufficient to establish repository-wide absence. Obtain branch-capable checkout/search before closing caller inventory.
- No execution-engine tests, typecheck, build, runtime invocation, endpoint request or sandbox test was run.



## 2026-12-27 — Run 23: Google service-account and credential lifecycle
- Encrypted pointer persistence: `CredentialsManager.ts` declares `googleServiceAccountPath` in StoredCredentials and exposes getter/setter; saveCredentials serializes the object through safeStorage into `credentials.enc`. The JSON credential document itself remains at the external user-selected path; the application stores the path, not a copy of the private-key file.
- Selection path: `preload.ts:68,678` exposes selectServiceAccount. `ipcHandlers.ts:3293-3315` uses Electron's native open-file dialog with a JSON filter, calls `AppState.updateGoogleCredentials(filePath)`, and persists the path. The dialog filter is a chooser hint, not schema validation. No service-account JSON parse/shape validation was observed in this handler.
- Runtime path: `main.ts:3374-3386` writes GOOGLE_APPLICATION_CREDENTIALS and calls setCredentials on existing interviewer/user GoogleSTT instances. Startup at `main.ts:4507-4515` loads the encrypted stored path or environment fallback before createWindow; the fallback path is persisted when no stored path exists. `GoogleSTT.ts:18-55` uses the path as SpeechClient keyFilename and reconstructs the client on setCredentials.
- Renderer data minimization: `ipcHandlers.ts:1589-1613` returns the absolute path through get-stored-credentials; shared preload exposes it at `preload.ts:77,687`. `SettingsOverlay.tsx:402,461-464,1435` stores it but uses only truthiness for the provider Saved badge. Raw path is not required by this inspected UI; see CRED-003. Sender/frame policy remains part of IPC-001.
- Removal/lifecycle: CredentialsManager.clearAll removes credentials.enc and a legacy plaintext fallback after scrubMemory, but no caller was found in inspected main/ipc/preload/SettingsOverlay. No dedicated service-account path clear method or clear control was found in inspected SettingsOverlay. The external JSON file is not removed by clearAll. A stale/moved external file path can remain persisted; runtime failure behavior on a missing/invalid file was not exercised.
- Test coverage: CredentialStorage.test.mjs checks source text for plaintext fallback and settings-log redaction. It does not instantiate Electron safeStorage, test actual encryption/decryption, fault injection, Google path selection, invalid/missing credential files or removal. Not executed.
- Search limitation: recursive Git tree returned 3,396 entries with truncated=false, but the branch-specific code-search API returned 0 results with incomplete_results=true. Inspected SettingsOverlay and AIProvidersSettings only; no repository-wide negative claim about selector or clearAll call sites is justified. Need branch-capable content search/read-only checkout.



## 2026-12-27 — Run 23 import/tree reconciliation recheck
- `NATIVELY_IMPORT_REPORT.md` blob `390eae622022cf90b984a3689d798f4dd2fb9a38` contains exactly 337 skipped rows: 335 generated/dependency-folder artifacts, one possible-secret `.env` (358 bytes, not opened), and one over-95-MiB Sherpa decoder (130,672,026 bytes).
- Current recursive tree `5ac28f8e6ae43fd4769307571a9d7466d6d7ee86` is untruncated: 3,396 entries / 2,930 blobs. It contains 2,922 source-root blobs and eight repository-level blobs. The manifest has 2,925 rows: 2,922 source-root files plus root workflow, import report and README. The five audit documents are the other five repository-level blobs and are intentionally not manifest rows.
- The skipped .env and Sherpa decoder are both absent from Git tree. Do not open or copy the possible secret. The missing decoder remains a packaging/provenance blocker; Sherpa's expected resource set must be verified against actual release artifacts before closure.


## 2026-12-28 — Run 24: Google credential projection and STT settings key flow
- Re-verified CredentialsManager encrypted path storage and path-only Google SpeechClient use: CredentialsManager.ts:25-58,119-128,498-525,545-616; main.ts:3374-3386,4507-4515; GoogleSTT.ts:18-55. External JSON file is referenced, not copied into credentials.enc.
- Renderer data minimization remains incomplete: get-stored-credentials returns absolute googleServiceAccountPath (ipcHandlers.ts:1589-1613); select-service-account also returns selected path (3293-3315), and shared preload exposes both APIs. SettingsOverlay uses the stored path only for a Saved badge. Global selector caller inventory remains blocked by lack of branch-capable code search.
- Positive control: STT provider keys in get-stored-credentials are suffix-masked (ipcHandlers.ts:1628-1644); no raw STT key is returned in the inspected projection.
- UI contract defect STT-008: SettingsOverlay loads the masked previews into sttKeys state (461-490), binds state as the input value (about 1451), and forwards it to test/save handlers (665-705,738-765). Save/Test can therefore submit the placeholder as if it were the actual secret. The stored main-process key remains intact unless the user action passes a masked value that is subsequently accepted and persisted. Runtime component test not run.
- CredentialStorage.test.mjs:14-50 is source-text assertion coverage, not safeStorage execution or IPC contract coverage. No tests were run.
- No application source, tests, configuration, dependencies or workflows changed. Only audit records were updated.


## Architecture evidence — audit run 25 (2026-12-29)

### Audio capture and STT lifecycle
- `electron/main.ts:1650-1720` wires microphone data to the selected STT instance (including noise-suppressed and mock-interview routing); system capture is wired through the corresponding system pipeline. Meeting start initializes providers and starts capture/STT; stop halts capture, calls provider finalize, waits a bounded drain window, then stops STT.
- `electron/audio/MicrophoneCapture.ts`: eager Rust monitor construction; start callback forwards owned Buffer chunks only while recording; stop flips JS state immediately and defers native teardown with setImmediate; destroy removes listeners and nulls monitor.
- `electron/audio/SystemAudioCapture.ts`: lazy Rust monitor construction in start; sample-rate polling timers are tracked/cancelled; late chunks are dropped after stop; teardown is deferred.
- `electron/audio/LocalWhisperSTT.ts:180-270`: worker/VAD start; stop flushes VAD finals, tracks queued/in-flight final requests, and retains worker when draining; `LocalWhisperStopFlush.test.mjs` asserts source wiring but is not an executable runtime proof.
- `electron/sidecar/SidecarIntegration.ts` gates on configured Sherpa provider and manages two workers; `sttSidecarWorker.ts` loads Sherpa encoder/decoder/tokens and optional Silero VAD, uses a private 5-second Float32 queue, synchronously drains 512-sample frames and flushes VAD on stop. No reference from inspected main.ts; active sidecar integration not established. The separate sidecar/audioRingBuffer.ts class is not imported by the inspected worker.
- `electron/live-interview/AudioPipeline.ts` is a no-op/dummy fallback: start logs and returns without setting running. Its caller/feature role is unresolved.
- Native Rust source, device enumeration internals, WASAPI/CPAL thread behavior and Windows runtime remain unaudited.

### RAG, embeddings and local Knowledge Base
- `RAGManager.ts` preprocesses transcript segments, chunks them, saves chunks and optional summaries, queues embeddings, and supports meeting/global query plus JIT live indexing.
- `LiveRAGIndexer.ts` buffers transcript segments; a 30-second timer processes after at least three new segments, saves chunks, embeds sequentially, and flushes remaining segments on stop.
- `EmbeddingPipeline.ts` persists queue state in SQLite, resets stale processing rows on startup, retries provider failures with backoff, falls back per meeting to local embeddings after primary retry exhaustion, and applies an embedding timeout.
- `EmbeddingProviderResolver.ts` applies provider data-scope policy before OpenAI/Gemini embedding providers, then tries local Ollama and bundled local embedding providers. Ollama/local are local candidates, not remote cloud embeddings.
- `RAGRetriever.ts` embeds the query, retrieves chunks, uses summary matches to boost relevant meeting chunks, re-ranks with recency/relevance and applies a token budget.
- RAG deletion discrepancy is recorded as RAG-001: RAGManager describes deleting chunks and summaries but VectorStore.deleteChunksForMeeting only removes chunks; summary rows persist while meeting row remains.
- Local Knowledge Base UI → preload → IPC → KnowledgeBaseService flow is traced. The service stores its JSON index under app userData; input is base64, basename-normalized, extension/size/count/chunk limited, and PDF parsing uses pdf-parse. IPC sender/frame policy remains open. Prompt injection of local reference text is explicitly described as supporting material in the inspected IPC prompt assembly; no injection exploit was demonstrated.
- Existing tests inspected are primarily source-level assertions or built-output tests. No tests were executed in this run.


## Architecture evidence — audit run 26 (2026-12-30)

### RAG/database deletion paths
- `RAGManager.deleteMeetingData():328-350` calls VectorStore.deleteChunksForMeeting and clears embedding_queue. It deletes the meetings row only for the transient `live-meeting-current` ID.
- `RAGManager.reprocessMeeting():356-405` invokes deleteMeetingData, then reloads the meeting and retains its row; summary recreation is conditional on detailedSummary/summary being present.
- `VectorStore.deleteChunksForMeeting():353-378` removes dimension-specific vec_chunks entries and chunks only. It does not remove chunk_summaries or vec_summaries. Summary save/embedding/search paths are at `VectorStore.ts:425-461` and later search methods.
- `DatabaseManager.deleteMeeting():1218-1228` directly deletes the parent meeting row. Its schema declares ON DELETE CASCADE on transcripts, ai_interactions, chunks and chunk_summaries (`DatabaseManager.ts:146-190`), but the constructor path inspected at lines 55-120 does not set PRAGMA foreign_keys. SQLite default is off unless enabled per connection. Runtime value was not queried, so cascade behavior is not claimed as observed.
- `DatabaseManager.clearAllData():1268-1285` explicitly deletes embedding_queue, chunk_summaries, chunks, ai_interactions, transcripts, then meetings in one transaction. This is a different deletion path from deleteMeeting IPC.
- The inspected direct renderer IPC caller is `ipcHandlers.ts:603-605`; branch-wide callers remain unverified because no branch-capable whole-repository content search/checkout was available.

### Local Knowledge Base persistence
- `KnowledgeBaseTab.tsx:90-155` calls getSettings, addDocument, removeDocument, clear and debounced updateSettings; the component reports remove/clear failures from IPC.
- `preload.ts:592-596` exposes the Knowledge Base methods; `ipcHandlers.ts:4679-4701` delegates to the singleton service.
- `KnowledgeBaseService.ts:80-190`: addDocument has rollback on saveIndex rejection. `removeDocument():190-211` and `clear():213-218` mutate in-memory arrays and do not roll them back if saveIndex fails.
- `saveIndex():403-411` writes a shared `index.json.tmp` and renames it to `index.json`. Concurrent mutation serialization and unique-temp behavior are not implemented in the inspected service; runtime race testing was not performed.
- `ipcHandlers.ts:34-37` safeHandle only registers the listener; it does not add sender/frame authorization. The exact allowed windows for Knowledge Base methods remain open in the IPC matrix.
- No tests were run. A test path initially guessed under electron/rag/__tests__ returned 404; recursive tree identifies RetentionAndHybridRag.test.mjs under electron/services/__tests__.

### Audit artifact integrity blocker
- Re-read `AUDIT/FILE_AUDIT_MANIFEST.csv` bytes. Header has seven fields, but sampled data records contain additional malformed/over-quoted fields. Prior run-25 claim that the current fetched file parsed as seven columns is not reproducible from the current contents. Do not rely on its status counts or rewrite it until a lossless standards-compliant parse can preserve every original field and reconcile path, size and blob SHA to the recursive tree.


## Audit run 27 — persistence data-flow re-verification (2026-12-31)

At branch checkpoint d1b1d6c0abbd241782c2ad02e06b1122433e6797:
- DatabaseManager.ts:55-120 configures the connection with WAL and sqlite-vec loading but no explicit foreign-key pragma or readback exists in the full current file. The schema's ON DELETE CASCADE declarations and parent-only deleteMeeting() remain a configuration-dependent risk until the deployed better-sqlite3/SQLite runtime is queried. clearAllData() is separately implemented as an explicit child-first transaction; do not conflate it with single-meeting deletion.
- Knowledge Base mutation is not uniform: addDocument() restores its in-memory arrays after saveIndex() failure, while removeDocument() and clear() do not. All use the same index.json.tmp destination before rename. The renderer only updates its file list after a successful IPC result. This supports KB-001 and leaves shared-temp concurrency as an unverified race risk.
- RAG ordinary reprocessing retains the meeting row and invokes chunk-only cleanup. Summary records and summary vector tables are distinct from chunk/vector deletion, supporting the narrowly scoped RAG-001 retention finding. Full meeting deletion and transient live-meeting cleanup are different paths and require separate runtime/database verification.
- The manifest is structurally parseable (2,925 rows, seven columns; 88 IN_PROGRESS, 2,837 NOT_STARTED, 0 AUDITED) but 2,911 rows have at least one evidence/notes field beginning with quote-run artifacts. Preserve it unchanged until a trusted source or byte-level recovery establishes intended cell values.
- Connector access allowed branch-pinned source reads and recursive tree inspection but did not provide a local native runtime. PRAGMA foreign_keys, SQLite cascade behavior, filesystem failure injection, and concurrent mutation tests remain unperformed. No application source changed.

## Audit run 28 — SQLite dependency and manifest provenance update (2027-01-01)

- Current source package manifest declares better-sqlite3 `^13.0.3`; lockfile pins `13.0.3`. The package postinstall runs `npx @electron/rebuild -f -w better-sqlite3,keytar`, so the lockfile alone does not prove the exact native binary loaded by the packaged Electron application.
- Upstream better-sqlite3 v13.0.3 documentation (tag-pinned `docs/compilation.md`) identifies SQLite 3.53.4 and `SQLITE_DEFAULT_FOREIGN_KEYS=1` in the bundled configuration. This is stronger and more specific than the generic SQLite default OFF rule. RAG-002 must not be presented as a confirmed orphan-data defect; packaged binary compile options and live pragma remain unverified.
- DatabaseManager initialization at lines 88-90 still does not explicitly set or read back `PRAGMA foreign_keys`; deleteMeeting at 1218-1228 relies on parent-row deletion and schema cascades. The dependency default suggests the ordinary upstream binary should enforce cascades, but no runtime test or packaged binary inspection was performed.
- Manifest provenance: branch history contains a clean seven-column snapshot at `92fe937a1f8c0f4bba4b52467f5674cc5c3cff09` (blob `ef8dcd99d9cc4703fdd5ece73698490c300a4a5b`). Later snapshots from the run-19 era onward already contain quote-run artifacts. The clean snapshot predates later evidence and is not a safe full replacement. Preserve it as a baseline for field-by-field reconstruction; do not discard run-19-to-run-27 evidence or rewrite current CSV without a provenance-backed merge.

## Audit run 29 — repository access and validation boundary (2027-01-02)

- Branch-pinned fetch succeeded for all five audit documents; the branch compare from `1464fa12b49c80357bf47cf430279ed00fd2393f` to `source-audit-NativelyTrial-1` returned `identical` (0 ahead, 0 behind).
- Current manifest was retrieved in full and retains quote-run contamination in evidence/notes fields. No cell reconstruction was performed because the connected GitHub interface in this run did not provide a local checkout/archive materialization or a branch-wide recursive content-search facility. Do not infer that a clean historical snapshot is equivalent to current evidence.
- Runtime validation remains unavailable: no packaged Electron/SQLite binary or isolated application test environment was available. The `better-sqlite3` v13.0.3 upstream compile-default evidence remains a dependency-level indication only; no `PRAGMA` output is claimed.
- No new source files were marked IN_PROGRESS or AUDITED. No manifest status changed. No application file was modified.
