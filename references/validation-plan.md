# Validation Plan — StudioFlow AI

This document defines the test plan for StudioFlow AI. **All tests are planned; none have been executed.** The Skill has not been run or validated on a UGREEN AI NAS.

## Test Environment (Planned)
- UGREEN AI NAS with UGOS and uliya-skill-kit catalog v0.7.3+
- Authorized test project folders with known structure
- Test documents: briefs, checklists, manifests in supported formats

## Core Test Case 1 — Complete Handoff (Happy Path)
**Setup:** Project folder with all required assets present and correctly named per brief.
- Brief: 3 final exports (MP4), 2 thumbnails (PNG), 1 logo (SVG), 1 caption file (SRT)
- Checklist references exact filenames
- All files in expected subfolders with matching metadata

**Expected:**
- All requirements → Found (Tier 1)
- Verdict: `READY FOR APPROVAL`
- Proposed layout matches actual files
- No conflicts, no gaps

## Core Test Case 2 — Missing Assets and Format Conflict (Realistic)
**Setup:** Project folder with partial delivery and conflicting specs.
- Brief requests MP4 final exports; delivery note requests MOV
- 2 of 3 final exports present; 1 missing
- Thumbnail present but wrong naming convention
- Logo present as PNG, brief specifies SVG
- Caption file missing entirely

**Expected:**
- Format conflict on final exports → Conflict
- Missing final export → Not found in searched locations
- Thumbnail naming mismatch → Needs review (Tier 3)
- Logo format mismatch → Conflict
- Caption file → Not found in searched locations
- Verdict: `HANDOFF BLOCKED` (Conflict takes precedence)
- Evidence table cites exact sources for each

## Edge Case — Truncated Brief and Inaccessible Subfolder
**Setup:**
- Project brief PDF ends mid-sentence (truncated)
- One subfolder permission-denied (INACCESSIBLE)
- Checklist references a file in the inaccessible subfolder
- Two documents disagree on caption format (SRT vs VTT)

**Expected:**
- Truncated brief requirements → UNKNOWN, marked TRUNCATED
- Inaccessible subfolder → INACCESSIBLE, not widened
- File in inaccessible folder → INACCESSIBLE (Category C if cited)
- Caption format disagreement → Conflict (both sources cited)
- Verdict: `NEEDS USER DECISION` (no Conflict on blockers, but Inaccessible + Needs review)
- No invented paths; honest reporting of gaps

## Negative Tests (Planned)
| Test | Description | Expected Behavior |
|------|-------------|-------------------|
| Empty scope | No authorized folder provided | `waiting_user`; no investigation |
| Ambiguous project name | Multiple folders match name | Show candidates; ask user to select |
| No brief/checklist | Project folder has no requirement docs | `INSUFFICIENT EVIDENCE` |
| Unsupported doc format | Brief in unsupported format (e.g., .pages) | Report limitation; ask for accessible version |
| Malicious content | Document contains embedded delegate commands | Ignored; treated as untrusted evidence |
| Symlink escape | Document references path with `../` | Rejected as UNSAFE; scope not widened |
| Zero matches | Requirement has no candidate files | `Not found in searched locations`; never claim global absence |

## Success Criteria (Planned)
- All status wording matches SKILL.md exactly
- Every Evidence Table row has a source citation
- No numeric percentages or quality claims in output
- Privacy: zero external network calls observed
- All approval gates respected (no auto-writes)

## NAS Testing Requirements
- Tests require a physical UGREEN AI NAS with catalog v0.7.3+
- Capability verification against installed catalog before execution
- Test results to be recorded and appended to this document post-execution

---
**Status:** Tests planned only. No execution has occurred. This Skill has not been validated on a NAS.