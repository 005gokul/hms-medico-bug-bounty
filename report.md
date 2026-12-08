# Billing charges for one unit when quantity is three

1. In HMS Medico Student Workspace as Admin, open “Billing” → “Create invoice”. Select a fictional patient and enter one item with “Quantity” 3 and “Unit price” ₹12.50.
2. Enter ₹2.25 tax and ₹1.50 discount. Save, reload, and open “View”.

Expected subtotal ₹37.50 and balance ₹38.25. Saved details retained quantity 3 and price ₹12.50, but showed subtotal ₹12.50 and balance ₹13.25. Three invoices reproduced the ₹25.00 undercharge. Quantity-one controls showed the expected ₹13.25.

# Billing list shows the balance as the total after payment

1. Create a fictional invoice for one ₹20.00 item. Confirm “Total” and “Balance” both show ₹20.00.
2. Open “View” → “Record payment”. Record a fictional ₹7.00 cash payment and compare the list with “Record details”.

Expected total ₹20.00 and balance ₹13.00. The list displayed ₹13.00 in both columns, while details retained total ₹20.00. A second invoice reproduced the discrepancy, which persisted after reload. Staff cannot read the original charge reliably from the list.

# Overview shows past visits under upcoming appointments

1. On 8 December 2026, open “Overview” and find “Upcoming appointments”.
2. Compare the displayed dates with the dashboard date, then reload.

The section describes “The next scheduled visits across your hospital”, so visits should be dated today or later. Across both page loads, all five entries were dated between 1988 and 1990. Past visits occupied the slots intended for upcoming ones.
