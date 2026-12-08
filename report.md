# Billing invoice quantity understates charges

In HMS Medico Student Workspace, an Admin can save an invoice that lists three units but charges for one.

1. Open “Billing” → “Create invoice” and select a fictional patient. Enter a description, “Quantity” 3 and “Unit price” ₹12.50.
2. Enter “Tax amount” ₹2.25 and “Discount amount” ₹1.50. Save, reload Billing, filter by the patient and select “View”.
3. Compare the quantity, unit price, line amount, subtotal and balance.

The expected subtotal is ₹37.50 and the unpaid balance is ₹38.25. The saved detail showed quantity 3 and unit price 12.5, but line amount and subtotal 12.5. The balance was ₹13.25, an understatement of ₹25.00. Three quantity-three invoices reproduced the result. Quantity-one controls showed the expected ₹13.25. One repeat used the patient chart’s “Create invoice” action.

# Billing list shows balance as total after partial payment

1. Create an invoice for one fictional item at ₹20.00. The list and detail show ₹20.00 total and ₹20.00 balance.
2. Open “View” → “Record payment”, record a fictional cash payment of ₹7.00, and return to Billing.
3. Compare the list’s “Total” and “Balance” columns with “Record details”.

The detail retained total amount 20, amount paid 7 and balance 13. The list showed ₹13.00 under both “Total” and “Balance”. A separate invoice reproduced the discrepancy after a ₹5 payment. Reloading and opening a fresh tab preserved the list result. Staff cannot reliably read the original invoice total from the list.
