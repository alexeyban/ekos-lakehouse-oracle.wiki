<!-- ekos-docs:managed -->
# M_PRICELIST

Area [M](Area-M) · class **business** (proposed) · read from database `idempiere-db` (owner `ADEMPIERE`) · 4 row(s) when profiled

Application model: `org.compiere.model.X_M_PriceList`, access level 3 - Client - Org.

## Columns

| column | type | key | not null | business name | references (code) | nulls | distinct |
|---|---|---|---|---|---|---|---|
| `M_PRICELIST_ID` | NUMBER(10,0) | PK | yes | Price List |  | 0 | 4 |
| `AD_CLIENT_ID` | NUMBER(10,0) |  | yes | Tenant |  | 0 | 1 |
| `AD_ORG_ID` | NUMBER(10,0) |  | yes | Organization |  | 0 | 2 |
| `ISACTIVE` | CHAR(1) |  | yes | Active |  | 0 | 1 |
| `CREATED` | DATE |  | yes | Created |  | 0 | 4 |
| `CREATEDBY` | NUMBER(10,0) |  | yes | Created By |  | 0 | 2 |
| `UPDATED` | DATE |  | yes | Updated |  | 0 | 4 |
| `UPDATEDBY` | NUMBER(10,0) |  | yes | Updated By |  | 0 | 2 |
| `NAME` | VARCHAR2(60 CHAR) |  | yes | Name |  | 0 | 4 |
| `DESCRIPTION` | VARCHAR2(255 CHAR) |  |  | Description |  | 0 | 4 |
| `BASEPRICELIST_ID` | NUMBER(10,0) |  |  | Base Price List | [M_PRICELIST](M_PRICELIST) | 3 | 1 |
| `ISTAXINCLUDED` | CHAR(1) |  | yes | Price includes Tax |  | 0 | 1 |
| `ISSOPRICELIST` | CHAR(1) |  | yes | Sales Price list |  | 0 | 2 |
| `ISDEFAULT` | CHAR(1) |  | yes | Default |  | 0 | 2 |
| `C_CURRENCY_ID` | NUMBER(10,0) |  | yes | Currency | [C_CURRENCY](C_CURRENCY) | 0 | 2 |
| `ENFORCEPRICELIMIT` | CHAR(1) |  | yes | Enforce price limit |  | 0 | 2 |
| `PRICEPRECISION` | NUMBER(10,0) |  | yes | Price Precision |  | 0 | 1 |
| `ISMANDATORY` | CHAR(1) |  |  | Mandatory |  | 0 | 1 |
| `ISPRESENTFORPRODUCT` | CHAR(1) |  |  | Is Present For Product |  | 0 | 1 |
| `M_PRICELIST_UU` | VARCHAR2(36 CHAR) |  |  | M_PriceList_UU |  | 0 | 4 |

*references (code)* is the table the application model's code says a column points to; *Foreign keys* below are the constraints the database declares. Counts come from the profile; no value is ever shown.

## Check constraints

| name | expression |
|---|---|
| `SYS_C0020924` | `IsTaxIncluded in ('Y','N')` |
| `SYS_C0020925` | `IsActive in ('Y','N')` |
| `SYS_C0020927` | `IsSOPriceList in ('Y','N')` |
| `SYS_C0020929` | `EnforcePriceLimit in ('Y','N')` |

## Foreign keys

**References**

| table | columns | on delete |
|---|---|---|
| [C_CURRENCY](C_CURRENCY) | M_PRICELIST.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| [M_PRICELIST](M_PRICELIST) | M_PRICELIST.BASEPRICELIST_ID → M_PRICELIST.M_PRICELIST_ID | NO ACTION |

**Referenced by**

| table | columns | on delete |
|---|---|---|
| [B_TOPICTYPE](B_TOPICTYPE) | B_TOPICTYPE.M_PRICELIST_ID → M_PRICELIST.M_PRICELIST_ID | NO ACTION |
| [C_BPARTNER](C_BPARTNER) | C_BPARTNER.PO_PRICELIST_ID → M_PRICELIST.M_PRICELIST_ID | SET NULL |
| [C_BP_GROUP](C_BP_GROUP) | C_BP_GROUP.PO_PRICELIST_ID → M_PRICELIST.M_PRICELIST_ID | SET NULL |
| [C_INVOICE](C_INVOICE) | C_INVOICE.M_PRICELIST_ID → M_PRICELIST.M_PRICELIST_ID | NO ACTION |
| [C_ORDER](C_ORDER) | C_ORDER.M_PRICELIST_ID → M_PRICELIST.M_PRICELIST_ID | NO ACTION |
| [C_POS](C_POS) | C_POS.M_PRICELIST_ID → M_PRICELIST.M_PRICELIST_ID | NO ACTION |
| `I_INVOICE` | I_INVOICE.M_PRICELIST_ID → M_PRICELIST.M_PRICELIST_ID | SET NULL |
| `I_ORDER` | I_ORDER.M_PRICELIST_ID → M_PRICELIST.M_PRICELIST_ID | SET NULL |
| `I_PRICELIST` | I_PRICELIST.M_PRICELIST_ID → M_PRICELIST.M_PRICELIST_ID | NO ACTION |
| [M_FORECAST](M_FORECAST) | M_FORECAST.M_PRICELIST_ID → M_PRICELIST.M_PRICELIST_ID | NO ACTION |
| [M_PRICELIST](M_PRICELIST) | M_PRICELIST.BASEPRICELIST_ID → M_PRICELIST.M_PRICELIST_ID | NO ACTION |
| [M_PRICELIST_TRL](M_PRICELIST_TRL) | M_PRICELIST_TRL.M_PRICELIST_ID → M_PRICELIST.M_PRICELIST_ID | CASCADE |
| [M_PRICELIST_VERSION](M_PRICELIST_VERSION) | M_PRICELIST_VERSION.M_PRICELIST_ID → M_PRICELIST.M_PRICELIST_ID | CASCADE |
| [M_PROMOTIONPRECONDITION](M_PROMOTIONPRECONDITION) | M_PROMOTIONPRECONDITION.M_PRICELIST_ID → M_PRICELIST.M_PRICELIST_ID | NO ACTION |
| [M_REQUISITION](M_REQUISITION) | M_REQUISITION.M_PRICELIST_ID → M_PRICELIST.M_PRICELIST_ID | NO ACTION |
| [S_TIMEEXPENSE](S_TIMEEXPENSE) | S_TIMEEXPENSE.M_PRICELIST_ID → M_PRICELIST.M_PRICELIST_ID | NO ACTION |
| [U_POSTERMINAL](U_POSTERMINAL) | U_POSTERMINAL.PO_PRICELIST_ID → M_PRICELIST.M_PRICELIST_ID | NO ACTION |
| [W_BASKET](W_BASKET) | W_BASKET.M_PRICELIST_ID → M_PRICELIST.M_PRICELIST_ID | NO ACTION |
| [W_STORE](W_STORE) | W_STORE.M_PRICELIST_ID → M_PRICELIST.M_PRICELIST_ID | NO ACTION |

```mermaid
erDiagram
  C_CURRENCY ||--o{ M_PRICELIST : ""
  M_PRICELIST ||--o{ B_TOPICTYPE : ""
  M_PRICELIST ||--o{ C_BPARTNER : ""
  M_PRICELIST ||--o{ C_BP_GROUP : ""
  M_PRICELIST ||--o{ C_INVOICE : ""
  M_PRICELIST ||--o{ C_ORDER : ""
  M_PRICELIST ||--o{ C_POS : ""
  M_PRICELIST ||--o{ I_INVOICE : ""
  M_PRICELIST ||--o{ I_ORDER : ""
  M_PRICELIST ||--o{ I_PRICELIST : ""
  M_PRICELIST ||--o{ M_FORECAST : ""
  M_PRICELIST ||--o{ M_PRICELIST : ""
  M_PRICELIST ||--o{ M_PRICELIST_TRL : ""
  M_PRICELIST ||--o{ M_PRICELIST_VERSION : ""
  M_PRICELIST ||--o{ M_PROMOTIONPRECONDITION : ""
  M_PRICELIST ||--o{ M_REQUISITION : ""
  M_PRICELIST ||--o{ S_TIMEEXPENSE : ""
  M_PRICELIST ||--o{ U_POSTERMINAL : ""
  M_PRICELIST ||--o{ W_BASKET : ""
  M_PRICELIST ||--o{ W_STORE : ""
```

## Write behaviour

- updates: **po_only**
- deletes: **deleted_by_users**
- change log: **recorded**
- evidence: 1 citation(s)

## Read by

| kind | name |
|---|---|
| Procedure | [M_PRICELIST_CREATE](M_PriceList_Create()) |
| Procedure | [M_PriceList_Create](M_PriceList_Create()) |
| View | `M_PRODUCT_SUBSTITUTERELATED_V` |
| View | `RV_M_FORECAST` |
| View | `m_product_substituterelated_v` |
| View | `rv_m_forecast` |

## Schema history

18 change(s); the latest:

| applied | release | operation | column | tickets |
|---|---|---|---|---|
| 2023-04-09T15:47 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2023-04-09T15:47 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2020-08-04T01:00 | i7.1z | `modify_column` | DESCRIPTION | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `drop_column` | tmp_col_3_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `add_column` | tmp_col_2_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `modify_column` | NAME | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `modify_column` | NAME | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `add_column` | tmp_col_3_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `add_column` | tmp_col_1_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `drop_column` | tmp_col_2_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `modify_column` | NAME | IDEMPIERE-3862 |

## Notes

_Business notes about this table._
