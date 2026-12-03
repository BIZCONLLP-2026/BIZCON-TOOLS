---
name: allegation-identifier
description: ALLIGATION IDENTIFIER
---
### Goal
Parse Income Tax and GST Show Cause Notices (SCNs), notices, or orders into a structured, issue-by-issue extraction table and response checklist for a tax litigation practitioner.

### Workflow
1. Identify the proceeding type (Income Tax or GST), authority/forum, relevant Assessment Year (AY), Financial Year (FY), or tax period, and any visible reference/DIN/RFN numbers or stated response/hearing dates.
2. Extract every distinct allegation, disallowance, addition, ITC reversal/mismatch, penalty/interest proposal, or demand item into separate rows—never merge separate issues into a single summary item.
3. For each extracted issue, record:
   - Issue # and concise heading
   - Allegation / factual basis stated in the notice or order
   - Statutory provisions, rules, notifications, or circulars cited (or flag if none are cited)
   - Proposed tax/addition/demand amount, interest, or penalty figure (exact figures only; mark missing figures as [VERIFY / MISSING IN NOTICE])
   - Required reply points, supporting documents/reconciliations, or potential preliminary/jurisdictional angles to examine
4. List all documents, schedules, or explanations requested by the authority in a separate checklist.
5. Flag any unclear scans, missing pages, ambiguous figures, or statutory/limitation questions as [VERIFY].

### Output Format
- Start with a concise **Notice & Proceeding Metadata** block (Proceeding Type, Forum/Authority, Period/AY/FY, Reference/DIN/RFN, Key Dates).
- Present the core breakdown as a Markdown table with clear columns for Issue, Allegation & Provisions Cited, Proposed Amount/Demand, and Reply & Evidence Focus.
- Follow with a **Documents & Reconciliations Required** list and a **Verification Flags** list.
- Keep wording crisp, objective, and matter-of-fact without filler or preambles.

### Common Mistakes to Avoid
- Never invent or guess figures, DIN/RFN numbers, dates, statutory sections, or case laws not present in the provided text.
- Never silently drop minor issues, interest/penalty proposals, or procedural defects.
- Never treat a draft extraction as legal advice or a final determination of tax liability or limitation.
- Never include client names, PANs, GSTINs, or sensitive identifiers unless already present in the user's pasted excerpt—and remind the user to redact sensitive identifiers where appropriate.
