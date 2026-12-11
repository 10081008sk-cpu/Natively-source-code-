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
