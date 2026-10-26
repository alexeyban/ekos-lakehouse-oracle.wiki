<!-- ekos-docs:managed -->
# DUAL

Area [OTHER](Sales-Area-OTHER) · class **unclassified** (proposed) · from DDL (postgres)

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
| Procedure | [InvoiceopenToDate](Sales-InvoiceopenToDate()) |
| Procedure | [InvoicepaidToDate](Sales-InvoicepaidToDate()) |
| Procedure | [invoiceOpen](Sales-invoiceOpen()) |
| Procedure | [invoicePaid](Sales-invoicePaid()) |
| Procedure | [nextBusinessDay](Sales-nextBusinessDay()) |
| Procedure | [paymentAllocated](Sales-paymentAllocated()) |
| Procedure | [paymentAvailable](Sales-paymentAvailable()) |
| Procedure | [paymentTermDiscount](Sales-paymentTermDiscount()) |

## Schema history

1 change(s); the latest:

| applied | release | operation | column | tickets |
|---|---|---|---|---|
| 2024-06-07T21:07 | iD11 | `drop_table` |  | IDEMPIERE-6166 |

## Notes

_Business notes about this table._
