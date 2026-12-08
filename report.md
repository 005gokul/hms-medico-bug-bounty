# HMS Medico · Student Workspace / Admin

## Billing undercharges multiple units

1. Invoice three ₹12.50 units with ₹2.25 tax and ₹1.50 discount.
2. Reopen “View”. Expected ₹38.25 due. Four invoices showed ₹13.25.

## Billing total changes after payment

1. Record ₹7 against a ₹20 invoice.
2. Compare list and details. Expected ₹20 total. List showed the ₹13 balance as total.

## Upcoming appointments include past visits

1. Reload “Overview” on 8 December 2026.
2. “Upcoming appointments” showed five past visits dated 1988–1990.

## Low stock ignores medication search

1. Search “QANoMatchD8Z742”. Expect zero matches.
2. Apply “Low stock”. Unrelated medications appeared.

## Pharmacy dialog loses keyboard focus

1. Open “Add medication”.
2. Shift+Tab from “Close dialog”. Focus left the form instead of wrapping to “Save changes”.

## Patient search misses full names

1. Submit “QASageD8 Synthetic” in “Find a patient” or “Search patients”.
2. Expected the patient. “QASageD8” alone returned it.

## Patients uses inconsistent page numbering

1. Open “Patients”. With “Previous” disabled, it shows “Page 0”.
2. Compare “Appointments”, which starts at “Page 1”.

## Appointments omits patient names

1. Open “Appointments”.
2. Compare rows for QAClaude Valid Synthetic. Two display only ID 9dc9de4b where the name should appear.

## Patients accepts future births

1. Save a fictional patient with “Date of birth” in 2040.
2. Expected rejection. The future date persisted.

## Patients accepts letters as a phone number

1. Register with “Phone” set to “syntheticletters”.
2. Expected rejection. The directory retained the value.
