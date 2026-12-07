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
