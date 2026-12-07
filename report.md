# Billing charges for one unit when the invoice shows three

In the HMS Medico Student Workspace, an Admin can save an invoice that lists three units but charges for only one. The error affects both the invoice total and the unpaid balance shown in Billing.

1. Open “Billing” and select “Create invoice”. Select a fictional patient. Under “Invoice items”, enter a description, set “Quantity” to 3 and set “Unit price” to ₹12.50.
2. Enter ₹2.25 in “Tax amount” and ₹1.50 in “Discount amount”, then select “Save changes”.
3. Reload Billing, filter by the same patient and choose “View” on the new invoice. Compare the saved quantity, unit price, subtotal and balance.

Three units at ₹12.50 should produce a ₹37.50 subtotal. Adding ₹2.25 tax and subtracting ₹1.50 discount gives ₹38.25 due. “Record details” showed quantity 3 and unit price 12.5, yet the line amount and subtotal were both 12.5. The invoice list and detail view both showed ₹13.25 due.

Two independently created quantity-three invoices produced the same ₹25.00 shortfall, including one created from a newly opened browser tab. A control invoice for the same patient used identical inputs except for quantity 1. Its ₹13.25 total was correct. A staff member relying on the displayed balance would therefore request ₹25.00 too little on either three-unit invoice.
