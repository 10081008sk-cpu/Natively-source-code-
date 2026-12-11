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
