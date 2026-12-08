# HMS Medico challenge context

## Scope and sources

Investigate the hosted HMS Medico Student Workspace using Codex. The challenge deck defines the assignment and submission format. In the application, use the displayed role, form labels, entered values and saved records to establish what should happen and what actually happens. This repository holds QA evidence. The billing implementation and its underlying defect are unknown. [Challenge deck](https://codex-workshop.aridwave8.chatgpt.site/) · [Hosted application](https://hms-medico-77w5.vercel.app/)

## How the billing finding was established

The expectation comes from the HMS Medico “Create invoice” form. An Admin in “Student Workspace” entered a quantity of 3 and a unit price of ₹12.50 for one invoice item. Those fields imply a ₹37.50 subtotal. With ₹2.25 tax and a ₹1.50 discount, the expected unpaid balance was ₹38.25. This calculation uses only the values entered in HMS Medico.

After saving and reloading Billing, two separate invoices retained the entered quantity and unit price but displayed a ₹12.50 subtotal and ₹13.25 due. A third invoice with quantity 1 and otherwise identical inputs correctly showed ₹13.25 due. The second trial ran in a new tab in the same browser profile. An independent-session repeat remains unverified. The evidence establishes a ₹25 understatement on each three-unit invoice. [Executed test case](billing-test-case.md) · [Saved invoice details](billing-invoice-detail.jpg)

## Testing method adapted from the supplied QA documentation

Reviewed the supplied Product Master testing update, status 2 December 2026 at 14:30, on 7 December 2026. Sections 3, 7–9 and 12 describe requirements-based testing with traceability, explicit test-design techniques, exploratory sessions and verification of suspected bugs. This is a dated account of the user's iDempiere work. Its agent roles and run procedure are documented in the PDF. The underlying agent definitions, scripts and subsequent run results have yet to be reviewed. [Source documentation](</home/dev024/idempiere-learning/iDempiere windows learning/Product_Master_Window_Testing_Update_and_Testing_Method.pdf>)

For HMS Medico, use a small requirements-based checklist within one user workflow, followed by focused exploratory testing. Keep each check in `notes.md` with an ID, page and role, expected behavior and its source, test inputs, technique, steps, actual result, outcome and evidence reference. Derive expectations from HMS labels, instructions and calculations on entered values. Record ambiguous behavior as needing clarification.

Choose techniques that fit the behavior being checked. Use equivalence partitioning for valid and invalid inputs, boundary values for a visible limit, decision tables for combinations governed by a stated rule, and state transitions for supported appointment or invoice status changes. Begin with field checks, then the complete form and saved record, then the workflow across relevant screens.

Track executed passes, suspected failures, verified bugs, blocked checks, unclear expectations and untested checks explicitly. Opening a form establishes its entry point. A save-and-reload check establishes the values visible after reload. Record each result at that scope. Report counts against the checklist actually established for HMS Medico.

After the planned checks, explore the same workflow for a bounded session and record unusual outcomes as leads. For each lead, repeat it on the current deployment in a fresh session, check existing notes for duplicates, verify the expected result and run a control. Challenge alternative explanations such as filters, role, rounding, loading state or automation error. Promote a lead to a finding when the evidence establishes the discrepancy. Document user impact separately from a possible code cause.

Capture the date, displayed role, fictional record IDs and screenshots with each run. Browser reload and detail views provide the read-back evidence currently available. Establish API, source or database access before planning checks that depend on them. The HMS challenge specifies the submission format. The supplied project's daily schedule, approval stops, local cleanup procedures and agent arrangement belong to that project's workflow.

## How to continue the investigation

1. Start a fresh browser session. On “Overview”, record the displayed workspace and role. For a billing repeat, use the same Admin role and fictional patient as the recorded trials.
2. Open “Billing” and select “Create invoice”. Write down the expected subtotal and balance before saving. Use ₹12.50 per unit, ₹2.25 tax and ₹1.50 discount. Quantity 1 should give ₹13.25 due. Quantity 3 should give ₹38.25 due.
3. Save each invoice and record its reference. Reload Billing, filter by the patient and open “View”. Compare the saved quantity, line amount, subtotal and balance against the calculation and the list entry. Record every attempt, including passes.
4. For a separate appointment check, use the existing fictional booking recorded in the notes. On “Appointments”, filter by its patient and verify the doctor, date and time against the saved booking. Change only the patient filter to a different fictional patient and check that the original booking drops out. Repeat any discrepancy in a fresh session before reporting it.

Record steps, controls, observed outcomes and outstanding questions in the working notes. Capture readable evidence using fictional records. [Working observations](notes.md) · [Repository instructions](AGENTS.md)

## What to submit

Use Codex to write the verified HMS Medico findings in a single 200–250-word file named `report.md`. Include the affected page, numbered steps, expected outcome and observed outcome. Display the full report in Codex and capture a readable screenshot. Submit the report and that screenshot through the challenge form. The saved billing report is 215 words. Submission confirmation is unverified. [Workshop instructions](https://codex-workshop.aridwave8.chatgpt.site/) · [Challenge form](https://forms.gle/7aQcAtcHZCccSFuz9) · [Report](report.md) · [Codex output screenshot](billing-report.jpg)
