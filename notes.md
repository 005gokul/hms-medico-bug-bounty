# HMS Medico module checks · 7 December 2026

The hosted app opened on “Overview” and displayed “Student Workspace”, “Admin” and “Student Lab”. From that starting state, “Book appointment” should let the user begin a booking. The sidebar’s “Appointments” link provided a second route from the same page and role. For the other modules, each named sidebar link should open its workspace, and the primary action should open a form for the task on its label.

| Module | Action and observed outcome |
|---|---|
| Overview | The dashboard populated “Today's visits”, “Pending laboratory work”, “Outstanding invoices” and “Upcoming appointments”. “Book appointment” opened Appointments. |
| Patients | “Add patient” opened a registration form. Entering the visible fictional first name “QAWren62D” under “Search patients” and selecting “Apply filters” returned one matching record. “Clear” restored ten visible rows, including the fixture. |
| Care team | The directory displayed staff rows. “Add team member” opened a form with required name, email and phone fields. |
| Appointments | From Overview, tried the shortcut once and the sidebar route once. On both visits, selecting “Book appointment” on the destination opened a form with patient, doctor, visit date, start time and end time. Both routes passed. |
| Medical records | The list populated. “Create record” opened a form with patient and doctor selectors. |
| Laboratory | The link opened “Lab orders” with a populated list. “Order test” opened a form with patient, lab test and test name fields. |
| Pharmacy | The inventory displayed 131 records at the time of the check. “Add medication” opened a form requiring a medication name. |
| Billing | The invoice list populated. “Create invoice” opened a form with patient, description, quantity and unit price fields. |
| Notifications | The list populated. “Send notification” opened a form with recipient, channel and message fields. |
| Service status | “Check again” showed “Checking all nine services…” and then “9 of 9 online”. That result measures reported HTTP availability. |

Each form was cancelled. Coverage includes navigation, list loading, form entry points, patient search and reset, and service-status refresh. Saving records, booking completion, invoice calculations, notification delivery and persistence remain unverified. No reproducible functional discrepancy emerged from these checks.

## Follow-up with saved workshop fixtures · 7 December 2026

From Overview, the workspace initialized as Student Workspace / Admin. Each module's creation action led to “Save changes”. The check was whether the entered values could be retrieved after reloading the corresponding module. All new records used fictional workshop data.

| Module | Result after reload |
|---|---|
| Patients | The directory contained the newly registered QAJuniperD7 Synthetic. |
| Care team | The directory contained QACedarD7 Synthetic, created with staff type doctor. The form rejected an email ending in .invalid and accepted the fictional example.org address. |
| Appointments | Filtering by the new patient returned the booking with the new doctor for 10 December 2026, 10:00–10:30, marked “Scheduled”. |
| Medical records | The filtered patient row and “Record details” showed “Fictional workshop entry D7”. The detail also retained the selected doctor and the note “Synthetic record for persistence check”. |
| Laboratory | The patient's order for the synthetic catalog test “CodexP2K7M9 Assay” appeared with status “Ordered”. |
| Pharmacy | “QA Slate D7 Synthetic” retained stock 7, reorder level 2, unit price ₹12.50 and expiry 31 December 2028. |
| Billing | Quantity-three invoice references a69cf978 and a69cf982 both showed ₹13.25 due instead of ₹38.25. Quantity-one control 95e1c76b showed the correct ₹13.25. Trial two and the control ran in a new tab within the same browser profile. See [report](report.md) and [invoice detail](billing-invoice-detail.jpg). |
| Notifications | “Workshop delivery check D7” persisted with channel “Email”, status “Sent” and read state “Unread”. The fictional recipient used example.invalid. Recipient-side delivery remains unverified pending access to a controlled test inbox. |

## Billing repeat attempt · 7 December 2026

Opened Overview in a new in-app browser tab as Student Workspace / Admin. The planned comparison used the existing fictional patient, with expected balances of ₹13.25 for one unit and ₹38.25 for three. Billing loaded 384 invoice records. The Patient filter returned “No matching records. Try a different name.” for both “QAJuniperD7” and “Juniper”. The previous patient could not be selected through this lookup. Independent browser-session isolation was also unverified. Zero new invoices were created. The repeat is blocked and this lookup alone does not establish that the patient was deleted.

## Billing fixture lookup · 8 December 2026

BILL-LOOKUP-02 began on “Overview” in a new in-app browser tab displaying “Student Workspace” and “Admin”. Before attempting the invoice comparison, the expected prerequisite was to locate yesterday's fictional patient through “Search patients” and the Billing “Patient” filter.

1. Opened “Patients”, entered “QAJuniperD7” in “Search patients” and selected “Apply filters”. The directory displayed “No patients to show” and “0 records · Page 0”.
2. Opened “Billing” and entered the same name in “Patient”. The expanded suggestions displayed “No matching records. Try a different name.”

Each lookup ran once today. Both failed to locate the fixture, leaving the same-patient invoice repeat blocked before invoice creation. The reason for the missing match and browser-session isolation remain unknown. No invoice amounts were tested in this run.

## Requirements-based field checks · 8 December 2026

Starting state was Overview, Student Workspace / Admin. Expectations came from asterisks on required form labels and the “Search medications” label. These are individual checks, not a complete product test.

| ID | Technique and action | Actual result | Result |
|---|---|---|---|
| PH-01 | Required-field negative. Pharmacy → Add medication → Save changes with all fields blank. | “Please check the highlighted fields” and “Please fill in this field” appeared for Medication name. | Pass |
| PH-02 | Search equivalence. Pharmacy → Search medications, enter existing fictional “QA Slate D7 Synthetic”, Apply filters. | Matching medication appeared. | Pass |
| DISP-01 | Required-field negative. Pharmacy → Dispensing → Dispense medication → Save changes with Patient and Medication empty. | Both fields showed “Please fill in this field”. | Pass |
| PAT-01 | Required-field negative. Patients → Add patient → Save changes with all fields blank. | Five required-field messages appeared for first name, last name, phone, date of birth and gender. | Pass |

No records were saved in these checks. Pharmacy's Dispensing link exposes an additional workflow for future inventory and dispensing checks. The broader requested product test remains in progress. Boundaries, edits, state transitions, cross-module flows, accessibility and independent-session reproduction remain untested in this round.

## Required fields across workflows · 8 December 2026

Starting page was Overview, showing Student Workspace / Admin after initialization. For each check, the expected result was that fields marked “*” would prevent an empty submission. Technique: negative equivalence partition. Each blank submission was attempted once.

| ID | Workflow | Actual result | Outcome |
|---|---|---|---|
| APPT-01 | Appointments → Book appointment → Save changes | Patient, Doctor, Visit date, Start time and End time each displayed “Please fill in this field”. | Pass |
| EMR-01 | Medical records → Create record → Save changes | Patient and Doctor each displayed “Please fill in this field”. | Pass |
| LAB-01 | Laboratory → Order test → Save changes | Patient, Lab test and Test name each displayed “Please fill in this field”. | Pass |
| BILL-01 | Billing → Create invoice → Save changes | Patient, Description and Unit price displayed “Please fill in this field”. Required Quantity was prefilled with 1. | Pass at the blank-field scope |
| TEAM-01 | Care team → Add team member → Save changes | First name, Last name, Email and Phone each displayed “Please fill in this field”. | Pass |
| NOTIF-01 | Notifications → Send notification → Save changes | Email or phone and Message displayed “Please fill in this field”. Required Channel was preselected as email. | Pass at the blank-field scope |

The booking Patient picker returned “No matching records. Try a different name.” for “QAJuniperD7”. The earlier saved-booking comparison remains blocked. An unsaved patient search triggered “You have unsaved changes” on Cancel, and choosing “Discard changes” closed the dialog. No records or notifications were created in this round. The remaining product-wide checks include numeric and date boundaries, edits, status transitions, cross-module consistency, independent-session repeats and accessibility.

## Application map and test basis · 8 December 2026

Read the visible application as Student Workspace / Admin. The app's Service status says student lab mode bypasses authentication, reports HTTP availability for nine services, and identifies Admin / analytics as planned without an implemented service. It says an online health endpoint does not verify every database operation. This map combines today's inspection with the form observations above. Labels establish visible fields and actions, while limits and business rules without an accompanying instruction remain questions.

| Area | Fields and controls | Workflow and linked checks |
|---|---|---|
| Overview | Global “Find a patient”; work queues, summary counts, “Upcoming appointments” and navigation links. | Compare queue and summary links with filtered destination lists and saved records. The meaning of “upcoming” and date ordering needs a stated rule before judging edge cases. |
| Patients | Search; Add patient includes required first name, last name, phone, date of birth and gender. Optional email, blood group, account ID, allergies, conditions, address, emergency contact and insurance. Comma separation is instructed for allergies and conditions. | Register, search, view and reload a fictional patient. Check required inputs, optional-field persistence, comma-separated entries and filters. Patient selection feeds appointments, records, orders, dispensing and billing. |
| Care team | Search, department, specialization and staff-type filters. Add team member requires first name, last name, email and phone. Staff type defaults to doctor; department, specialization, license, fee, experience, account ID and qualifications are available. | Create and retrieve a fictional staff member, then check doctor selection in appointment and record forms. Verify field and filter behavior without assuming professional credential rules. |
| Appointments | Date, Patient, Doctor and Status filters. Booking requires patient, doctor, visit date, start and end time; reason is optional. Status filter lists scheduled, completed, cancelled and no show. | Book and reload a fictional appointment, compare patient, doctor, date and times, then inspect supported status actions. Check chronological validity and conflicts as leads until a governing rule is established. The prior fictional patient's lookup remains blocked. |
| Medical records | Patient, Doctor and View filters. Create record requires patient and doctor; appointment ID, visit and follow-up dates, symptoms, diagnosis, notes and vitals are available. | Create and reload a fictional consultation, then inspect the appointment association and history view. Determine whether an ID is validated and whether the patient and doctor match the linked appointment. |
| Laboratory | Lab orders filter by patient and status. Order test requires patient, lab test and test name, with optional doctor and medical record ID. “Test catalog” leads to a separate page with search and category filters. Add lab test has required name plus code, category, sample type, price and catalog visibility. | Create a fictional catalog entry, order it for a fictional patient and inspect saved order and available state transitions. Compare catalog and order names and the associated record. Rules for result entry and status transitions need inspection. |
| Pharmacy and dispensing | Inventory filters by search, category and inventory view. Add medication requires name; brand, category, stock, reorder level, unit price, expiry and catalog visibility are available. Record details provides “Edit details” and “Add stock”, the latter requiring quantity. “Dispensing” opens a separate patient-filtered list. Dispense requires patient, medication and quantity, supports additional items and optional medical record ID. | Create and retrieve fictional stock, add stock, dispense and compare inventory before and after. Check multiple lines, quantity boundaries, low-stock filter and saved detail. Establish expiry and stock policies before assigning a defect to ambiguous behavior. |
| Billing | Patient and status filters. Create invoice requires patient, item description, quantity and unit price; category, medical record ID, tax and discount are available. Additional item lines can be added. | Compare line and total arithmetic on saved invoices, reload and inspect list/detail and available payment actions. Quantity-three calculation already has a recorded finding and quantity-one control. Multi-line, discounts, payment and status transitions need dedicated checks. |
| Notifications | Recipient ID, status and type filters. Send notification requires email or phone, channel and message; channel defaults to email. Account ID, type and subject are optional. | Check field/channel combinations and persisted status with fictional data. Recipient-side delivery requires a controlled inbox or number and remains unverified. |
| Service status | “Check again” refreshes nine service availability indicators. | Verify refresh and reported availability as a health check. Database operations need separate save and read-back checks. |

### Coverage and sequencing

The field layer covers required fields, defaults, format and visible boundaries. The page layer covers save, cancel, edit, list, detail, search and filter behavior. The workflow layer follows each record through supported states. The business-flow layer connects a fictional patient and care team member to an appointment, consultation, lab order, dispensing and invoice where the UI supports those links. Each planned check needs a concrete expected result and source before it is scored. Accessibility, alternate roles, browser coverage, performance, actual delivery and independent-session isolation remain separate coverage areas. This inventory is a working map, and detail actions and field constraints across every page have not yet been fully inspected.

## Patient chart and connected workflow · 8 December 2026

Starting state: Overview, Student Workspace / Admin. Test data is fictional. Created QASageD8 Synthetic (patient ID 6b1786514feab2ee4b40fea2) and reused the previously created fictional doctor QACedarD7 Synthetic and lab test CodexP2K7M9 Assay. The chart exposes Overview, Visit history, Appointments, Lab results, Medications and Billing tabs, plus actions to book, create a visit, order a test, prescribe, dispense and invoice.

| ID | Expected result and source | Action and observed result | Outcome |
|---|---|---|---|
| CHART-01 | Patient chart should show saved information; patient form instructs comma separation for allergies and conditions. | Saved Pollen, Latex and Fictional A, Fictional B. Chart showed both entries in each group and retained them on reopening after navigation. | Pass |
| CHART-02 | “Book a visit” from a patient chart should use that patient and show the resulting booking under Appointments. | Patient was prefilled. Saved QACedarD7 Synthetic, 15 Dec 2026, 10:00–10:30, reason “Fictional workflow check”. Chart showed those details and Scheduled. | Pass at chart read-back scope |
| CHART-03 | “New visit record” should use the chart patient and show the record under Visit history. | Patient was prefilled. Saved doctor, date, symptoms “Synthetic A, Synthetic B”, diagnosis “Fictional workflow diagnosis” and note “QA chart linkage”. Chart displayed those values. Appointment ID was blank, so appointment association was not tested. | Pass at chart read-back scope |
| CHART-04 | “Create invoice” should carry the patient. Quantity × unit price plus tax less discount gives the unpaid balance. | Quantity 3, ₹12.50, tax ₹2.25, discount ₹1.50 should give ₹38.25. Invoice d154d1e6 displayed ₹13.25. Detail retained quantity 3 and price 12.5 but recorded line amount and subtotal 12.5. One-unit control 1603b500 showed expected ₹13.25. Both balances remained after Billing reload. | Existing billing defect reproduced once with a new patient and chart entry point. Independent browser-session isolation remains unverified. |
| CHART-05 | “Order a test” should carry the patient and selected catalog test into an order. | Patient was prefilled. Selecting CodexP2K7M9 Assay populated Test name. Order c79aa5e1 appeared in chart as Ordered and Awaiting result, and in the patient-filtered lab list. | Pass |
| LAB-STATE-01 | “Collect sample” should update the selected order; the confirmation says the saved result will be available in the directory. | Confirmed collection on the fictional order. List showed Sample Collected and detail recorded sample_collected and a collection timestamp. | Pass |
| LAB-STATE-02 | “Enter result” should save the entered result. | Saved “Fictional QA result” with synthetic notes. Lab list showed the result and Sample Collected, including after reload. | Result persistence pass. Whether entry should also change status to Completed needs a stated rule. |

The new visit and lab order were created without a medical-record or appointment ID, so their associations to each other are unverified. No screenshot was captured for this round. The product-wide mapping and deeper checks remain incomplete, including prescription and dispense actions, edit and payment transitions, boundaries, alternate roles and accessibility.

## Prescription, dispensing and payment checks · 8 December 2026

Starting state Overview, Student Workspace / Admin. Used fictional patient QASageD8 Synthetic and the visit and medication fixture from the previous round. Each action was performed once unless stated.

- RX-01: From the patient chart, “Prescribe medication” asked for a visit. Selected “Fictional workflow diagnosis” and saved “QA Slate D7 Synthetic” with fictional dose, frequency, duration and notes. Visit history showed the medication and three entered instructions. The notes were not checked in detail. Pass at chart read-back scope.
- DISP-02: Pharmacy showed 7 units of QA Slate D7 Synthetic before dispensing. Dispensed 2 to QASageD8 Synthetic. Inventory then showed 5. Patient-filtered dispense detail 1603b581 showed quantity 2, unit price 12.5 and subtotal 25. The optional medical record ID was left blank, so prescription-to-dispense linkage was not established. Pass for stock arithmetic and detail read-back.
- LAB-STATE-03: Reopened order c79aa5e1 with a saved result. Detail showed sample_collected and result text. Available actions were “Collect sample”, “Enter result” and “Cancel order”; no separate completion action appeared in that detail view. The intended transition to completed still needs a product rule.
- BILL-LIST-01: Invoice 1603b500 showed total amount 13.25 before and after a fictional ₹5 cash payment. Detail showed amount paid 5 and balance 8.25, status partial. The list showed ₹8.25 in both “Total” and “Balance”, including after reload.
- BILL-LIST-02: Created invoice 1603b5a1 with one ₹20 item. Before payment list and detail showed total 20 and balance 20. After a fictional ₹7 cash payment, detail showed total 20, paid 7, balance 13 and partial; the list showed ₹13 in both columns. A fresh in-app browser tab in Student Workspace / Admin showed the same list values. Two invoices reproduce the list/detail discrepancy. The fresh tab's browser-profile isolation is unverified.

Both payment records are fictional workshop data. No screenshot was captured in this round. The existing report screenshot predates the revised report.

## Appointment status and filter check · 8 December 2026

Started on Overview in Student Workspace / Admin. The “Appointments” list, “Update status” action and patient chart establish the expected visible booking and saved status. Used fictional patient QASageD8 Synthetic and existing booking d154d1d5.

- APPT-02: Filtered by QASageD8 Synthetic. The list and “View” showed QACedarD7 Synthetic, 15 Dec 2026, 10:00–10:30, Scheduled, matching the earlier saved booking and chart. Pass.
- APPT-03: In “View” → “Update status”, selected “completed” and entered “Fictional status check”. After saving and reloading, the list showed Completed. Detail showed completed and the note. The patient chart's Appointments tab also showed the same doctor, time and Completed. Pass for this one transition and read-back.
- APPT-04: Changed only the Patient filter to fictional QA Vercel 1208 Patient R7C3 and selected “Apply filters”. The list showed one appointment for that patient and no QASageD8 appointment. Pass at this filter scope.

No new discrepancy was observed in these checks. This run did not test rescheduling, cancellation, no-show transitions or booking time boundaries. No screenshot was captured.

## Pharmacy inventory field checks · 8 December 2026

Starting state Overview, Student Workspace / Admin. The “Add medication” labels establish the fields and the asterisk marks Medication name required. Save and read-back checks use the values entered as the expectation. Each check ran once unless specified.

| ID | Field or control | Input and result | Outcome |
|---|---|---|---|
| PH-F01 | Medication name | Blank was rejected in PH-01 above. “QA Koru D8 Field” saved and appeared in the list and detail. | Pass at required and ordinary-value scope |
| PH-F02 | Brand | “QA Brand Koru” saved and appeared in detail. On a separate active control, edit to “QA Koru Revised” persisted in detail and the list after reload. | Pass |
| PH-F03 | Category | “QA Category Koru” saved and appeared in detail. Active control “QA Category Edited” appeared in its list and detail. | Pass at create/read scope |
| PH-F04 | Stock quantity | 7 saved and appeared in detail. Active control saved 3; editing it to 0 showed 0 in detail. | Pass for these values |
| PH-F05 | Reorder level | 2 saved and appeared in detail. Active control saved 5; editing it to 0 showed 0 in detail. | Pass for these values |
| PH-F06 | Unit price | 12.50 saved and appeared as 12.5 in detail. Active control saved 0.01; editing it to 0 showed 0 in detail. | Pass for these values |
| PH-F07 | Expiry date | 31 December 2028 appeared in the list and as 2028-12-31 in detail. Active control saved 28 February 2029 and showed the same date. | Pass for these dates |
| PH-F08 | Catalog visibility | Active saved as is Active true. Edited the first record to Inactive along with other changes; the app said “Changes saved” but searches under “All medications” returned no match for the new name. An active comparison record with the new category appeared. | Active read-back pass; inactive flag and other edited fields could not be read back through the list. The meaning of “All medications” for inactive records needs clarification. |
| PH-F09 | Search, Category and Inventory view | Active control “QA Koru D8 Control”, category “QA Category Edited”, stock 3, reorder 5. With its exact name and category, All medications returned one record. Changing only Inventory view to Low stock returned 99 records, including unrelated names and categories. In a newly opened tab with the same role, same name and category and Low stock, 100 records appeared, including “New Medication 2” with blank category. | Reproduced filter discrepancy twice with an All medications control. The repeat tab's independent session isolation is unverified. |

The first record ID ends cd97eb35 and the active control ends 4ca196d9. The latter's edited zero values were checked in detail before reload; its name and revised brand appeared after reload. No new screenshot was captured. Empty optional fields, numeric negative and fractional boundaries, all edit fields after save, stock-add boundaries, dispensing fields and independent-session reproduction remain untested. These results do not complete every possible field case.

## Pharmacy filter isolation and boundaries · 8 December 2026

Started on Overview as Student Workspace / Admin. Used Pharmacy → Add medication and the visible validation message as the numeric boundary source. Each check ran once.

- PH-BOUND-01: Entered -1 in Stock quantity, Reorder level and Unit price with fictional name “QA Birch Boundary D8”. Save displayed “Value must be greater than or equal to 0” beside all three and did not close the form. Changing all three to 0 saved successfully; the inventory list showed 0, 0 and ₹0.00. Pass for these tested boundaries.
- PH-FILTER-10: With Search medications “QA Birch Boundary D8”, empty Category and Inventory view Low stock, Apply filters returned 99 records, including unrelated “QA_SM_20261207_Medication” and “New Medication 2”. The same exact search under All medications had returned the single matching record. Search is not respected in this low-stock result.
- PH-FILTER-11: Cleared Search medications, entered “QA Category Edited” in Category, kept Low stock and applied filters. The result again contained 99 records, including category “QA_SM_20261207_Category” and a blank category. Category is not respected in this low-stock result.

Together with PH-F09, these checks isolate both search and category discrepancies when Low stock is selected. The earlier fresh-tab repeat was in the same browser profile, so independently isolated session verification remains open. The low-stock threshold behavior at equality was not tested. No screenshot was captured.

## Pharmacy filter repeat · 8 December 2026

From Overview in a newly opened in-app browser tab, Student Workspace / Admin, opened Pharmacy. With Search medications “QA Birch Boundary D8”, empty Category and Inventory view “All medications”, “Apply filters” returned one matching record. Changing only Inventory view to “Low stock” and applying again returned 99 records, including unrelated “QA_SM_20261207_Medication” and “New Medication 2”. This is one additional reproduction of PH-FILTER-10 with the All medications control. Only the in-app browser was available, and isolation of its browser storage from prior tabs could not be established. An independent-session repeat remains open. No screenshot was captured.

## Appointment reversed-time lead · 8 December 2026

From Overview, Student Workspace / Admin, opened Appointments → “Book appointment”. The form labels “Visit date”, “Start time” and “End time” suggest a same-date visit interval. Entered fictional patient QASageD8 Synthetic, fictional doctor QACedarD7 Synthetic, 20 December 2026, start 15:00, end 14:00 and reason “QA fictional reversed time”. Save succeeded once. The patient-filtered list showed 15:00–14:00 Scheduled; detail for record b3f2fce3 retained the date and both times. The form exposes one date and no end-date field. Whether an earlier end time is intended to indicate an overnight visit needs a product rule. Independent repeat, same-day valid control and reload remain open. This is a lead, not yet added to the submission.

## Appointment reversed-time repeat · 8 December 2026

Opened a new in-app browser tab as Student Workspace / Admin. The patient-filtered list still displayed the previous 20 December 15:00–14:00 Scheduled booking and the earlier 15 December 10:00–10:30 Completed booking. Created a second fictional booking for the same patient and doctor on 21 December, 15:00–14:00, reason “QA reversed time repeat”. Save reported “Changes saved”, and the list showed that date and range as Scheduled. The new tab's independent browser-storage isolation is unverified. The normal booking is a valid-time control. Whether the app intends an earlier end time to imply an overnight visit remains unclear, so this remains a lead pending an authoritative expectation. No screenshot was captured.

## Pharmacy stock addition · 8 December 2026

From Overview, Student Workspace / Admin, opened Pharmacy and searched fictional “QA Birch Boundary D8”. Record 7cf65182 showed stock 0. “Add stock” → “Quantity to add” 2 saved, and reopened detail showed stock 2. A second Add stock attempt with 0 showed “Value must be greater than or equal to 1” and kept the form open. Pass for positive addition and zero validation. One attempt each; reload and other boundaries were not tested. No screenshot was captured.

## Overview shows past visits as upcoming · 8 December 2026

1. Open Overview as Student Workspace / Admin on 8 December 2026. Find “Upcoming appointments” and its description, “The next scheduled visits across your hospital”.
2. Compare the Visit dates with the dashboard date, then reload and repeat.

Expected upcoming visits to be dated today or later. Before and after reload, all five entries displayed past dates, including fictional QA1208UXB Synthetic entries dated 22 May 1988 and 19 May 1989. Their Scheduled status is consistent with the status criterion, but their dates contradict the upcoming criterion. Staff relying on this queue see past visits in the space reserved for upcoming ones. Verified across two page loads, with browser-profile isolation unverified.

## Outstanding invoices dashboard comparison · 8 December 2026

From Overview as Student Workspace / Admin, compared “Outstanding invoices” with Billing. The queue showed -₹984.50 and Unpaid for invoices 918533cb and 1367c528. Its “View all” link opened Billing with Status unset. The Billing list showed the same negative balances and also included Cancelled entries. The two views agreed on the amounts tested. The reason for the negative balances and the intended scope of “View all” are unverified. This check used existing records and established no additional defect.

## Pending laboratory work link · 8 December 2026

Opened Overview as Student Workspace / Admin. “Pending laboratory work” showed six orders, all Ordered or Sample Collected. Its “View all” link opened Lab orders with Status unset, 208 records, and three Cancelled rows on the first page. Applying the explicit ordered filter returned 65 records with only Ordered statuses on the first page. The destination therefore includes orders outside the dashboard queue. The intended scope of the generic link and a fresh-session repeat remain open.

## Today’s visits link · 8 December 2026

On Overview as Student Workspace / Admin, selected “View all” under “Today's visits”. The link set Date to 8 December 2026 and Status to scheduled in Appointments. The first page showed ten visits, all dated 8 December and marked Scheduled, with 28 total records reported. This passed the date and status carry-through check for the first page. It provides a comparison for the broader Laboratory and Billing links, whose intended scope remains unverified.

## Patient directory page numbering · 8 December 2026

From Overview as Student Workspace / Admin, opened Patients. The initial list showed “343 records · Page 0” with Previous disabled. Searching for fictional QASageD8 returned the intended record and “1 record · Page 0”. Clearing the filter restored the initial page. Selecting Next changed the footer to “343 records · Page 1” and enabled Previous. The displayed Patients numbering starts at zero, while Appointments displayed Page 1 for its initial page in the Today’s visits check above. Navigation responded as expected. The numbering inconsistency remains a usability lead.

## Pharmacy Low stock bypasses the medication search · 8 December 2026

1. In a newly opened in-app browser tab, go from Overview to Pharmacy as Student Workspace / Admin.
2. Enter “QANoMatchD8Z742” in “Search medications”, leave Category empty, select “All medications” and apply filters. The control showed zero records.
3. Keep the search term and change only “Inventory view” to “Low stock”. Apply filters again.

Expected zero records because narrowing the inventory view should preserve the entered search. The UI kept the term and showed 103 records, including “New Medication 2”. This reproduces the earlier exact-name mismatch with a different input and establishes the search defect without depending on a particular medication or the stock threshold. Staff cannot narrow the low-stock list by medication name. Counted as one verified functional finding based on repeated UI comparisons in newly opened tabs. Browser-profile isolation remains unverified.

## Pharmacy medication dialog loses keyboard focus at its edges · 8 December 2026

1. Open Pharmacy as Student Workspace / Admin in a new in-app tab and select “Add medication”. The modal opens with “Close dialog” focused.
2. Press Shift+Tab from “Close dialog”. Separately, focus “Save changes” and press Tab.

Expected focus to wrap within the modal, from first to last and last to first. In the reverse direction (two attempts) and forward direction (one attempt), the page reported BODY as the active element and no dialog control had focus. A subsequent Tab after the initial reverse test returned focus to “Close dialog”. Closing the modal also restored focus to “Add medication”, providing a working focus-restoration control. Keyboard users temporarily lose focus on form controls at either edge. Verified in the in-app browser; another browser engine was not tested.

## Follow-up verification · 8 December 2026

All five checks began in the hosted Student Workspace as Admin, using fictional fixtures. Together with the five previously verified findings, these bring the report to ten. The repeat used another in-app tab. Browser-profile isolation remains unverified.

### Patient search misses full display names

1. From “Overview”, enter “QASageD8 Synthetic” in “Find a patient” and press Enter.
2. Expect the displayed full name to match the fictional patient. The app opened “Patients” and showed “No patients to show”. Change the input to “QASageD8” and press Enter. The directory returned patient 4b40fea2.
3. On “Patients”, enter the full name in “Search patients” and select “Apply filters”. The result again had zero records. Applying the first name alone returned one record.

The global full-name query and first-name control were repeated in another tab. The directory full-name failure also reproduced after reload. The two entry points exhibit the same search defect. Staff who paste an exact display name can miss an existing patient.

### Patients starts its visible numbering at zero

1. From “Overview”, open “Patients” with no filters. Expect the first page to be numbered 1, as in “Appointments”. The footer showed “344 records · Page 0” with “Previous” disabled.
2. Select “Next”. The footer changed to “Page 1” and “Previous” enabled.
3. Compare “Appointments”, whose initial footer showed “Page 1” with “Previous” disabled.

The first-page discrepancy reproduced in a second tab and matches the earlier directory observation. Navigation works, but a page reference of “Page 1” means different positions across modules.

### Appointment rows display IDs for a patient with a known name

1. From “Overview”, open “Appointments” with no filters. The “Patient” column should identify the patient by name, as it does on nearby rows.
2. On the first page, compare QAClaude Valid Synthetic with two rows showing only 9dc9de4b. Open “View” on one named row and one ID-only row. Both detail views identify patient 6b1584b3a444b9199dc9de4b.
3. Select the ID in an affected row. The patient chart opens with heading “QAClaude Valid Synthetic”. The Patients directory also finds that name using “QAClaude”.

The two ID-only rows and the named row remained after reload and in another tab. Staff must open the chart to identify the patient in affected rows. The lookup or display cause is unverified.

### Patient registration accepts future dates of birth

1. From “Overview”, open “Patients” → “Add patient”. Fill the required fields with a fictional name, a valid fictional phone and gender. Enter 1 January 2040 under “Date of birth”. A date of birth should be on or before the registration date, 8 December 2026.
2. Select “Save changes”. The save succeeded. After reload, filtering by “QADobCheckD8K” showed 1 January 2040 on patient 4a47334b.
3. Repeat in another tab with “QADobCheckD8L” and 1 February 2041. The directory showed that date on patient 3dc1b116.

Each trial used a different valid fictional phone. The phone-validation fixtures below used past dates as a date acceptance control. Staff can register a patient with a birth date that has yet to occur.

### Patient registration accepts a letters-only phone number

1. From “Overview”, open “Patients” → “Add patient”. Fill the other required fields using fictional data and a past birth date. Enter “syntheticletters” in required “Phone”. A required phone field should reject a value containing no telephone digits.
2. Select “Save changes”. The save succeeded. After reload, searching for “QAPhoneCheckD8K” showed the exact value on patient 4a473352.
3. Repeat in another tab with “QAPhoneCheckD8L” and “onlyletters”. The directory showed the exact value on patient 3dc1b11c.

The future-birth fixtures used valid fictional phone numbers as a phone acceptance control. The two letters-only values cannot be dialed as stored.

The reversed appointment interval and the scope of the pending laboratory “View all” link remain leads. Neither is counted in the report.

## Live recheck of all ten findings · 8 December 2026

Started from Overview in a new in-app tab displaying Student Workspace / Admin. All ten reported behaviors reproduced. The pagination observation is a cross-module usability inconsistency. For the two registration checks, the expectation follows from the meaning of the field label. The app gives no explicit validation policy for those cases.

| Finding | Recheck and control |
|---|---|
| Invoice arithmetic | Fresh invoice 1367c77e retained quantity 3 and unit price ₹12.50 but showed subtotal ₹12.50 and ₹13.25 due after ₹2.25 tax and ₹1.50 discount. Expected ₹38.25. Also reopened d154d1e6 with identical figures. |
| Partial-payment total | On the new invoice, recording a fictional ₹3 cash payment changed both list columns to ₹10.25. Detail retained total ₹13.25 and paid ₹3. Reopened 1603b5a1 and 1603b500. Their respective totals/balances were ₹20/₹13 and ₹13.25/₹8.25. The previous report incorrectly gave ₹13 for both list balances. |
| Upcoming visits | All five visible scheduled visits were in the past, dated from 22 May 1988 to 1 January 1990. |
| Low-stock search | With QANoMatchD8Z742, All medications returned 0 records. Keeping the term and selecting Low stock returned 103, including New Medication 2. |
| Medication dialog focus | Opening Add medication focused Close dialog. Shift+Tab from there and Tab from Save changes both made BODY the active element. |
| Full-name search | Submitted QASageD8 Synthetic through both Find a patient and Search patients. Both returned 0. QASageD8 alone returned patient 4b40fea2 through each route. |
| Pagination | With Previous disabled in both modules, Patients showed 354 records · Page 0 and Appointments showed 687 records · Page 1. The inconsistency is in the displayed numbering. |
| Appointment name | Two rows showed only 9dc9de4b. Another showed QAClaude Valid Synthetic for the same suffix. Selecting the ID-only button opened the chart headed QAClaude Valid Synthetic. |
| Future birth | Registered QAAuditBirthK Synthetic with a numeric phone. After a reload and first-name search, patient 1367c764 showed 1 January 2040. |
| Letters-only phone | Registered QAAuditPhoneK Synthetic with a past birth date. After a reload and first-name search, patient 1367c76b retained syntheticletters. |

The registrations, invoice and payment used fictional workshop data. The recheck covered the in-app browser only. Independent browser-profile isolation was unverified.
