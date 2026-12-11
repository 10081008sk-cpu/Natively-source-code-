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
