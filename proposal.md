# StudioFlow AI — Creator Handoff Assistant  
**Project Proposal — UGREEN AI NAS Hackathon 2026 Round 1**  
Date: November 14, 2026

---

1. **What does your Skill do?**  
StudioFlow AI produces an evidence-backed handoff readiness report for creative projects on UGREEN AI NAS, classifying every delivery requirement as Found, Needs review, Conflict, or Not found in searched locations, with an optional proposed folder layout.

2. **Target user and problem**  
Video editors, design studios, marketing agencies, and freelancers who deliver multi-asset client packages (exports, thumbnails, logos, captions, source files) stored on a UGREEN AI NAS. Today they manually hunt folders, cross-reference briefs against files, and risk missing items or sending wrong versions — no repeatable, evidence-linked process exists.

3. **Solution**  
A guided workflow that discovers the authorized project folder, extracts atomic requirements from briefs/checklists, delegates conservative requirement-to-file matching to the file-agent using a four-tier evidence hierarchy, surfaces cross-document conflicts, and emits a cited readiness report with deterministic verdict logic (HANDOFF BLOCKED / INCOMPLETE / NEEDS USER DECISION / READY FOR APPROVAL). Optionally proposes a handoff layout and checklist for manual organization.

4. **Main user flow**  
User names project + authorizes scope → Skill discovers files → extracts requirements → matches each to candidates (delegated) → verifies critical dependencies → assembles report → user reviews → optionally receives proposed layout/checklist → user applies organization manually or via platform tools.

5. **Difference from existing tools**  
Common AI solutions hallucinate file existence or auto-pick versions. StudioFlow never infers presence from absence, never auto-resolves conflicts, never claims media quality verification, and never performs writes without explicit approval. All evidence is cited to path:line; "not found in searched locations" never implies global absence.

6. **UGREEN AI NAS features used**  
- `ug-filesystem` (file-agent): Steps 2, 4, 4b — `find`, `ls`, `stat`, `sha256sum` for discovery, matching, and targeted verification  
- `ug-document` (document-agent): Step 3 — `qa`, `extract`, `reconcile` for requirement extraction and cross-doc conflict detection  
- `ug-knowledge` (knowledge-agent): Step 5 — `collect-evidence`, `save-text` for report assembly and optional layout proposal  
All processing on-NAS; no external APIs.

7. **Technical approach**  
Three expert agents orchestrated by a parent workflow: file-agent (discovery, matching, verification), document-agent (extraction, reconciliation), knowledge-agent (evidence collection, report rendering). Required inputs: project name/ID, authorized NAS scope, report mode. Permissions: read-only on authorized scope; write only via `save-text` for report/layout (no file ops). AI model choices deferred to platform. Data handling: all reads stay in authorized scope; source content untrusted; zero external transmission.

8. **Built / not built / needs NAS testing**  
Built: SKILL.md, workflow.md, decision-protocol.md, report-contract.md, validation-plan.md, disclosures.md, README.md, proposal.md.  
Not built: no executable code, no NAS integration, no catalog verification.  
Needs NAS testing: all capability actions (find, ls, stat, sha256sum, qa, extract, reconcile, collect-evidence, save-text) against catalog v0.7.3+; end-to-end workflow on real project folders; permission edge cases; large-folder performance.

9. **Finalist test plan**  
Core 1 (Complete Handoff): all assets present per brief → all Found → READY FOR APPROVAL.  
Core 2 (Missing + Conflict): brief says MP4, note says MOV; 1 of 3 exports missing; wrong logo format → Conflict + Not found → HANDOFF BLOCKED.  
Edge (Truncated + Inaccessible): brief ends mid-sentence; subfolder permission-denied; cited file inside → UNKNOWN + INACCESSIBLE → NEEDS USER DECISION.  
All tests planned; none executed.

10. **Known limits, risks, dependencies**  
Capabilities unverified against catalog v0.7.3; no media content inspection; matching limited to filenames/metadata/doc text; no automated file ops; truncated docs yield UNKNOWN; inaccessible paths never widened. Outside dependencies: UGREEN AI NAS with uliya-skill-kit v0.7.3+.  
Third-party: **None** — only platform capabilities declared.

---

**Word count: 473**