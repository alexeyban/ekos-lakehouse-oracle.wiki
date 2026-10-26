<!-- ekos-docs:managed -->
# C_UOM

Area [C](Area-C) · class **business** (proposed) · read from database `idempiere-db` (owner `ADEMPIERE`) · 15 row(s) when profiled

Application model: `org.compiere.model.X_C_UOM`, access level 6 - System - Client.

## Columns

| column | type | key | not null | business name | references (code) | nulls | distinct |
|---|---|---|---|---|---|---|---|
| `C_UOM_ID` | NUMBER(10,0) | PK | yes | UOM |  | 0 | 15 |
| `AD_CLIENT_ID` | NUMBER(10,0) |  | yes | Tenant |  | 0 | 2 |
| `AD_ORG_ID` | NUMBER(10,0) |  | yes | Organization |  | 0 | 1 |
| `ISACTIVE` | CHAR(1) |  | yes | Active |  | 0 | 1 |
| `CREATED` | DATE |  | yes | Created |  | 0 | 15 |
| `UPDATED` | DATE |  | yes | Updated |  | 0 | 15 |
| `CREATEDBY` | NUMBER(10,0) |  | yes | Created By |  | 0 | 2 |
| `UPDATEDBY` | NUMBER(10,0) |  | yes | Updated By |  | 0 | 1 |
| `X12DE355` | VARCHAR2(4 CHAR) |  | yes | UOM Code |  | 0 | 15 |
| `UOMSYMBOL` | VARCHAR2(10 CHAR) |  |  | Symbol |  | 0 | 14 |
| `NAME` | VARCHAR2(60 CHAR) |  | yes | Name |  | 0 | 15 |
| `DESCRIPTION` | VARCHAR2(255 CHAR) |  |  | Description |  | 11 | 4 |
| `STDPRECISION` | NUMBER(10,0) |  | yes | Standard Precision |  | 0 | 4 |
| `COSTINGPRECISION` | NUMBER(10,0) |  | yes | Costing Precision |  | 0 | 4 |
| `ISDEFAULT` | CHAR(1) |  | yes | Default |  | 0 | 2 |
| `UOMTYPE` | VARCHAR2(2 CHAR) |  |  | UOM Type |  | 9 | 4 |
| `C_UOM_UU` | VARCHAR2(36 CHAR) |  |  | C_UOM_UU |  | 0 | 15 |
| `UNCEFACT` | VARCHAR2(10 CHAR) |  |  | UN/CEFACT Code |  | 1 | 14 |

*references (code)* is the table the application model's code says a column points to; *Foreign keys* below are the constraints the database declares. Counts come from the profile; no value is ever shown.

## Check constraints

| name | expression |
|---|---|
| `SYS_C0021180` | `IsActive in ('Y','N')` |

## Foreign keys

**References**

| table | columns | on delete |
|---|---|---|
| [AD_CLIENT](AD_CLIENT) | C_UOM.AD_CLIENT_ID → AD_CLIENT.AD_CLIENT_ID | NO ACTION |
| [AD_ORG](AD_ORG) | C_UOM.AD_ORG_ID → AD_ORG.AD_ORG_ID | NO ACTION |

**Referenced by**

| table | columns | on delete |
|---|---|---|
| [AD_CLIENTINFO](AD_CLIENTINFO) | AD_CLIENTINFO.C_UOM_LENGTH_ID → C_UOM.C_UOM_ID | NO ACTION |
| [C_INVOICELINE](C_INVOICELINE) | C_INVOICELINE.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| [C_ORDERLINE](C_ORDERLINE) | C_ORDERLINE.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| [C_RFQLINEQTY](C_RFQLINEQTY) | C_RFQLINEQTY.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| [C_UOM_CONVERSION](C_UOM_CONVERSION) | C_UOM_CONVERSION.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| [C_UOM_TRL](C_UOM_TRL) | C_UOM_TRL.C_UOM_ID → C_UOM.C_UOM_ID | CASCADE |
| [DD_ORDERLINE](DD_ORDERLINE) | DD_ORDERLINE.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| [FACT_ACCT](FACT_ACCT) | FACT_ACCT.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| [GL_JOURNALLINE](GL_JOURNALLINE) | GL_JOURNALLINE.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| `I_FAJOURNAL` | I_FAJOURNAL.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| `I_FIXEDASSET` | I_FIXEDASSET.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| `I_GLJOURNAL` | I_GLJOURNAL.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| `I_ORDER` | I_ORDER.C_UOM_ID → C_UOM.C_UOM_ID | SET NULL |
| `I_PRICELIST` | I_PRICELIST.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| `I_PRODUCT` | I_PRODUCT.C_UOM_ID → C_UOM.C_UOM_ID | SET NULL |
| [M_INOUTLINE](M_INOUTLINE) | M_INOUTLINE.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| [M_PACKAGE](M_PACKAGE) | M_PACKAGE.C_UOM_LENGTH_ID → C_UOM.C_UOM_ID | NO ACTION |
| [M_PACKAGEMPS](M_PACKAGEMPS) | M_PACKAGEMPS.C_UOM_LENGTH_ID → C_UOM.C_UOM_ID | NO ACTION |
| [M_PRODUCT](M_PRODUCT) | M_PRODUCT.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| [M_PRODUCT_PO](M_PRODUCT_PO) | M_PRODUCT_PO.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| [M_REQUISITIONLINE](M_REQUISITIONLINE) | M_REQUISITIONLINE.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| [M_SHIPPINGTRANSACTION](M_SHIPPINGTRANSACTION) | M_SHIPPINGTRANSACTION.C_UOM_LENGTH_ID → C_UOM.C_UOM_ID | NO ACTION |
| [M_SHIPPINGTRANSACTIONLINE](M_SHIPPINGTRANSACTIONLINE) | M_SHIPPINGTRANSACTIONLINE.C_UOM_LENGTH_ID → C_UOM.C_UOM_ID | NO ACTION |
| [PP_COST_COLLECTOR](PP_COST_COLLECTOR) | PP_COST_COLLECTOR.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| [PP_ORDER](PP_ORDER) | PP_ORDER.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| [PP_ORDER_BOM](PP_ORDER_BOM) | PP_ORDER_BOM.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| [PP_ORDER_BOMLINE](PP_ORDER_BOMLINE) | PP_ORDER_BOMLINE.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| [PP_PRODUCT_BOM](PP_PRODUCT_BOM) | PP_PRODUCT_BOM.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| [PP_PRODUCT_BOMLINE](PP_PRODUCT_BOMLINE) | PP_PRODUCT_BOMLINE.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| [S_EXPENSETYPE](S_EXPENSETYPE) | S_EXPENSETYPE.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| [S_RESOURCETYPE](S_RESOURCETYPE) | S_RESOURCETYPE.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| [S_TIMEEXPENSELINE](S_TIMEEXPENSELINE) | S_TIMEEXPENSELINE.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |
| [S_TRAINING](S_TRAINING) | S_TRAINING.C_UOM_ID → C_UOM.C_UOM_ID | NO ACTION |

```mermaid
erDiagram
  AD_CLIENT ||--o{ C_UOM : ""
  AD_ORG ||--o{ C_UOM : ""
  C_UOM ||--o{ AD_CLIENTINFO : ""
  C_UOM ||--o{ C_INVOICELINE : ""
  C_UOM ||--o{ C_ORDERLINE : ""
  C_UOM ||--o{ C_RFQLINEQTY : ""
  C_UOM ||--o{ C_UOM_CONVERSION : ""
  C_UOM ||--o{ C_UOM_TRL : ""
  C_UOM ||--o{ DD_ORDERLINE : ""
  C_UOM ||--o{ FACT_ACCT : ""
  C_UOM ||--o{ GL_JOURNALLINE : ""
  C_UOM ||--o{ I_FAJOURNAL : ""
  C_UOM ||--o{ I_FIXEDASSET : ""
  C_UOM ||--o{ I_GLJOURNAL : ""
  C_UOM ||--o{ I_ORDER : ""
  C_UOM ||--o{ I_PRICELIST : ""
  C_UOM ||--o{ I_PRODUCT : ""
  C_UOM ||--o{ M_INOUTLINE : ""
  C_UOM ||--o{ M_PACKAGE : ""
  C_UOM ||--o{ M_PACKAGEMPS : ""
  C_UOM ||--o{ M_PRODUCT : ""
  C_UOM ||--o{ M_PRODUCT_PO : ""
  C_UOM ||--o{ M_REQUISITIONLINE : ""
  C_UOM ||--o{ M_SHIPPINGTRANSACTION : ""
  C_UOM ||--o{ M_SHIPPINGTRANSACTIONLINE : ""
  C_UOM ||--o{ PP_COST_COLLECTOR : ""
  C_UOM ||--o{ PP_ORDER : ""
  C_UOM ||--o{ PP_ORDER_BOM : ""
  C_UOM ||--o{ PP_ORDER_BOMLINE : ""
```

6 more neighbour(s) not drawn.

## Write behaviour

- updates: **po_only**
- deletes: **deleted_by_users**
- change log: **recorded**
- evidence: 1 citation(s)

## Read by

| kind | name |
|---|---|
| Procedure | [BOMQTYONHAND](BOMQTYONHAND()) |
| Procedure | [BOMQTYONHANDFORRESERVATION](BOMQTYONHANDFORRESERVATION()) |
| Procedure | [BOMQTYORDERED](BOMQTYORDERED()) |
| Procedure | [BOMQTYRESERVED](BOMQTYRESERVED()) |
| Procedure | [BOMQtyOnHand](BOMQTYONHAND()) |
| Procedure | [BOMQtyOnHandForReservation](BOMQTYONHANDFORRESERVATION()) |
| Procedure | [Bomqtyonhand](BOMQTYONHAND()) |
| Procedure | [BomqtyonhandASI](BomqtyonhandASI()) |
| Procedure | [Bomqtyordered](BOMQTYORDERED()) |
| Procedure | [BomqtyorderedASI](BomqtyorderedASI()) |
| Procedure | [Bomqtyreserved](BOMQTYRESERVED()) |
| Procedure | [BomqtyreservedASI](BomqtyreservedASI()) |
| Procedure | [bomqtyonhand](BOMQTYONHAND()) |
| Procedure | [bomqtyordered](BOMQTYORDERED()) |
| Procedure | [bomqtyreserved](BOMQTYRESERVED()) |
| Procedure | [prodqtyordered](prodqtyordered()) |
| Procedure | [prodqtyreserved](prodqtyreserved()) |
| View | `C_INVOICE_CREATEFROM_V` |
| View | `C_INVOICE_LINETAX_V` |
| View | `C_INVOICE_LINETAX_VT` |
| View | `C_ORDER_LINETAX_V` |
| View | `C_ORDER_LINETAX_VT` |
| View | `C_RFQRESPONSELINEQTY_V` |
| View | `C_RFQRESPONSELINEQTY_VT` |
| View | `C_RFQRESPONSELINE_V` |
| View | `C_RFQRESPONSELINE_VT` |
| View | `M_INOUT_CREATEFROM_V` |
| View | `M_INOUT_LINECONFIRM_V` |
| View | `M_INOUT_LINE_V` |
| View | `M_INOUT_LINE_VT` |
| View | `M_PACKAGELINES_AVAIL_V` |
| View | `RV_FACT_ADAXA` |
| View | `RV_PP_ORDER_RECEIPT_ISSUE` |
| View | `RV_WAREHOUSEPRICE` |
| View | `c_invoice_createfrom_v` |
| View | `c_invoice_linetax_v` |
| View | `c_invoice_linetax_vt` |
| View | `c_order_linetax_v` |
| View | `c_order_linetax_vt` |
| View | `c_rfqresponseline_v` |
| View | `c_rfqresponseline_vt` |
| View | `c_rfqresponselineqty_v` |
| View | `c_rfqresponselineqty_vt` |
| View | `m_inout_createfrom_v` |
| View | `m_inout_line_v` |
| View | `m_inout_line_vt` |
| View | `m_inout_lineconfirm_v` |
| View | `m_packagelines_avail_v` |
| View | `rv_fact_adaxa` |
| View | `rv_pp_order_receipt_issue` |
| View | `rv_warehouseprice` |

## Schema history

31 change(s); the latest:

| applied | release | operation | column | tickets |
|---|---|---|---|---|
| 2024-03-19T14:08 | iD11 | `add_column` | UNCEFACT | IDEMPIERE-6068 |
| 2024-03-19T14:08 | iD11 | `add_column` | UNCEFACT | IDEMPIERE-6068 |
| 2023-04-09T15:47 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2023-04-09T15:47 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2020-08-04T01:00 | i7.1z | `drop_column` | tmp_col_4_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `drop_column` | tmp_col_6_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `modify_column` | X12DE355 | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `add_column` | tmp_col_2_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `add_column` | tmp_col_6_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `modify_column` | C_UOM_UU | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `modify_column` | NAME | IDEMPIERE-3862 |

## Notes

_Business notes about this table._
