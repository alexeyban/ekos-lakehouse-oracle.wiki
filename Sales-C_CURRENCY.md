<!-- ekos-docs:managed -->
# C_CURRENCY

Area [C](Sales-Area-C) · class **business** (proposed) · read from database `idempiere-db` (owner `ADEMPIERE`) · 175 row(s) when profiled

Application model: `org.compiere.model.X_C_Currency`, access level 6 - System - Client.

## Columns

| column | type | key | not null | business name | references (code) | nulls | distinct |
|---|---|---|---|---|---|---|---|
| `C_CURRENCY_ID` | NUMBER(10,0) | PK | yes | Currency |  | 0 | 175 |
| `AD_CLIENT_ID` | NUMBER(10,0) |  | yes | Tenant |  | 0 | 1 |
| `AD_ORG_ID` | NUMBER(10,0) |  | yes | Organization |  | 0 | 1 |
| `ISACTIVE` | CHAR(1) |  | yes | Active |  | 0 | 2 |
| `CREATED` | DATE |  | yes | Created |  | 0 | 43 |
| `CREATEDBY` | NUMBER(10,0) |  | yes | Created By |  | 0 | 2 |
| `UPDATED` | DATE |  | yes | Updated |  | 0 | 7 |
| `UPDATEDBY` | NUMBER(10,0) |  | yes | Updated By |  | 0 | 2 |
| `ISO_CODE` | CHAR(3) |  | yes | ISO Currency Code |  | 0 | 175 |
| `CURSYMBOL` | VARCHAR2(10 CHAR) |  |  | Symbol |  | 28 | 125 |
| `DESCRIPTION` | VARCHAR2(255 CHAR) |  | yes | Description |  | 0 | 174 |
| `STDPRECISION` | NUMBER(10,0) |  | yes | Standard Precision |  | 0 | 3 |
| `COSTINGPRECISION` | NUMBER(10,0) |  | yes | Costing Precision |  | 0 | 4 |
| `ISEURO` | CHAR(1) |  | yes | The Euro Currency |  | 0 | 2 |
| `ISEMUMEMBER` | CHAR(1) |  | yes | EMU Member |  | 0 | 2 |
| `EMUENTRYDATE` | DATE |  |  | EMU Entry Date |  | 165 | 1 |
| `EMURATE` | NUMBER |  |  | EMU Rate |  | 0 | 11 |
| `ROUNDOFFFACTOR` | NUMBER |  |  | Round Off Factor |  | 175 | 0 |
| `C_CURRENCY_UU` | VARCHAR2(36 CHAR) |  |  | C_Currency_UU |  | 0 | 175 |

*references (code)* is the table the application model's code says a column points to; *Foreign keys* below are the constraints the database declares. Counts come from the profile; no value is ever shown.

## Check constraints

| name | expression |
|---|---|
| `SYS_C0020040` | `IsEuro in ('Y','N')` |
| `SYS_C0020041` | `IsEMUMember in ('Y','N')` |
| `SYS_C0020043` | `IsActive in ('Y','N')` |

## Foreign keys

**References**

| table | columns | on delete |
|---|---|---|
| [AD_CLIENT](Sales-AD_CLIENT) | C_CURRENCY.AD_CLIENT_ID → AD_CLIENT.AD_CLIENT_ID | NO ACTION |
| [AD_ORG](Sales-AD_ORG) | C_CURRENCY.AD_ORG_ID → AD_ORG.AD_ORG_ID | NO ACTION |

**Referenced by**

| table | columns | on delete |
|---|---|---|
| `AD_REGISTRATION` | AD_REGISTRATION.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `AD_ROLE` | AD_ROLE.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `A_ASSET_ADDITION` | A_ASSET_ADDITION.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `A_ASSET_REVAL_ENTRY` | A_ASSET_REVAL_ENTRY.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `A_DEPRECIATION_ENTRY` | A_DEPRECIATION_ENTRY.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `C_ACCTSCHEMA` | C_ACCTSCHEMA.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| [C_ALLOCATIONHDR](Sales-C_ALLOCATIONHDR) | C_ALLOCATIONHDR.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `C_BANKACCOUNT` | C_BANKACCOUNT.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `C_BANKACCOUNT_PROCESSOR` | C_BANKACCOUNT_PROCESSOR.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `C_BANKSTATEMENTLINE` | C_BANKSTATEMENTLINE.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `C_BANKTRANSFER` | C_BANKTRANSFER.FROM_C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `C_CASHBOOK` | C_CASHBOOK.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `C_CASHLINE` | C_CASHLINE.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `C_COMMISSION` | C_COMMISSION.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `C_COMMISSIONDETAIL` | C_COMMISSIONDETAIL.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `C_CONVERSION_RATE` | C_CONVERSION_RATE.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| [C_COUNTRY](Sales-C_COUNTRY) | C_COUNTRY.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `C_CURRENCY_ACCT` | C_CURRENCY_ACCT.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | CASCADE |
| `C_CURRENCY_TRL` | C_CURRENCY_TRL.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | CASCADE |
| `C_CYCLE` | C_CYCLE.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `C_DEPOSITBATCH` | C_DEPOSITBATCH.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `C_DUNNINGRUNENTRY` | C_DUNNINGRUNENTRY.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `C_ELEMENTVALUE` | C_ELEMENTVALUE.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| [C_INVOICE](Sales-C_INVOICE) | C_INVOICE.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `C_INVOICEBATCH` | C_INVOICEBATCH.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `C_OPPORTUNITY` | C_OPPORTUNITY.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| [C_ORDER](Sales-C_ORDER) | C_ORDER.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| [C_ORDERLINE](Sales-C_ORDERLINE) | C_ORDERLINE.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| [C_PAYMENT](Sales-C_PAYMENT) | C_PAYMENT.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `C_PAYMENTPROCESSOR` | C_PAYMENTPROCESSOR.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `C_PAYMENTTRANSACTION` | C_PAYMENTTRANSACTION.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `C_PROJECT` | C_PROJECT.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `C_REVENUERECOGNITION_PLAN` | C_REVENUERECOGNITION_PLAN.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `C_RFQ` | C_RFQ.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `C_RFQRESPONSE` | C_RFQRESPONSE.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `C_TAXDECLARATIONLINE` | C_TAXDECLARATIONLINE.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `FACT_ACCT` | FACT_ACCT.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `GL_JOURNAL` | GL_JOURNAL.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `GL_JOURNALBATCH` | GL_JOURNALBATCH.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `GL_JOURNALLINE` | GL_JOURNALLINE.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `I_BANKSTATEMENT` | I_BANKSTATEMENT.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | SET NULL |
| `I_CONVERSION_RATE` | I_CONVERSION_RATE.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | SET NULL |
| `I_FAJOURNAL` | I_FAJOURNAL.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `I_FIXEDASSET` | I_FIXEDASSET.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `I_GLJOURNAL` | I_GLJOURNAL.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | SET NULL |
| `I_INVOICE` | I_INVOICE.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | SET NULL |
| `I_ORDER` | I_ORDER.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | SET NULL |
| `I_PAYMENT` | I_PAYMENT.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `I_PRICELIST` | I_PRICELIST.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `I_PRODUCT` | I_PRODUCT.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | SET NULL |
| `M_BP_PRICE` | M_BP_PRICE.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `M_FREIGHT` | M_FREIGHT.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `M_INVENTORY` | M_INVENTORY.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `M_PACKAGE` | M_PACKAGE.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| [M_PRICELIST](Sales-M_PRICELIST) | M_PRICELIST.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `M_PRODUCT_PO` | M_PRODUCT_PO.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `M_RMA` | M_RMA.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `M_SHIPPINGTRANSACTION` | M_SHIPPINGTRANSACTION.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `PA_REPORTCOLUMN` | PA_REPORTCOLUMN.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `S_TIMEEXPENSELINE` | S_TIMEEXPENSELINE.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | NO ACTION |
| `T_AGING` | T_AGING.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | CASCADE |
| `T_INVENTORYVALUE` | T_INVENTORYVALUE.C_CURRENCY_ID → C_CURRENCY.C_CURRENCY_ID | CASCADE |

```mermaid
erDiagram
  AD_CLIENT ||--o{ C_CURRENCY : ""
  AD_ORG ||--o{ C_CURRENCY : ""
  C_CURRENCY ||--o{ AD_REGISTRATION : ""
  C_CURRENCY ||--o{ AD_ROLE : ""
  C_CURRENCY ||--o{ A_ASSET_ADDITION : ""
  C_CURRENCY ||--o{ A_ASSET_REVAL_ENTRY : ""
  C_CURRENCY ||--o{ A_DEPRECIATION_ENTRY : ""
  C_CURRENCY ||--o{ C_ACCTSCHEMA : ""
  C_CURRENCY ||--o{ C_ALLOCATIONHDR : ""
  C_CURRENCY ||--o{ C_BANKACCOUNT : ""
  C_CURRENCY ||--o{ C_BANKACCOUNT_PROCESSOR : ""
  C_CURRENCY ||--o{ C_BANKSTATEMENTLINE : ""
  C_CURRENCY ||--o{ C_BANKTRANSFER : ""
  C_CURRENCY ||--o{ C_CASHBOOK : ""
  C_CURRENCY ||--o{ C_CASHLINE : ""
  C_CURRENCY ||--o{ C_COMMISSION : ""
  C_CURRENCY ||--o{ C_COMMISSIONDETAIL : ""
  C_CURRENCY ||--o{ C_CONVERSION_RATE : ""
  C_CURRENCY ||--o{ C_COUNTRY : ""
  C_CURRENCY ||--o{ C_CURRENCY_ACCT : ""
  C_CURRENCY ||--o{ C_CURRENCY_TRL : ""
  C_CURRENCY ||--o{ C_CYCLE : ""
  C_CURRENCY ||--o{ C_DEPOSITBATCH : ""
  C_CURRENCY ||--o{ C_DUNNINGRUNENTRY : ""
  C_CURRENCY ||--o{ C_ELEMENTVALUE : ""
  C_CURRENCY ||--o{ C_INVOICE : ""
  C_CURRENCY ||--o{ C_INVOICEBATCH : ""
  C_CURRENCY ||--o{ C_OPPORTUNITY : ""
  C_CURRENCY ||--o{ C_ORDER : ""
```

35 more neighbour(s) not drawn.

## Write behaviour

- updates: **po_only**
- deletes: **soft_delete_only**
- change log: **recorded**
- evidence: 1 citation(s)

## Read by

| kind | name |
|---|---|
| Procedure | [InvoiceopenToDate](Sales-InvoiceopenToDate()) |
| Procedure | [InvoicepaidToDate](Sales-InvoicepaidToDate()) |
| Procedure | [M_PRICELIST_CREATE](Sales-M_PriceList_Create()) |
| Procedure | [M_PriceList_Create](Sales-M_PriceList_Create()) |
| Procedure | [currencyRate](Sales-currencyRate()) |
| Procedure | [currencyRound](Sales-currencyRound()) |
| Procedure | [invoiceOpen](Sales-invoiceOpen()) |
| Procedure | [invoicePaid](Sales-invoicePaid()) |
| Procedure | [invoiceopen](Sales-invoiceOpen()) |
| Procedure | [paymentAllocated](Sales-paymentAllocated()) |
| Procedure | [paymentAvailable](Sales-paymentAvailable()) |
| Procedure | [paymentTermDiscount](Sales-paymentTermDiscount()) |
| Procedure | [paymenttermDiscount](Sales-paymentTermDiscount()) |
| View | `C_INVOICE_HEADER_V` |
| View | `C_ORDER_HEADER_V` |
| View | `C_RFQRESPONSE_V` |
| View | `C_RFQRESPONSE_VT` |
| View | `RV_FACT_ADAXA` |
| View | `c_invoice_header_v` |
| View | `c_order_header_v` |
| View | `c_rfqresponse_v` |
| View | `c_rfqresponse_vt` |
| View | `rv_fact_adaxa` |

## Schema history

17 change(s); the latest:

| applied | release | operation | column | tickets |
|---|---|---|---|---|
| 2023-04-09T15:47 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2023-04-09T15:47 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2020-08-04T01:00 | i7.1z | `add_column` | tmp_col_2_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `modify_column` | CURSYMBOL | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `drop_column` | tmp_col_2_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `modify_column` | DESCRIPTION | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `modify_column` | C_CURRENCY_UU | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `drop_column` | tmp_col_1_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `modify_column` | DESCRIPTION | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `add_column` | tmp_col_1_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `add_column` | tmp_col_3_tmp | IDEMPIERE-3862 |

## Notes

_Business notes about this table._
