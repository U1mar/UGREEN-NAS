# Report Contract — StudioFlow Handoff Readiness Report

This document defines the exact structure and format of the StudioFlow handoff readiness report produced by the knowledge-agent (Step 5). Referenced from SKILL.md.

## Required Sections (in order)

### 1. Project & Scope
- Project name/identifier
- Authorized NAS scope (exact path)
- Failure scenario (client handoff preparation)
- Report mode: report-only or report + proposed layout

### 2. Coverage
- File discovery: files scanned, files with results, errors, inaccessible paths
- Document assessment: documents analyzed, coverage, inaccessible documents
- Dependency verification: items checked, results summary
- Requirement matching: requirements processed, candidates found

### 3. Requirements
One line per atomic requirement:
```
REQUIREMENT-ID, ASSET-TYPE, FORMAT-CONSTRAINT, NAMING-CONVENTION, VERSION-DATE, QUALITY-SPEC, SOURCE-PATH, LOCATION
```
- Every row must have at least one `SOURCE-PATH:LINE` citation
- Rows without resolvable citation → `UNRESOLVED` (never supports Found)

### 4. Evidence Table
Columns:
| REQUIREMENT-ID | ASSET-TYPE | FORMAT | STATUS | CANDIDATE-PATH | EVIDENCE-TIER | UNCERTAINTY | NEXT-ACTION |

- STATUS ∈ {Found, Needs review, Conflict, Not found in searched locations, Inaccessible}
- EVIDENCE-TIER ∈ {1, 2, 3, 4, N/A}
- UNCERTAINTY: free text describing gaps (truncation, missing citation, etc.)
- NEXT-ACTION: one verification step per row (no invented actions)

### 5. Conflicts
One line per cross-document disagreement:
```
REQUIREMENT-ID, CLAIM-A, SOURCE-A, CLAIM-B, SOURCE-B, DISAGREE
```
- Both sources cited; no silent choice

### 6. Gaps & Uncertainties
- Truncated documents (marked TRUNCATED in Requirements)
- UNRESOLVED requirements (missing citations)
- INACCESSIBLE items
- OUT OF SCOPE / UNSAFE items from verification

### 7. Next Steps
One action per Evidence Table row. Verification checks only.

### 8. Verdict
Single-line verdict from decision protocol:
- `HANDOFF BLOCKED`
- `INCOMPLETE`
- `NEEDS USER DECISION`
- `READY FOR APPROVAL`

### 9. Appendix: Handoff Checklist
Checklist format for manual or platform-assisted organization:
- Grouped by asset type (final exports, thumbnails, logos, captions, source files)
- Each item: requirement reference, candidate path, status, user decision needed (Y/N)

### 10. Appendix: Proposed Handoff Layout (conditional)
Only included if user requested layout in Step 5.
- Proposed folder tree with mapped candidate files
- Checklist of items to place in each folder
- No automated writes performed

## Formatting Rules

- All tables in Markdown pipe format
- Every data row traces to a real upstream result
- No invented counts, percentages, or quality claims
- Section 10 is omitted when layout not requested
- Recovery Delta (for rechecks) would be Section 11; not used in this Skill