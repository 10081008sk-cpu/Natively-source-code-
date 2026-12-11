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
