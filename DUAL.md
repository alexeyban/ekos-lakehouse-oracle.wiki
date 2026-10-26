<!-- ekos-docs:managed -->
# DUAL

Area [OTHER](Area-OTHER) · class **unclassified** (proposed) · from DDL (postgres)

## Columns

| column | type | key | not null | business name | references (code) | nulls | distinct |
|---|---|---|---|---|---|---|---|
| `dummy` | CHAR |  |  |  |  |  |  |

*references (code)* is the table the application model's code says a column points to; *Foreign keys* below are the constraints the database declares. Counts come from the profile; no value is ever shown.

## Foreign keys

**References**

_None._

**Referenced by**

_None._

## Read by

| kind | name |
|---|---|
| Procedure | [InvoiceopenToDate](InvoiceopenToDate()) |
| Procedure | [InvoicepaidToDate](InvoicepaidToDate()) |
| Procedure | [invoiceOpen](invoiceOpen()) |
| Procedure | [invoicePaid](invoicePaid()) |
| Procedure | [nextBusinessDay](nextBusinessDay()) |
| Procedure | [paymentAllocated](paymentAllocated()) |
| Procedure | [paymentAvailable](paymentAvailable()) |
| Procedure | [paymentTermDiscount](paymentTermDiscount()) |

## Schema history

1 change(s); the latest:

| applied | release | operation | column | tickets |
|---|---|---|---|---|
| 2024-06-07T21:07 | iD11 | `drop_table` |  | IDEMPIERE-6166 |

## Notes

_Business notes about this table._
