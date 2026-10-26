<!-- ekos-docs:managed -->
# S_TIMEEXPENSELINE

Area [S](Area-S) · class **business** (proposed) · read from database `idempiere-db` (owner `ADEMPIERE`) · 4 row(s) when profiled

Application model: `org.compiere.model.X_S_TimeExpenseLine`, access level 1 - Org.

## Columns

| column | type | key | not null | business name | references (code) | nulls | distinct |
|---|---|---|---|---|---|---|---|
| `S_TIMEEXPENSELINE_ID` | NUMBER(10,0) | PK | yes | Expense Line |  | 0 | 4 |
| `AD_CLIENT_ID` | NUMBER(10,0) |  | yes | Tenant |  | 0 | 1 |
| `AD_ORG_ID` | NUMBER(10,0) |  | yes | Organization |  | 0 | 1 |
| `ISACTIVE` | CHAR(1) |  | yes | Active |  | 0 | 1 |
| `CREATED` | DATE |  | yes | Created |  | 0 | 4 |
| `CREATEDBY` | NUMBER(10,0) |  | yes | Created By |  | 0 | 1 |
| `UPDATED` | DATE |  | yes | Updated |  | 0 | 4 |
| `UPDATEDBY` | NUMBER(10,0) |  | yes | Updated By |  | 0 | 2 |
| `S_TIMEEXPENSE_ID` | NUMBER(10,0) |  | yes | Expense Report | [S_TIMEEXPENSE](S_TIMEEXPENSE) | 0 | 1 |
| `LINE` | NUMBER(10,0) |  | yes | Line No |  | 0 | 4 |
| `ISTIMEREPORT` | CHAR(1) |  | yes | Time Report |  | 0 | 2 |
| `DATEEXPENSE` | DATE |  |  | Expense Date |  | 0 | 2 |
| `M_PRODUCT_ID` | NUMBER(10,0) |  |  | Product | [M_PRODUCT](M_PRODUCT) | 1 | 2 |
| `QTY` | NUMBER |  |  | Quantity |  | 0 | 3 |
| `EXPENSEAMT` | NUMBER |  |  | Expense Amount |  | 0 | 2 |
| `C_CURRENCY_ID` | NUMBER(10,0) |  |  | Currency | [C_CURRENCY](C_CURRENCY) | 0 | 1 |
| `CONVERTEDAMT` | NUMBER |  |  | Converted Amount |  | 0 | 2 |
| `S_RESOURCEASSIGNMENT_ID` | NUMBER(10,0) |  |  | Resource Assignment |  | 2 | 2 |
| `DESCRIPTION` | VARCHAR2(255 CHAR) |  |  | Description |  | 1 | 3 |
| `NOTE` | VARCHAR2(255 CHAR) |  |  | Note |  | 4 | 0 |
| `ISINVOICED` | CHAR(1) |  | yes | Invoiced |  | 0 | 2 |
| `C_BPARTNER_ID` | NUMBER(10,0) |  |  | Business Partner | [C_BPARTNER](C_BPARTNER) | 0 | 1 |
| `C_PROJECT_ID` | NUMBER(10,0) |  |  | Project | [C_PROJECT](C_PROJECT) | 0 | 1 |
| `C_ACTIVITY_ID` | NUMBER(10,0) |  |  | Activity | [C_ACTIVITY](C_ACTIVITY) | 4 | 0 |
| `C_CAMPAIGN_ID` | NUMBER(10,0) |  |  | Campaign | [C_CAMPAIGN](C_CAMPAIGN) | 4 | 0 |
| `C_INVOICELINE_ID` | NUMBER(10,0) |  |  | Invoice Line | [C_INVOICELINE](C_INVOICELINE) | 4 | 0 |
| `INVOICEPRICE` | NUMBER |  |  | Invoice Price |  | 0 | 2 |
| `C_UOM_ID` | NUMBER(10,0) |  |  | UOM | [C_UOM](C_UOM) | 3 | 1 |
| `C_ORDERLINE_ID` | NUMBER(10,0) |  |  | Sales Order Line | [C_ORDERLINE](C_ORDERLINE) | 4 | 0 |
| `C_PROJECTPHASE_ID` | NUMBER(10,0) |  |  | Project Phase | [C_PROJECTPHASE](C_PROJECTPHASE) | 4 | 0 |
| `C_PROJECTTASK_ID` | NUMBER(10,0) |  |  | Project Task | [C_PROJECTTASK](C_PROJECTTASK) | 4 | 0 |
| `S_TIMETYPE_ID` | NUMBER(10,0) |  |  | Time Type | [S_TIMETYPE](S_TIMETYPE) | 4 | 0 |
| `PROCESSED` | CHAR(1) |  | yes | Processed |  | 0 | 1 |
| `QTYINVOICED` | NUMBER |  |  | Quantity Invoiced |  | 4 | 0 |
| `QTYREIMBURSED` | NUMBER |  |  | Quantity Reimbursed |  | 4 | 0 |
| `PRICEINVOICED` | NUMBER |  |  | Price Invoiced |  | 4 | 0 |
| `PRICEREIMBURSED` | NUMBER |  |  | Price Reimbursed |  | 4 | 0 |
| `S_TIMEEXPENSELINE_UU` | VARCHAR2(36 CHAR) |  |  | S_TimeExpenseLine_UU |  | 0 | 4 |
| `LINENETAMT` | NUMBER |  |  | Line Amount |  | 3 | 1 |

*references (code)* is the table the application model's code says a column points to; *Foreign keys* below are the constraints the database declares. Counts come from the profile; no value is ever shown.

## Check constraints

| name | expression |
|---|---|
| `SYS_C0019789` | `IsTimeReport in ('Y','N')` |
| `SYS_C0019792` | `IsActive in ('Y','N')` |
| `SYS_C0019793` | `IsInvoiced in ('Y','N')` |

## Foreign keys

**References**

| table | columns | on delete |
|---|---|---|
| [C_ACTIVITY](C_ACTIVITY) | S_TIMEEXPENSELINE.C_ACTIVITY_ID → C_ACTIVITY.C_ACTIVITY_ID | NO ACTION |
| [C_BPARTNER](C_BPARTNER) | S_TIMEEXPENSELINE.C_BPARTNER_ID → C_BPARTNER.C_BPARTNER_ID | NO ACTION |
| [C_CAMPAIGN](C_CAMPAIGN) | S_TIMEEXPENSELINE.C_CAMPAIGN_ID → C_CAMPAIGN.C_CAMPAIGN_ID | NO ACTION |
| [C_CURRENCY](C_CURRENCY) | S_TIMEEXPENSELINE.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| [C_INVOICELINE](C_INVOICELINE) | S_TIMEEXPENSELINE.C_INVOICELINE_ID → C_INVOICELINE.C_INVOICELINE_ID | NO ACTION |
| [C_ORDERLINE](C_ORDERLINE) | S_TIMEEXPENSELINE.C_ORDERLINE_ID → C_ORDERLINE.C_ORDERLINE_ID | NO ACTION |
| [C_PROJECT](C_PROJECT) | S_TIMEEXPENSELINE.C_PROJECT_ID → C_PROJECT.C_PROJECT_ID | NO ACTION |
| [C_PROJECTPHASE](C_PROJECTPHASE) | S_TIMEEXPENSELINE.C_PROJECTPHASE_ID → C_PROJECTPHASE.C_PROJECTPHASE_ID | NO ACTION |
| [C_PROJECTTASK](C_PROJECTTASK) | S_TIMEEXPENSELINE.C_PROJECTTASK_ID → C_PROJECTTASK.C_PROJECTTASK_ID | NO ACTION |
| [C_UOM](C_UOM) | S_TIMEEXPENSELINE.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| [M_PRODUCT](M_PRODUCT) | S_TIMEEXPENSELINE.M_PRODUCT_ID → M_PRODUCT.M_PRODUCT_ID | NO ACTION |
| [S_RESOURCEASSIGNMENT](S_RESOURCEASSIGNMENT) | S_TIMEEXPENSELINE.S_RESOURCEASSIGNMENT_ID → S_RESOURCEASSIGNMENT.S_RESOURCEASSIGNMENT_ID | NO ACTION |
| [S_TIMEEXPENSE](S_TIMEEXPENSE) | S_TIMEEXPENSELINE.S_TIMEEXPENSE_ID → S_TIMEEXPENSE.S_TIMEEXPENSE_ID | CASCADE |
| [S_TIMETYPE](S_TIMETYPE) | S_TIMEEXPENSELINE.S_TIMETYPE_ID → S_TIMETYPE.S_TIMETYPE_ID | NO ACTION |

**Referenced by**

| table | columns | on delete |
|---|---|---|
| [C_PROJECTISSUE](C_PROJECTISSUE) | C_PROJECTISSUE.S_TIMEEXPENSELINE_ID → S_TIMEEXPENSELINE.S_TIMEEXPENSELINE_ID | NO ACTION |

```mermaid
erDiagram
  C_ACTIVITY ||--o{ S_TIMEEXPENSELINE : ""
  C_BPARTNER ||--o{ S_TIMEEXPENSELINE : ""
  C_CAMPAIGN ||--o{ S_TIMEEXPENSELINE : ""
  C_CURRENCY ||--o{ S_TIMEEXPENSELINE : ""
  C_INVOICELINE ||--o{ S_TIMEEXPENSELINE : ""
  C_ORDERLINE ||--o{ S_TIMEEXPENSELINE : ""
  C_PROJECT ||--o{ S_TIMEEXPENSELINE : ""
  C_PROJECTPHASE ||--o{ S_TIMEEXPENSELINE : ""
  C_PROJECTTASK ||--o{ S_TIMEEXPENSELINE : ""
  C_UOM ||--o{ S_TIMEEXPENSELINE : ""
  M_PRODUCT ||--o{ S_TIMEEXPENSELINE : ""
  S_RESOURCEASSIGNMENT ||--o{ S_TIMEEXPENSELINE : ""
  S_TIMEEXPENSE ||--o{ S_TIMEEXPENSELINE : ""
  S_TIMEEXPENSELINE ||--o{ C_PROJECTISSUE : ""
  S_TIMETYPE ||--o{ S_TIMEEXPENSELINE : ""
```

## Write behaviour

- updates: **raw_sql_skips_updated**
- deletes: **deleted_by_users, deleted_by_cascade**
- change log: **recorded**
- evidence: 3 citation(s)

## Schema history

45 change(s); the latest:

| applied | release | operation | column | tickets |
|---|---|---|---|---|
| 2023-12-04T16:13 | iD10 | `drop_column` | PriceEntered | IDEMPIERE-5602 |
| 2023-12-04T16:13 | iD10 | `add_column` | LineNetAmt | IDEMPIERE-5602 |
| 2023-12-04T16:13 | iD10 | `drop_column` | PriceEntered | IDEMPIERE-5602 |
| 2023-12-04T16:13 | iD10 | `add_column` | LineNetAmt | IDEMPIERE-5602 |
| 2023-04-09T15:47 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2023-04-09T15:47 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2023-03-07T15:43 | iD10 | `add_column` | PriceEntered | IDEMPIERE-5602 |
| 2023-03-07T15:43 | iD10 | `add_column` | PriceEntered | IDEMPIERE-5602 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |

## Open conflicts

| type | attribute | explanation |
|---|---|---|
| `mandatory_but_nullable` | `columns.DateExpense.nullable` | unexplained |

## Notes

_Business notes about this table._
