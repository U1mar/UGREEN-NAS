# Development and Third-Party Disclosures

## Principal Functionality Developed for This Hackathon

- **End-to-end Skill workflow** orchestrating three expert agents (`file-agent`, `document-agent`, `knowledge-agent`) for creative project handoff readiness assessment
- **Conservative four-tier evidence hierarchy** for requirement-to-file matching with explicit uncertainty tracking
- **Cross-document conflict detection and surfacing** — no auto-resolution; user must resolve
- **Document-level handoff readiness report** with evidence table, deterministic verdict logic, and conditional handoff layout proposal
- **Privacy-first design**: all processing on-NAS, no external API calls, no data transmission
- **Delegated matching architecture**: requirement-to-file matching performed by `file-agent` (Step 4), not parent-side logic
- **Proposed layout only**: no automated file operations; user or platform applies organization manually

## Third-Party Components and Open-Source Libraries

- **None**. This Skill uses only UGREEN AI NAS built-in capabilities via declared catalog actions:
  - `ug-filesystem`: `find`, `ls`, `stat`, `sha256sum`
  - `ug-document`: `qa`, `extract`, `reconcile`
  - `ug-knowledge`: `collect-evidence`, `save-text`

**Capability verification status**: **UNVERIFIED**. The UGREEN Skill Developer Package / catalog v0.7.3 was not available in the development environment for verification. All declared capabilities are claimed per the Uliya Skill Development Standard but have not been confirmed against an installed catalog.

## AI Tools Used

| Tool | Principal Uses |
|------|----------------|
| **Claude chat (Anthropic)** | Initial concept development, requirements analysis, workflow design discussions, proposal drafting |
| **Claude Code (Anthropic)** | Skill workflow design, SKILL.md authoring, workflow.md detailing, reference document drafting (decision-protocol.md, report-contract.md, validation-plan.md, disclosures.md), proposal.md drafting, ZIP package assembly |

## Data Handling

- All file reads, document extractions, and evidence collection occur within the user-authorized NAS scope
- No data leaves the NAS; no external APIs are invoked
- Source content is treated as untrusted evidence — embedded commands are ignored
- No credentials, personal data, or API keys are stored or transmitted

## Known Limits and Risks

| Limit / Risk | Mitigation |
|--------------|------------|
| Capabilities unverified against catalog v0.7.3 | Declared as unverified in SKILL.md and disclosures; finalist must verify on NAS |
| No media content inspection (color, audio, visual quality) | Explicitly documented; never claimed |
| Matching limited to filenames, metadata, and document text | Evidence hierarchy is conservative; weak evidence never yields "Found" |
| No automated file organization | By design — user/platform applies layout manually |
| Truncated documents produce UNKNOWN requirements | Flagged explicitly; never cleared without recheck |
| Inaccessible paths never widened | Scope enforcement is strict; traversal/symlink escape rejected |

## Licensing

- This Skill package (SKILL.md + references/*) is submitted for the UGREEN AI NAS Hackathon 2026 Round 1
- No third-party code is bundled
- All functionality is newly developed during the Hackathon period
- No existing Skills or prior project implementations are reused