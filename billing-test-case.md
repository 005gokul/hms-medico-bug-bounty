# Billing invoice total uses the entered quantity

Executed on 7 December 2026 through the hosted HMS Medico interface using Codex browser controls. The starting page was “Overview” and the workspace displayed “Student Workspace” and “Admin”. The patient and medical record below are fictional workshop fixtures.

| Form field | Value used |
|---|---|
| Patient | QAJuniperD7 Synthetic |
| Medical record ID | 6b164500a8f96c214f0b14d7 |
| Description | Synthetic workshop item D7 |
| Quantity | 3 for each reproduction, 1 for the control |
| Unit price | ₹12.50 |
| Tax amount | ₹2.25 |
| Discount amount | ₹1.50 |

## Procedure

1. From “Overview”, open “Billing” and select “Create invoice”.
2. Select the test patient, enter the medical record ID, and enter one invoice item using the values above.
3. Enter the tax and discount amounts and select “Save changes”. Leave the invoice unpaid.
4. Reload “Billing”, select the patient filter, choose “Apply filters”, and open the invoice using “View”.
5. In “Record details”, compare the saved quantity and unit price with the inputs. Check that the line amount and subtotal equal quantity × unit price. Check that the total and balance equal subtotal + tax − discount and agree with the Billing list.
6. Open a new browser tab in the same profile and create a second quantity-three invoice. Create a third invoice with quantity one, keeping all other inputs identical. Reload, filter by patient, and check both saved invoices.

## Execution results

| Invoice reference | Saved quantity | Expected subtotal | Saved subtotal | Expected balance | Saved balance | Result |
|---|---:|---:|---:|---:|---:|---|
| a69cf978 | 3 | ₹37.50 | ₹12.50 | ₹38.25 | ₹13.25 | Failed |
| a69cf982 | 3 | ₹37.50 | ₹12.50 | ₹38.25 | ₹13.25 | Failed |
| 95e1c76b | 1 | ₹12.50 | ₹12.50 | ₹13.25 | ₹13.25 | Passed |

The saved quantity and unit price matched the inputs in all three trials. Both quantity-three invoices understated the unpaid balance by ₹25.00. [Saved invoice screenshot](billing-invoice-detail.jpg)
