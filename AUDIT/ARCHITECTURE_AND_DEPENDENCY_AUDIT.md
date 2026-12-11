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
