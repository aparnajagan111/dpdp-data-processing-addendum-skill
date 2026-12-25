# dpdp-data-processing-addendum-skill
Claude skill for reviewing and drafting India DPDP Data Processing Addendums with AI/GenAI vendor clauses
# DPDP Data Processing Addendum (DPA) Skill

A Claude skill for drafting, reviewing, and negotiating Data Processing Addendums under India's DPDP Act, 2023 and DPDP Rules, 2025.

## What it covers
- Fiduciary / Processor roles and Section 8(2) contract requirement
- Purpose limitation, documented instructions, sub-processor flow-down
- Reasonable security safeguards (Section 8(5))
- Data Principal rights assistance (Sections 11–14)
- Breach notification clocks and escalation (Section 8(6))
- Cross-border restrictions (Section 16) and sector localisation
- Children's and disability data safeguards (Section 9)
- Retention, return, and signed Certificate of Erasure (Section 8(7))
- Audit rights, indemnity, governing law, order of precedence

## AI / GenAI Vendor Overlay
- No training or fine-tuning on Fiduciary data without written approval
- Zero-retention / no-log API settings where required
- Prompt, output, and embedding logs handled as Personal Data
- Erasure covering vector/RAG embeddings where feasible
- Human oversight before automated external sends or rights-affecting decisions

## Files
- `SKILL.md` — skill instructions
- `Data Processing Addendum (India DPDP Act, 2023).pdf` — source DPA reference

## Guardrail
Not legal advice. Verify commencement dates, placeholders, and sector rules before use.

Built in public, one small commit at a time.
