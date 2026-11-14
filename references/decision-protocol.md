# Decision Protocol — Evidence Classification

This document defines how StudioFlow classifies evidence when matching requirements to candidate files. It is referenced from SKILL.md and used by the file-agent and knowledge-agent.

## Evidence Tiers

| Tier | Evidence | Allowed Status | Notes |
|------|----------|----------------|-------|
| 1 (strongest) | Exact filename or explicit file reference in a project checklist | Found (requires user confirmation) | Highest confidence; still needs user approval |
| 2 | File type + folder context + date + metadata match | Found or Needs review | Threshold-dependent; reviewer decides |
| 3 | Format and path only | Needs review | Insufficient for Found |
| 4 (weakest) | Vague filename resemblance | Needs review (never Found) | Lowest confidence |

## Cross-Document Conflict Resolution

When two or more project documents disagree on a requirement:
- Surface as **Conflict** with both sources cited
- Never auto-pick or silently choose
- Require explicit user resolution

## Verification Result Mapping (Step 4b → Step 5)

| Step 4b Result | Step 5 Classification |
|----------------|----------------------|
| PRESENT + constraint satisfied | Found |
| PRESENT + constraint unsatisfied | Conflict |
| ABSENT | Not found in searched locations |
| INACCESSIBLE | Inaccessible |
| UNRESOLVED | Needs review |
| OUT OF SCOPE | Needs review |
| UNSAFE | Needs review |

## Verdict Logic (Step 5)

Evaluated in order; first match wins:
1. Any **Conflict** → `HANDOFF BLOCKED`
2. Any **Not found in searched locations** → `INCOMPLETE`
3. Any **Needs review** or **Inaccessible** → `NEEDS USER DECISION`
4. All **Found** → `READY FOR APPROVAL`

## Guarantees

- No numeric completeness percentage is produced
- Media quality is never declared verified
- Empty extraction → `INSUFFICIENT EVIDENCE`
- "Not found in searched locations" never implies global absence
- All classifications trace to cited evidence; no invented rows