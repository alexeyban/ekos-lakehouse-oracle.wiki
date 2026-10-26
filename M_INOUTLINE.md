<!-- ekos-docs:managed -->
# M_INOUTLINE

Area [M](Area-M) · class **business** (proposed) · read from database `idempiere-db` (owner `ADEMPIERE`) · 27 row(s) when profiled

Application model: `org.compiere.model.X_M_InOutLine`, access level 1 - Org.

## Columns

| column | type | key | not null | business name | references (code) | nulls | distinct |
|---|---|---|---|---|---|---|---|
| `M_INOUTLINE_ID` | NUMBER(10,0) | PK | yes | Shipment/Receipt Line |  | 0 | 27 |
| `AD_CLIENT_ID` | NUMBER(10,0) |  | yes | Tenant |  | 0 | 1 |
| `AD_ORG_ID` | NUMBER(10,0) |  | yes | Organization |  | 0 | 1 |
| `ISACTIVE` | CHAR(1) |  | yes | Active |  | 0 | 1 |
| `CREATED` | DATE |  | yes | Created |  | 0 | 10 |
| `CREATEDBY` | NUMBER(10,0) |  | yes | Created By |  | 0 | 2 |
| `UPDATED` | DATE |  | yes | Updated |  | 0 | 10 |
| `UPDATEDBY` | NUMBER(10,0) |  | yes | Updated By |  | 0 | 2 |
| `LINE` | NUMBER(10,0) |  | yes | Line No |  | 0 | 10 |
| `DESCRIPTION` | VARCHAR2(255 CHAR) |  |  | Description |  | 25 | 2 |
| `M_INOUT_ID` | NUMBER(10,0) |  | yes | Shipment/Receipt | [M_INOUT](M_INOUT) | 0 | 9 |
| `C_ORDERLINE_ID` | NUMBER(10,0) |  |  | Sales Order Line | [C_ORDERLINE](C_ORDERLINE) | 0 | 27 |
| `M_LOCATOR_ID` | NUMBER(10,0) |  |  | Locator | [M_LOCATOR](M_LOCATOR) | 1 | 1 |
| `M_PRODUCT_ID` | NUMBER(10,0) |  |  | Product | [M_PRODUCT](M_PRODUCT) | 0 | 20 |
| `C_UOM_ID` | NUMBER(10,0) |  | yes | UOM | [C_UOM](C_UOM) | 0 | 2 |
| `MOVEMENTQTY` | NUMBER |  | yes | Movement Quantity |  | 0 | 10 |
| `ISINVOICED` | CHAR(1) |  | yes | Invoiced |  | 0 | 2 |
| `M_ATTRIBUTESETINSTANCE_ID` | NUMBER(10,0) |  |  | Attribute Set Instance | [M_ATTRIBUTESETINSTANCE](M_ATTRIBUTESETINSTANCE) | 0 | 1 |
| `ISDESCRIPTION` | CHAR(1) |  | yes | Description Only |  | 0 | 1 |
| `CONFIRMEDQTY` | NUMBER |  |  | Confirmed Quantity |  | 0 | 1 |
| `PICKEDQTY` | NUMBER |  |  | Picked Quantity |  | 0 | 1 |
| `SCRAPPEDQTY` | NUMBER |  |  | Scrapped Quantity |  | 0 | 1 |
| `TARGETQTY` | NUMBER |  |  | Target Quantity |  | 0 | 1 |
| `REF_INOUTLINE_ID` | NUMBER(10,0) |  |  | Referenced Shipment Line |  | 27 | 0 |
| `PROCESSED` | CHAR(1) |  | yes | Processed |  | 0 | 1 |
| `QTYENTERED` | NUMBER |  | yes | Quantity |  | 0 | 10 |
| `C_CHARGE_ID` | NUMBER(10,0) |  |  | Charge | [C_CHARGE](C_CHARGE) | 27 | 0 |
| `C_PROJECT_ID` | NUMBER(10,0) |  |  | Project | [C_PROJECT](C_PROJECT) | 27 | 0 |
| `C_PROJECTPHASE_ID` | NUMBER(10,0) |  |  | Project Phase | [C_PROJECTPHASE](C_PROJECTPHASE) | 27 | 0 |
| `C_PROJECTTASK_ID` | NUMBER(10,0) |  |  | Project Task | [C_PROJECTTASK](C_PROJECTTASK) | 27 | 0 |
| `C_CAMPAIGN_ID` | NUMBER(10,0) |  |  | Campaign | [C_CAMPAIGN](C_CAMPAIGN) | 27 | 0 |
| `C_ACTIVITY_ID` | NUMBER(10,0) |  |  | Activity | [C_ACTIVITY](C_ACTIVITY) | 27 | 0 |
| `USER1_ID` | NUMBER(10,0) |  |  | User Element List 1 | [C_ELEMENTVALUE](C_ELEMENTVALUE) | 27 | 0 |
| `USER2_ID` | NUMBER(10,0) |  |  | User Element List 2 | [C_ELEMENTVALUE](C_ELEMENTVALUE) | 27 | 0 |
| `AD_ORGTRX_ID` | NUMBER(10,0) |  |  | Trx Organization |  | 27 | 0 |
| `M_RMALINE_ID` | NUMBER(10,0) |  |  | RMA Line | [M_RMALINE](M_RMALINE) | 27 | 0 |
| `REVERSALLINE_ID` | NUMBER(10,0) |  |  | Reversal Line | [M_INOUTLINE](M_INOUTLINE) | 27 | 0 |
| `M_INOUTLINE_UU` | VARCHAR2(36 CHAR) |  |  | M_InOutLine_UU |  | 0 | 27 |
| `QTYOVERRECEIPT` | NUMBER |  |  |  |  | 0 | 1 |
| `ISAUTOPRODUCE` | CHAR(1) |  |  | Auto Produce |  | 0 | 1 |

*references (code)* is the table the application model's code says a column points to; *Foreign keys* below are the constraints the database declares. Counts come from the profile; no value is ever shown.

## Check constraints

| name | expression |
|---|---|
| `SYS_C0019452` | `IsAutoProduce IN ('Y','N')` |
| `SYS_C0019453` | `IsActive in ('Y','N')` |
| `SYS_C0019455` | `IsInvoiced in ('Y','N')` |

## Foreign keys

**References**

| table | columns | on delete |
|---|---|---|
| [AD_ORG](AD_ORG) | M_INOUTLINE.AD_ORGTRX_ID → AD_ORG.AD_ORG_ID | NO ACTION |
| [C_ACTIVITY](C_ACTIVITY) | M_INOUTLINE.C_ACTIVITY_ID → C_ACTIVITY.C_ACTIVITY_ID | NO ACTION |
| [C_CAMPAIGN](C_CAMPAIGN) | M_INOUTLINE.C_CAMPAIGN_ID → C_CAMPAIGN.C_CAMPAIGN_ID | NO ACTION |
| [C_CHARGE](C_CHARGE) | M_INOUTLINE.C_CHARGE_ID → C_CHARGE.C_CHARGE_ID | NO ACTION |
| [C_ELEMENTVALUE](C_ELEMENTVALUE) | M_INOUTLINE.USER1_ID → C_ELEMENTVALUE.C_ELEMENTVALUE_ID | NO ACTION |
| [C_ORDERLINE](C_ORDERLINE) | M_INOUTLINE.C_ORDERLINE_ID → C_ORDERLINE.C_ORDERLINE_ID | NO ACTION |
| [C_PROJECT](C_PROJECT) | M_INOUTLINE.C_PROJECT_ID → C_PROJECT.C_PROJECT_ID | NO ACTION |
| [C_PROJECTPHASE](C_PROJECTPHASE) | M_INOUTLINE.C_PROJECTPHASE_ID → C_PROJECTPHASE.C_PROJECTPHASE_ID | NO ACTION |
| [C_PROJECTTASK](C_PROJECTTASK) | M_INOUTLINE.C_PROJECTTASK_ID → C_PROJECTTASK.C_PROJECTTASK_ID | NO ACTION |
| [C_UOM](C_UOM) | M_INOUTLINE.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| [M_ATTRIBUTESETINSTANCE](M_ATTRIBUTESETINSTANCE) | M_INOUTLINE.M_ATTRIBUTESETINSTANCE_ID → M_ATTRIBUTESETINSTANCE.M_ATTRIBUTESETINSTANCE_ID | NO ACTION |
| [M_INOUT](M_INOUT) | M_INOUTLINE.M_INOUT_ID → M_INOUT.M_INOUT_ID | CASCADE |
| [M_INOUTLINE](M_INOUTLINE) | M_INOUTLINE.REF_INOUTLINE_ID → M_INOUTLINE.M_INOUTLINE_ID | NO ACTION |
| [M_LOCATOR](M_LOCATOR) | M_INOUTLINE.M_LOCATOR_ID → M_LOCATOR.M_LOCATOR_ID | NO ACTION |
| [M_PRODUCT](M_PRODUCT) | M_INOUTLINE.M_PRODUCT_ID → M_PRODUCT.M_PRODUCT_ID | NO ACTION |
| [M_RMALINE](M_RMALINE) | M_INOUTLINE.M_RMALINE_ID → M_RMALINE.M_RMALINE_ID | NO ACTION |

**Referenced by**

| table | columns | on delete |
|---|---|---|
| [A_ASSET](A_ASSET) | A_ASSET.M_INOUTLINE_ID → M_INOUTLINE.M_INOUTLINE_ID | NO ACTION |
| [A_ASSET_ADDITION](A_ASSET_ADDITION) | A_ASSET_ADDITION.M_INOUTLINE_ID → M_INOUTLINE.M_INOUTLINE_ID | NO ACTION |
| [A_ASSET_DELIVERY](A_ASSET_DELIVERY) | A_ASSET_DELIVERY.M_INOUTLINE_ID → M_INOUTLINE.M_INOUTLINE_ID | CASCADE |
| [C_INVOICELINE](C_INVOICELINE) | C_INVOICELINE.M_INOUTLINE_ID → M_INOUTLINE.M_INOUTLINE_ID | NO ACTION |
| [C_LANDEDCOST](C_LANDEDCOST) | C_LANDEDCOST.M_INOUTLINE_ID → M_INOUTLINE.M_INOUTLINE_ID | NO ACTION |
| [C_LANDEDCOSTALLOCATION](C_LANDEDCOSTALLOCATION) | C_LANDEDCOSTALLOCATION.M_INOUTLINE_ID → M_INOUTLINE.M_INOUTLINE_ID | NO ACTION |
| [C_PROJECTISSUE](C_PROJECTISSUE) | C_PROJECTISSUE.M_INOUTLINE_ID → M_INOUTLINE.M_INOUTLINE_ID | NO ACTION |
| [M_COSTDETAIL](M_COSTDETAIL) | M_COSTDETAIL.M_INOUTLINE_ID → M_INOUTLINE.M_INOUTLINE_ID | NO ACTION |
| [M_INOUTLINE](M_INOUTLINE) | M_INOUTLINE.REF_INOUTLINE_ID → M_INOUTLINE.M_INOUTLINE_ID | NO ACTION |
| [M_INOUTLINECONFIRM](M_INOUTLINECONFIRM) | M_INOUTLINECONFIRM.M_INOUTLINE_ID → M_INOUTLINE.M_INOUTLINE_ID | CASCADE |
| [M_INOUTLINEMA](M_INOUTLINEMA) | M_INOUTLINEMA.M_INOUTLINE_ID → M_INOUTLINE.M_INOUTLINE_ID | CASCADE |
| [M_MATCHINV](M_MATCHINV) | M_MATCHINV.M_INOUTLINE_ID → M_INOUTLINE.M_INOUTLINE_ID | NO ACTION |
| [M_MATCHPO](M_MATCHPO) | M_MATCHPO.M_INOUTLINE_ID → M_INOUTLINE.M_INOUTLINE_ID | NO ACTION |
| [M_PACKAGELINE](M_PACKAGELINE) | M_PACKAGELINE.M_INOUTLINE_ID → M_INOUTLINE.M_INOUTLINE_ID | NO ACTION |
| [M_PRODUCTION](M_PRODUCTION) | M_PRODUCTION.M_INOUTLINE_ID → M_INOUTLINE.M_INOUTLINE_ID | NO ACTION |
| [M_RMALINE](M_RMALINE) | M_RMALINE.M_INOUTLINE_ID → M_INOUTLINE.M_INOUTLINE_ID | NO ACTION |
| [M_TRANSACTION](M_TRANSACTION) | M_TRANSACTION.M_INOUTLINE_ID → M_INOUTLINE.M_INOUTLINE_ID | NO ACTION |
| [M_TRANSACTIONALLOCATION](M_TRANSACTIONALLOCATION) | M_TRANSACTIONALLOCATION.OUT_M_INOUTLINE_ID → M_INOUTLINE.M_INOUTLINE_ID | NO ACTION |
| `T_TRANSACTION` | T_TRANSACTION.M_INOUTLINE_ID → M_INOUTLINE.M_INOUTLINE_ID | CASCADE |

```mermaid
erDiagram
  AD_ORG ||--o{ M_INOUTLINE : ""
  C_ACTIVITY ||--o{ M_INOUTLINE : ""
  C_CAMPAIGN ||--o{ M_INOUTLINE : ""
  C_CHARGE ||--o{ M_INOUTLINE : ""
  C_ELEMENTVALUE ||--o{ M_INOUTLINE : ""
  C_ORDERLINE ||--o{ M_INOUTLINE : ""
  C_PROJECT ||--o{ M_INOUTLINE : ""
  C_PROJECTPHASE ||--o{ M_INOUTLINE : ""
  C_PROJECTTASK ||--o{ M_INOUTLINE : ""
  C_UOM ||--o{ M_INOUTLINE : ""
  M_ATTRIBUTESETINSTANCE ||--o{ M_INOUTLINE : ""
  M_INOUT ||--o{ M_INOUTLINE : ""
  M_INOUTLINE ||--o{ A_ASSET : ""
  M_INOUTLINE ||--o{ A_ASSET_ADDITION : ""
  M_INOUTLINE ||--o{ A_ASSET_DELIVERY : ""
  M_INOUTLINE ||--o{ C_INVOICELINE : ""
  M_INOUTLINE ||--o{ C_LANDEDCOST : ""
  M_INOUTLINE ||--o{ C_LANDEDCOSTALLOCATION : ""
  M_INOUTLINE ||--o{ C_PROJECTISSUE : ""
  M_INOUTLINE ||--o{ M_COSTDETAIL : ""
  M_INOUTLINE ||--o{ M_INOUTLINE : ""
  M_INOUTLINE ||--o{ M_INOUTLINECONFIRM : ""
  M_INOUTLINE ||--o{ M_INOUTLINEMA : ""
  M_INOUTLINE ||--o{ M_MATCHINV : ""
  M_INOUTLINE ||--o{ M_MATCHPO : ""
  M_INOUTLINE ||--o{ M_PACKAGELINE : ""
  M_INOUTLINE ||--o{ M_PRODUCTION : ""
  M_INOUTLINE ||--o{ M_RMALINE : ""
  M_LOCATOR ||--o{ M_INOUTLINE : ""
  M_PRODUCT ||--o{ M_INOUTLINE : ""
  M_RMALINE ||--o{ M_INOUTLINE : ""
```

3 more neighbour(s) not drawn.

## Write behaviour

- updates: **raw_sql_skips_updated**
- deletes: **deleted_by_users, deleted_by_cascade**
- change log: **recorded**
- evidence: 5 citation(s)

## Read by

| kind | name |
|---|---|
| View | `C_INVOICE_CANDIDATE_V` |
| View | `C_INVOICE_CREATEFROM_V` |
| View | `M_INOUTLINEMA_RETURNED` |
| View | `M_INOUTLINEMA_V` |
| View | `M_INOUTLINEMA_VT` |
| View | `M_INOUT_CANDIDATE_V` |
| View | `M_INOUT_CREATEFROM_V` |
| View | `M_INOUT_LINECONFIRM_V` |
| View | `M_INOUT_LINECONFIRM_VT` |
| View | `M_INOUT_LINE_V` |
| View | `M_INOUT_LINE_VT` |
| View | `M_PACKAGELINES_AVAIL_V` |
| View | `M_RMA_CREATEFROM_V` |
| View | `M_TRANSACTION_V` |
| View | `RV_INOUTDETAILS` |
| View | `RV_INOUTLINECONFIRM` |
| View | `RV_TRANSACTION` |
| View | `X_PACKAGELINEWEIGHT` |
| View | `c_invoice_candidate_v` |
| View | `c_invoice_createfrom_v` |
| View | `m_inout_candidate_v` |
| View | `m_inout_createfrom_v` |
| View | `m_inout_line_v` |
| View | `m_inout_line_vt` |
| View | `m_inout_lineconfirm_v` |
| View | `m_inout_lineconfirm_vt` |
| View | `m_inoutlinema_returned` |
| View | `m_inoutlinema_v` |
| View | `m_inoutlinema_vt` |
| View | `m_packagelines_avail_v` |
| View | `m_rma_createfrom_v` |
| View | `m_transaction_v` |
| View | `rv_inoutdetails` |
| View | `rv_inoutlineconfirm` |
| View | `rv_transaction` |
| View | `x_packagelineweight` |

## Schema history

60 change(s); the latest:

| applied | release | operation | column | tickets |
|---|---|---|---|---|
| 2024-05-14T13:59 | iD13 | `add_constraint` |  | IDEMPIERE-5598 |
| 2024-05-14T13:59 | iD13 | `add_constraint` |  | IDEMPIERE-5598 |
| 2024-05-14T13:59 | iD13 | `add_column` | C_CostCenter_ID | IDEMPIERE-5598 |
| 2024-05-14T13:59 | iD13 | `add_column` | C_Department_ID | IDEMPIERE-5598 |
| 2024-05-14T13:59 | iD13 | `add_constraint` |  | IDEMPIERE-5598 |
| 2024-05-14T13:59 | iD13 | `add_column` | C_Department_ID | IDEMPIERE-5598 |
| 2024-05-14T13:59 | iD13 | `add_column` | C_CostCenter_ID | IDEMPIERE-5598 |
| 2024-05-14T13:59 | iD13 | `add_constraint` |  | IDEMPIERE-5598 |
| 2023-04-09T15:47 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2023-04-09T15:47 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |

## Open conflicts

| type | attribute | explanation |
|---|---|---|
| `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| `model_column_missing` | `columns.C_Department_ID` | unexplained |
| `mandatory_but_nullable` | `columns.M_AttributeSetInstance_ID.nullable` | unexplained |

## Notes

_Business notes about this table._
