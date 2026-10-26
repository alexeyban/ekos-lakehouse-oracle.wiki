<!-- ekos-docs:managed -->
# AD_PRINTFORMAT

Area [AD](Area-AD) · class **config** (proposed) · read from database `idempiere-db` (owner `ADEMPIERE`) · 92 row(s) when profiled

Application model: `org.compiere.model.X_AD_PrintFormat`, access level 7 - System - Client - Org.

## Columns

| column | type | key | not null | business name | references (code) | nulls | distinct |
|---|---|---|---|---|---|---|---|
| `AD_PRINTFORMAT_ID` | NUMBER(10,0) | PK | yes | Print Format |  | 0 | 92 |
| `AD_CLIENT_ID` | NUMBER(10,0) |  | yes | Tenant |  | 0 | 2 |
| `AD_ORG_ID` | NUMBER(10,0) |  | yes | Organization |  | 0 | 1 |
| `ISACTIVE` | CHAR(1) |  | yes | Active |  | 0 | 2 |
| `CREATED` | DATE |  | yes | Created |  | 0 | 83 |
| `CREATEDBY` | NUMBER(10,0) |  | yes | Created By |  | 0 | 2 |
| `UPDATED` | DATE |  | yes | Updated |  | 0 | 73 |
| `UPDATEDBY` | NUMBER(10,0) |  | yes | Updated By |  | 0 | 2 |
| `NAME` | VARCHAR2(60 CHAR) |  | yes | Name |  | 0 | 92 |
| `DESCRIPTION` | VARCHAR2(255 CHAR) |  |  | Description |  | 51 | 25 |
| `ISTABLEBASED` | CHAR(1) |  | yes | Table Based |  | 0 | 2 |
| `ISFORM` | CHAR(1) |  | yes | Form |  | 0 | 2 |
| `AD_TABLE_ID` | NUMBER(10,0) |  | yes | Table | [AD_TABLE](AD_TABLE) | 0 | 63 |
| `AD_PRINTPAPER_ID` | NUMBER(10,0) |  | yes | Print Paper | [AD_PRINTPAPER](AD_PRINTPAPER) | 0 | 3 |
| `AD_PRINTCOLOR_ID` | NUMBER(10,0) |  | yes | Print Color | [AD_PRINTCOLOR](AD_PRINTCOLOR) | 0 | 1 |
| `AD_PRINTFONT_ID` | NUMBER(10,0) |  | yes | Print Font | [AD_PRINTFONT](AD_PRINTFONT) | 0 | 5 |
| `ISSTANDARDHEADERFOOTER` | CHAR(1) |  | yes | Standard Header/Footer |  | 0 | 2 |
| `HEADERMARGIN` | NUMBER(10,0) |  | yes | Header Margin |  | 0 | 4 |
| `FOOTERMARGIN` | NUMBER(10,0) |  | yes | Footer Margin |  | 0 | 1 |
| `CREATECOPY` | CHAR(1) |  |  | Create Copy |  | 61 | 1 |
| `AD_REPORTVIEW_ID` | NUMBER(10,0) |  |  | Report View | [AD_REPORTVIEW](AD_REPORTVIEW) | 49 | 33 |
| `AD_PRINTTABLEFORMAT_ID` | NUMBER(10,0) |  |  | Print Table Format | [AD_PRINTTABLEFORMAT](AD_PRINTTABLEFORMAT) | 45 | 2 |
| `PRINTERNAME` | VARCHAR2(40 CHAR) |  |  | Printer Name |  | 92 | 0 |
| `ISDEFAULT` | CHAR(1) |  | yes | Default |  | 0 | 2 |
| `JASPERPROCESS_ID` | NUMBER(10,0) |  |  | Jasper Process | [AD_PROCESS](AD_PROCESS) | 92 | 0 |
| `CLASSNAME` | VARCHAR2(240 CHAR) |  |  |  |  | 92 | 0 |
| `ARGS` | VARCHAR2(510 CHAR) |  |  |  |  | 92 | 0 |
| `AD_PRINTFORMAT_UU` | VARCHAR2(36 CHAR) |  |  | AD_PrintFormat_UU |  | 0 | 92 |
| `AD_WINDOW_ID` | NUMBER(10,0) |  |  | Window | [AD_WINDOW](AD_WINDOW) | 92 | 0 |
| `ISBREAKPAGEPERRECORD` | CHAR(1) |  | yes | Page break per record |  | 0 | 2 |
| `AD_PRINTHEADERFOOTER_ID` | NUMBER(10,0) |  |  | Print Header/Footer | [AD_PRINTHEADERFOOTER](AD_PRINTHEADERFOOTER) | 92 | 0 |
| `FILENAMEPATTERN` | VARCHAR2(255 CHAR) |  |  | File Name Pattern |  | 92 | 0 |

*references (code)* is the table the application model's code says a column points to; *Foreign keys* below are the constraints the database declares. Counts come from the profile; no value is ever shown.

## Check constraints

| name | expression |
|---|---|
| `SYS_C0021108` | `IsTableBased in ('Y','N')` |
| `SYS_C0021109` | `IsStandardHeaderFooter in ('Y','N')` |
| `SYS_C0021111` | `IsForm in ('Y','N')` |
| `SYS_C0021113` | `IsActive in ('Y','N')` |
| `SYS_C0021114` | `IsBreakPagePerRecord IN ('Y','N')` |

## Foreign keys

**References**

| table | columns | on delete |
|---|---|---|
| [AD_PRINTCOLOR](AD_PRINTCOLOR) | AD_PRINTFORMAT.AD_PRINTCOLOR_ID → AD_PRINTCOLOR.AD_PRINTCOLOR_ID | NO ACTION |
| [AD_PRINTFONT](AD_PRINTFONT) | AD_PRINTFORMAT.AD_PRINTFONT_ID → AD_PRINTFONT.AD_PRINTFONT_ID | NO ACTION |
| [AD_PRINTHEADERFOOTER](AD_PRINTHEADERFOOTER) | AD_PRINTFORMAT.AD_PRINTHEADERFOOTER_ID → AD_PRINTHEADERFOOTER.AD_PRINTHEADERFOOTER_ID | NO ACTION |
| [AD_PRINTPAPER](AD_PRINTPAPER) | AD_PRINTFORMAT.AD_PRINTPAPER_ID → AD_PRINTPAPER.AD_PRINTPAPER_ID | NO ACTION |
| [AD_PRINTTABLEFORMAT](AD_PRINTTABLEFORMAT) | AD_PRINTFORMAT.AD_PRINTTABLEFORMAT_ID → AD_PRINTTABLEFORMAT.AD_PRINTTABLEFORMAT_ID | NO ACTION |
| [AD_PROCESS](AD_PROCESS) | AD_PRINTFORMAT.JASPERPROCESS_ID → AD_PROCESS.AD_PROCESS_ID | NO ACTION |
| [AD_REPORTVIEW](AD_REPORTVIEW) | AD_PRINTFORMAT.AD_REPORTVIEW_ID → AD_REPORTVIEW.AD_REPORTVIEW_ID | NO ACTION |
| [AD_TABLE](AD_TABLE) | AD_PRINTFORMAT.AD_TABLE_ID → AD_TABLE.AD_TABLE_ID | NO ACTION |
| [AD_WINDOW](AD_WINDOW) | AD_PRINTFORMAT.AD_WINDOW_ID → AD_WINDOW.AD_WINDOW_ID | NO ACTION |

**Referenced by**

| table | columns | on delete |
|---|---|---|
| [AD_PACKAGE_EXP_DETAIL](AD_PACKAGE_EXP_DETAIL) | AD_PACKAGE_EXP_DETAIL.AD_PRINTFORMAT_ID → AD_PRINTFORMAT.AD_PRINTFORMAT_ID | NO ACTION |
| [AD_PINSTANCE](AD_PINSTANCE) | AD_PINSTANCE.AD_PRINTFORMAT_ID → AD_PRINTFORMAT.AD_PRINTFORMAT_ID | NO ACTION |
| [AD_PRINTFORM](AD_PRINTFORM) | AD_PRINTFORM.INVOICE_PRINTFORMAT_ID → AD_PRINTFORMAT.AD_PRINTFORMAT_ID | NO ACTION |
| [AD_PRINTFORMATITEM](AD_PRINTFORMATITEM) | AD_PRINTFORMATITEM.AD_PRINTFORMATCHILD_ID → AD_PRINTFORMAT.AD_PRINTFORMAT_ID | SET NULL |
| [AD_PRINTFORMAT_TRL](AD_PRINTFORMAT_TRL) | AD_PRINTFORMAT_TRL.AD_PRINTFORMAT_ID → AD_PRINTFORMAT.AD_PRINTFORMAT_ID | NO ACTION |
| [AD_PRINTGRAPH](AD_PRINTGRAPH) | AD_PRINTGRAPH.AD_PRINTFORMAT_ID → AD_PRINTFORMAT.AD_PRINTFORMAT_ID | NO ACTION |
| [AD_PROCESS](AD_PROCESS) | AD_PROCESS.AD_PRINTFORMAT_ID → AD_PRINTFORMAT.AD_PRINTFORMAT_ID | NO ACTION |
| [AD_PROCESS_DRILLRULE](AD_PROCESS_DRILLRULE) | AD_PROCESS_DRILLRULE.AD_PRINTFORMAT_ID → AD_PRINTFORMAT.AD_PRINTFORMAT_ID | NO ACTION |
| [AD_SCHEDULER](AD_SCHEDULER) | AD_SCHEDULER.AD_PRINTFORMAT_ID → AD_PRINTFORMAT.AD_PRINTFORMAT_ID | SET NULL |
| [C_BANKACCOUNTDOC](C_BANKACCOUNTDOC) | C_BANKACCOUNTDOC.CHECK_PRINTFORMAT_ID → AD_PRINTFORMAT.AD_PRINTFORMAT_ID | NO ACTION |
| [C_BPARTNER](C_BPARTNER) | C_BPARTNER.INVOICE_PRINTFORMAT_ID → AD_PRINTFORMAT.AD_PRINTFORMAT_ID | NO ACTION |
| [C_DOCTYPE](C_DOCTYPE) | C_DOCTYPE.AD_PRINTFORMAT_ID → AD_PRINTFORMAT.AD_PRINTFORMAT_ID | NO ACTION |
| [C_DUNNINGLEVEL](C_DUNNINGLEVEL) | C_DUNNINGLEVEL.DUNNING_PRINTFORMAT_ID → AD_PRINTFORMAT.AD_PRINTFORMAT_ID | NO ACTION |
| [C_RFQ_TOPIC](C_RFQ_TOPIC) | C_RFQ_TOPIC.AD_PRINTFORMAT_ID → AD_PRINTFORMAT.AD_PRINTFORMAT_ID | SET NULL |
| [HR_PAYROLL](HR_PAYROLL) | HR_PAYROLL.AD_PRINTFORMAT_ID → AD_PRINTFORMAT.AD_PRINTFORMAT_ID | NO ACTION |
| [HR_PROCESS](HR_PROCESS) | HR_PROCESS.AD_PRINTFORMAT_ID → AD_PRINTFORMAT.AD_PRINTFORMAT_ID | NO ACTION |
| [PA_DASHBOARDCONTENT](PA_DASHBOARDCONTENT) | PA_DASHBOARDCONTENT.AD_PRINTFORMAT_ID → AD_PRINTFORMAT.AD_PRINTFORMAT_ID | NO ACTION |
| [PA_REPORT](PA_REPORT) | PA_REPORT.AD_PRINTFORMAT_ID → AD_PRINTFORMAT.AD_PRINTFORMAT_ID | SET NULL |

```mermaid
erDiagram
  AD_PRINTCOLOR ||--o{ AD_PRINTFORMAT : ""
  AD_PRINTFONT ||--o{ AD_PRINTFORMAT : ""
  AD_PRINTFORMAT ||--o{ AD_PACKAGE_EXP_DETAIL : ""
  AD_PRINTFORMAT ||--o{ AD_PINSTANCE : ""
  AD_PRINTFORMAT ||--o{ AD_PRINTFORM : ""
  AD_PRINTFORMAT ||--o{ AD_PRINTFORMATITEM : ""
  AD_PRINTFORMAT ||--o{ AD_PRINTFORMAT_TRL : ""
  AD_PRINTFORMAT ||--o{ AD_PRINTGRAPH : ""
  AD_PRINTFORMAT ||--o{ AD_PROCESS : ""
  AD_PRINTFORMAT ||--o{ AD_PROCESS_DRILLRULE : ""
  AD_PRINTFORMAT ||--o{ AD_SCHEDULER : ""
  AD_PRINTFORMAT ||--o{ C_BANKACCOUNTDOC : ""
  AD_PRINTFORMAT ||--o{ C_BPARTNER : ""
  AD_PRINTFORMAT ||--o{ C_DOCTYPE : ""
  AD_PRINTFORMAT ||--o{ C_DUNNINGLEVEL : ""
  AD_PRINTFORMAT ||--o{ C_RFQ_TOPIC : ""
  AD_PRINTFORMAT ||--o{ HR_PAYROLL : ""
  AD_PRINTFORMAT ||--o{ HR_PROCESS : ""
  AD_PRINTFORMAT ||--o{ PA_DASHBOARDCONTENT : ""
  AD_PRINTFORMAT ||--o{ PA_REPORT : ""
  AD_PRINTHEADERFOOTER ||--o{ AD_PRINTFORMAT : ""
  AD_PRINTPAPER ||--o{ AD_PRINTFORMAT : ""
  AD_PRINTTABLEFORMAT ||--o{ AD_PRINTFORMAT : ""
  AD_PROCESS ||--o{ AD_PRINTFORMAT : ""
  AD_REPORTVIEW ||--o{ AD_PRINTFORMAT : ""
  AD_TABLE ||--o{ AD_PRINTFORMAT : ""
  AD_WINDOW ||--o{ AD_PRINTFORMAT : ""
```

## Write behaviour

- updates: **raw_sql_skips_updated**
- deletes: **deleted_by_app, deleted_by_users**
- change log: **recorded**
- evidence: 3 citation(s)

## Read by

| kind | name |
|---|---|
| Procedure | [AD_Synchronize](AD_Synchronize()) |
| View | `RV_PRINTFORMATDETAIL` |
| View | `rv_printformatdetail` |

## Schema history

49 change(s); the latest:

| applied | release | operation | column | tickets |
|---|---|---|---|---|
| 2023-04-09T15:47 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2023-04-09T15:47 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2022-03-26T18:37 | iD10 | `modify_column` | Args | IDEMPIERE-4550 |
| 2022-03-26T18:37 | iD10 | `modify_column` | Args | IDEMPIERE-4550 |
| 2022-03-15T16:32 | i9 | `add_column` | FileNamePattern | IDEMPIERE-4753 |
| 2022-03-15T16:32 | i9 | `modify_column` | FileNamePattern | IDEMPIERE-4753 |
| 2022-03-15T16:32 | i9 | `modify_column` | FileNamePattern | IDEMPIERE-4753 |
| 2022-03-15T16:32 | i9 | `add_column` | FileNamePattern | IDEMPIERE-4753 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |

## Notes

_Business notes about this table._
