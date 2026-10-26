<!-- ekos-docs:managed -->
# AD_PINSTANCE

Internal Process Table

Area [AD](Area-AD) · class **config** (proposed) · read from database `idempiere-db` (owner `ADEMPIERE`) · 0 row(s) when profiled

Application model: `org.compiere.model.X_AD_PInstance`, access level 6 - System - Client.

## Columns

| column | type | key | not null | business name | references (code) | nulls | distinct |
|---|---|---|---|---|---|---|---|
| `AD_PINSTANCE_ID` | NUMBER(10,0) | PK | yes | Process Instance |  | 0 | 0 |
| `AD_PROCESS_ID` | NUMBER(10,0) |  | yes | Process | [AD_PROCESS](AD_PROCESS) | 0 | 0 |
| `RECORD_ID` | NUMBER(10,0) |  | yes | Record ID |  | 0 | 0 |
| `ISPROCESSING` | CHAR(1) |  | yes | Processing |  | 0 | 0 |
| `CREATED` | DATE |  | yes | Created |  | 0 | 0 |
| `AD_USER_ID` | NUMBER(10,0) |  |  | User/Contact | [AD_USER](AD_USER) | 0 | 0 |
| `UPDATED` | DATE |  | yes | Updated |  | 0 | 0 |
| `RESULT` | NUMBER(10,0) |  |  | Result |  | 0 | 0 |
| `ERRORMSG` | VARCHAR2(2000 CHAR) |  |  | Error Msg |  | 0 | 0 |
| `AD_CLIENT_ID` | NUMBER(10,0) |  |  | Tenant |  | 0 | 0 |
| `AD_ORG_ID` | NUMBER(10,0) |  |  | Organization |  | 0 | 0 |
| `CREATEDBY` | NUMBER(10,0) |  |  | Created By |  | 0 | 0 |
| `UPDATEDBY` | NUMBER(10,0) |  | yes | Updated By |  | 0 | 0 |
| `ISACTIVE` | CHAR(1) |  |  | Active |  | 0 | 0 |
| `AD_PINSTANCE_UU` | VARCHAR2(36 CHAR) |  |  | AD_PInstance_UU |  | 0 | 0 |
| `ISRUNASJOB` | CHAR(1) |  |  | Run as Job |  | 0 | 0 |
| `NOTIFICATIONTYPE` | VARCHAR2(2 CHAR) |  |  | Notification Type |  | 0 | 0 |
| `NAME` | VARCHAR2(60 CHAR) |  |  | Name |  | 0 | 0 |
| `REPORTTYPE` | VARCHAR2(5 CHAR) |  |  | Report Type |  | 0 | 0 |
| `AD_PRINTFORMAT_ID` | NUMBER(10,0) |  |  | Print Format | [AD_PRINTFORMAT](AD_PRINTFORMAT) | 0 | 0 |
| `ISSUMMARY` | CHAR(1) |  |  | Summary Level |  | 0 | 0 |
| `AD_LANGUAGE_ID` | NUMBER(10,0) |  |  | Language ID | [AD_LANGUAGE](AD_LANGUAGE) | 0 | 0 |
| `AD_SESSION_ID` | NUMBER(10,0) |  |  | Session | [AD_SESSION](AD_SESSION) | 0 | 0 |
| `AD_TABLE_ID` | NUMBER(10,0) |  |  | Table | [AD_TABLE](AD_TABLE) | 0 | 0 |
| `RECORD_UU` | VARCHAR2(36 CHAR) |  |  | Record UUID |  | 0 | 0 |
| `JSONDATA` | CLOB |  |  | JSON Data |  | 0 |  |

*references (code)* is the table the application model's code says a column points to; *Foreign keys* below are the constraints the database declares. Counts come from the profile; no value is ever shown.

## Check constraints

| name | expression |
|---|---|
| `AD_PINSTANCE_JSONDATA_ISJSON` | `JsonData IS JSON` |
| `SYS_C0022159` | `IsProcessing in ('Y','N')` |
| `SYS_C0022160` | `IsSummary IN ('Y','N')` |

## Foreign keys

**References**

| table | columns | on delete |
|---|---|---|
| [AD_LANGUAGE](AD_LANGUAGE) | AD_PINSTANCE.AD_LANGUAGE_ID → AD_LANGUAGE.AD_LANGUAGE_ID | NO ACTION |
| [AD_PRINTFORMAT](AD_PRINTFORMAT) | AD_PINSTANCE.AD_PRINTFORMAT_ID → AD_PRINTFORMAT.AD_PRINTFORMAT_ID | NO ACTION |
| [AD_PROCESS](AD_PROCESS) | AD_PINSTANCE.AD_PROCESS_ID → AD_PROCESS.AD_PROCESS_ID | NO ACTION |
| [AD_SESSION](AD_SESSION) | AD_PINSTANCE.AD_SESSION_ID → AD_SESSION.AD_SESSION_ID | NO ACTION |
| [AD_TABLE](AD_TABLE) | AD_PINSTANCE.AD_TABLE_ID → AD_TABLE.AD_TABLE_ID | NO ACTION |
| [AD_USER](AD_USER) | AD_PINSTANCE.AD_USER_ID → AD_USER.AD_USER_ID | NO ACTION |

**Referenced by**

| table | columns | on delete |
|---|---|---|
| `AD_PINSTANCE_LOG` | AD_PINSTANCE_LOG.AD_PINSTANCE_ID → AD_PINSTANCE.AD_PINSTANCE_ID | CASCADE |
| [AD_PINSTANCE_PARA](AD_PINSTANCE_PARA) | AD_PINSTANCE_PARA.AD_PINSTANCE_ID → AD_PINSTANCE.AD_PINSTANCE_ID | CASCADE |
| [AD_VERIFYMIGRATION](AD_VERIFYMIGRATION) | AD_VERIFYMIGRATION.AD_PINSTANCE_ID → AD_PINSTANCE.AD_PINSTANCE_ID | CASCADE |
| `T_AGING` | T_AGING.AD_PINSTANCE_ID → AD_PINSTANCE.AD_PINSTANCE_ID | CASCADE |
| `T_INVENTORYVALUE` | T_INVENTORYVALUE.AD_PINSTANCE_ID → AD_PINSTANCE.AD_PINSTANCE_ID | CASCADE |
| `T_INVOICEGL` | T_INVOICEGL.AD_PINSTANCE_ID → AD_PINSTANCE.AD_PINSTANCE_ID | CASCADE |
| `T_REPLENISH` | T_REPLENISH.AD_PINSTANCE_ID → AD_PINSTANCE.AD_PINSTANCE_ID | CASCADE |
| [T_REPORT](T_REPORT) | T_REPORT.AD_PINSTANCE_ID → AD_PINSTANCE.AD_PINSTANCE_ID | CASCADE |
| `T_REPORTSTATEMENT` | T_REPORTSTATEMENT.AD_PINSTANCE_ID → AD_PINSTANCE.AD_PINSTANCE_ID | CASCADE |
| `T_SPOOL` | T_SPOOL.AD_PINSTANCE_ID → AD_PINSTANCE.AD_PINSTANCE_ID | CASCADE |
| `T_TRANSACTION` | T_TRANSACTION.AD_PINSTANCE_ID → AD_PINSTANCE.AD_PINSTANCE_ID | CASCADE |
| `T_TRIALBALANCE` | T_TRIALBALANCE.AD_PINSTANCE_ID → AD_PINSTANCE.AD_PINSTANCE_ID | CASCADE |

```mermaid
erDiagram
  AD_LANGUAGE ||--o{ AD_PINSTANCE : ""
  AD_PINSTANCE ||--o{ AD_PINSTANCE_LOG : ""
  AD_PINSTANCE ||--o{ AD_PINSTANCE_PARA : ""
  AD_PINSTANCE ||--o{ AD_VERIFYMIGRATION : ""
  AD_PINSTANCE ||--o{ T_AGING : ""
  AD_PINSTANCE ||--o{ T_INVENTORYVALUE : ""
  AD_PINSTANCE ||--o{ T_INVOICEGL : ""
  AD_PINSTANCE ||--o{ T_REPLENISH : ""
  AD_PINSTANCE ||--o{ T_REPORT : ""
  AD_PINSTANCE ||--o{ T_REPORTSTATEMENT : ""
  AD_PINSTANCE ||--o{ T_SPOOL : ""
  AD_PINSTANCE ||--o{ T_TRANSACTION : ""
  AD_PINSTANCE ||--o{ T_TRIALBALANCE : ""
  AD_PRINTFORMAT ||--o{ AD_PINSTANCE : ""
  AD_PROCESS ||--o{ AD_PINSTANCE : ""
  AD_SESSION ||--o{ AD_PINSTANCE : ""
  AD_TABLE ||--o{ AD_PINSTANCE : ""
  AD_USER ||--o{ AD_PINSTANCE : ""
```

## Write behaviour

- updates: **raw_sql_skips_updated**
- deletes: **deleted_by_users, purged**
- change log: **not_recorded**
- evidence: 23 citation(s)

## Written by

| kind | name |
|---|---|
| Procedure | [AD_Column_Sync](AD_Column_Sync()) |
| Procedure | [AD_Synchronize](AD_Synchronize()) |
| Procedure | [C_AcctSchema_Default_Copy](C_AcctSchema_Default_Copy()) |
| Procedure | [C_BP_Group_Acct_Copy](C_BP_Group_Acct_Copy()) |
| Procedure | [C_ORDER_DRILLDOWN](C_ORDER_DRILLDOWN()) |
| Procedure | [Cleanup](Cleanup()) |
| Procedure | [DBA_Cleanup](DBA_Cleanup()) |
| Procedure | [DBA_Recompile](DBA_Recompile()) |
| Procedure | [M_PRICELIST_CREATE](M_PriceList_Create()) |
| Procedure | [M_PriceList_Create](M_PriceList_Create()) |
| Procedure | [M_Product_BOM_Check](M_Product_BOM_Check()) |
| Procedure | [M_Product_Category_Acct_Copy](M_Product_Category_Acct_Copy()) |

## Schema history

59 change(s); the latest:

| applied | release | operation | column | tickets |
|---|---|---|---|---|
| 2026-03-26T12:59 | iD12 | `add_column` | ExternalTraceId | IDEMPIERE-6910 |
| 2026-03-26T12:59 | iD12 | `create_index` |  | IDEMPIERE-6910 |
| 2026-03-26T12:59 | iD12 | `create_index` |  | IDEMPIERE-6910 |
| 2026-03-26T12:59 | iD12 | `add_column` | ExternalTraceId | IDEMPIERE-6910 |
| 2024-09-04T15:33 | iD11 | `add_column` | JsonData | IDEMPIERE-6223 |
| 2024-09-04T15:33 | iD11 | `add_column` | JsonData | IDEMPIERE-6223 |
| 2023-09-11T18:44 | iD11 | `add_column` | Record_UU | IDEMPIERE-5567 |
| 2023-09-11T18:44 | iD11 | `add_column` | AD_Table_ID | IDEMPIERE-5567 |
| 2023-09-11T18:44 | iD11 | `add_column` | AD_Table_ID | IDEMPIERE-5567 |
| 2023-09-11T18:44 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2023-09-11T18:44 | iD11 | `add_column` | Record_UU | IDEMPIERE-5567 |
| 2023-09-11T18:44 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2023-04-09T15:47 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2023-04-09T15:47 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2022-11-11T11:43 | iD10 | `add_constraint` |  | IDEMPIERE-5371 |

## Open conflicts

| type | attribute | explanation |
|---|---|---|
| `model_column_missing` | `columns.ExternalTraceId` | unexplained |
| `mandatory_but_nullable` | `columns.IsRunAsJob.nullable` | unexplained |

## Notes

_Business notes about this table._
