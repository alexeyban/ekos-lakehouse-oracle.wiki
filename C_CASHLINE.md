<!-- ekos-docs:managed -->
# C_CASHLINE

Area [C](Area-C) · class **business** (proposed) · read from database `idempiere-db` (owner `ADEMPIERE`) · 5 row(s) when profiled

Application model: `org.compiere.model.X_C_CashLine`, access level 3 - Client - Org.

## Columns

| column | type | key | not null | business name | references (code) | nulls | distinct |
|---|---|---|---|---|---|---|---|
| `C_CASHLINE_ID` | NUMBER(10,0) | PK | yes | Cash Journal Line |  | 0 | 5 |
| `AD_CLIENT_ID` | NUMBER(10,0) |  | yes | Tenant |  | 0 | 1 |
| `AD_ORG_ID` | NUMBER(10,0) |  | yes | Organization |  | 0 | 1 |
| `ISACTIVE` | CHAR(1) |  | yes | Active |  | 0 | 1 |
| `CREATED` | DATE |  | yes | Created |  | 0 | 5 |
| `CREATEDBY` | NUMBER(10,0) |  | yes | Created By |  | 0 | 2 |
| `UPDATED` | DATE |  | yes | Updated |  | 0 | 5 |
| `UPDATEDBY` | NUMBER(10,0) |  | yes | Updated By |  | 0 | 2 |
| `C_CASH_ID` | NUMBER(10,0) |  | yes | Cash Journal | [C_CASH](C_CASH) | 0 | 3 |
| `LINE` | NUMBER(10,0) |  | yes | Line No |  | 0 | 3 |
| `DESCRIPTION` | VARCHAR2(255 CHAR) |  |  | Description |  | 3 | 2 |
| `CASHTYPE` | CHAR(1) |  | yes | Cash Type |  | 0 | 4 |
| `C_BANKACCOUNT_ID` | NUMBER(10,0) |  |  | Bank Account | [C_BANKACCOUNT](C_BANKACCOUNT) | 2 | 1 |
| `C_CHARGE_ID` | NUMBER(10,0) |  |  | Charge | [C_CHARGE](C_CHARGE) | 5 | 0 |
| `C_INVOICE_ID` | NUMBER(10,0) |  |  | Invoice | [C_INVOICE](C_INVOICE) | 3 | 2 |
| `C_CURRENCY_ID` | NUMBER(10,0) |  |  | Currency | [C_CURRENCY](C_CURRENCY) | 0 | 1 |
| `AMOUNT` | NUMBER |  | yes | Amount |  | 0 | 5 |
| `DISCOUNTAMT` | NUMBER |  |  | Discount Amount |  | 0 | 1 |
| `WRITEOFFAMT` | NUMBER |  |  | Write-off Amount |  | 0 | 1 |
| `ISGENERATED` | CHAR(1) |  |  | Generated |  | 0 | 2 |
| `PROCESSED` | CHAR(1) |  | yes | Processed |  | 0 | 2 |
| `C_PAYMENT_ID` | NUMBER(10,0) |  |  | Payment | [C_PAYMENT](C_PAYMENT) | 5 | 0 |
| `C_CASHLINE_UU` | VARCHAR2(36 CHAR) |  |  | C_CashLine_UU |  | 0 | 5 |

*references (code)* is the table the application model's code says a column points to; *Foreign keys* below are the constraints the database declares. Counts come from the profile; no value is ever shown.

## Check constraints

| name | expression |
|---|---|
| `SYS_C0022735` | `IsGenerated in ('Y','N')` |
| `SYS_C0022737` | `IsActive in ('Y','N')` |

## Foreign keys

**References**

| table | columns | on delete |
|---|---|---|
| [C_BANKACCOUNT](C_BANKACCOUNT) | C_CASHLINE.C_BANKACCOUNT_ID → C_BANKACCOUNT.C_BANKACCOUNT_ID | NO ACTION |
| [C_CASH](C_CASH) | C_CASHLINE.C_CASH_ID → C_CASH.C_CASH_ID | CASCADE |
| [C_CHARGE](C_CHARGE) | C_CASHLINE.C_CHARGE_ID → C_CHARGE.C_CHARGE_ID | NO ACTION |
| [C_CURRENCY](C_CURRENCY) | C_CASHLINE.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| [C_INVOICE](C_INVOICE) | C_CASHLINE.C_INVOICE_ID → C_INVOICE.C_INVOICE_ID | NO ACTION |
| [C_PAYMENT](C_PAYMENT) | C_CASHLINE.C_PAYMENT_ID → C_PAYMENT.C_PAYMENT_ID | NO ACTION |

**Referenced by**

| table | columns | on delete |
|---|---|---|
| [C_ALLOCATIONLINE](C_ALLOCATIONLINE) | C_ALLOCATIONLINE.C_CASHLINE_ID → C_CASHLINE.C_CASHLINE_ID | NO ACTION |
| [C_INVOICE](C_INVOICE) | C_INVOICE.C_CASHLINE_ID → C_CASHLINE.C_CASHLINE_ID | NO ACTION |
| [C_ORDER](C_ORDER) | C_ORDER.C_CASHLINE_ID → C_CASHLINE.C_CASHLINE_ID | NO ACTION |

```mermaid
erDiagram
  C_BANKACCOUNT ||--o{ C_CASHLINE : ""
  C_CASH ||--o{ C_CASHLINE : ""
  C_CASHLINE ||--o{ C_ALLOCATIONLINE : ""
  C_CASHLINE ||--o{ C_INVOICE : ""
  C_CASHLINE ||--o{ C_ORDER : ""
  C_CHARGE ||--o{ C_CASHLINE : ""
  C_CURRENCY ||--o{ C_CASHLINE : ""
  C_INVOICE ||--o{ C_CASHLINE : ""
  C_PAYMENT ||--o{ C_CASHLINE : ""
```

## Write behaviour

- updates: **raw_sql_skips_updated**
- deletes: **deleted_by_users, deleted_by_cascade**
- change log: **recorded**
- evidence: 3 citation(s)

## Read by

| kind | name |
|---|---|
| Procedure | [migr_fix_payment_cashline](migr_fix_payment_cashline()) |
| View | `RV_CASH_DETAIL` |
| View | `rv_cash_detail` |

## Written by

| kind | name |
|---|---|
| Procedure | [migr_fix_payment_cashline](migr_fix_payment_cashline()) |

## Schema history

20 change(s); the latest:

| applied | release | operation | column | tickets |
|---|---|---|---|---|
| 2023-04-09T15:47 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2023-04-09T15:47 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2020-08-04T01:00 | i7.1z | `modify_column` | C_CASHLINE_UU | IDEMPIERE-3862 |

## Notes

_Business notes about this table._
