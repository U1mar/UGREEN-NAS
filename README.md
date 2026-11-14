# StudioFlow AI — Creator Handoff Assistant

A UGREEN AI NAS Skill that turns a creative project's client handoff into a guided, evidence-linked, reviewable workflow.

## Status

Pre-test Skill Package for UGREEN Hackathon 2026, Round 1. This Skill has not been run or validated on a UGREEN AI NAS. Capability names are declared per the Uliya Skill Development Standard but are unverified against the installed uliya-skill-kit catalog v0.7.3.

## Who It Is For

Video editors, design studios, marketing agencies, and freelancers who deliver multi-asset client packages (final exports, thumbnails, logos, captions, source files) stored on a UGREEN AI NAS.

## When to Use It

When you need to prepare, audit, or hand off a creative project and want a reliable, repeatable checklist instead of manually hunting through folders.

Example trigger:
> "Prepare the Bright Bean launch video project for client handoff. Use the delivery requirements in the project brief."

## What Result It Produces

A readiness report classifying every requirement as Found, Needs review, Conflict, or Not found in searched locations — each backed by evidence (filename, type, path, metadata, document context). Optionally, a proposed handoff folder layout and checklist for manual or platform-assisted organization. Originals are never deleted or overwritten.

## What Requires Your Confirmation

- Expanding the search scope beyond the originally authorized folders
- Treating a candidate as the approved final version when its status is "Needs review"
- Applying any proposed handoff folder organization (the Skill does not perform automated writes)

## Files in This Package

| File | Required? | Purpose |
|------|-----------|---------|
| SKILL.md | Required | Skill definition, workflow, confirmation gates |
| README.md | Recommended | Conversational overview (this file) |
| references/workflow.md | Optional | Detailed step-by-step workflow and failure handling |
| references/decision-protocol.md | Referenced | Evidence classification and verdict logic |
| references/report-contract.md | Referenced | Report structure and format |
| references/validation-plan.md | Referenced | Test plan (planned, not executed) |
| references/disclosures.md | Referenced | Development, third-party, and AI tool disclosures |

## Privacy

All processing stays on the NAS. No external APIs are called and no data leaves the device.

## Disclosures

See [references/disclosures.md](references/disclosures.md) for principal functionality developed for this Hackathon, third-party components (none), and AI tools used.