<!-- ekos-docs:managed -->
# AD_PRINTCOLOR

Area [AD](Area-AD) · class **config** (proposed) · read from database `idempiere-db` (owner `ADEMPIERE`) · 23 row(s) when profiled

Application model: `org.compiere.model.X_AD_PrintColor`, access level 6 - System - Client.

## Columns

| column | type | key | not null | business name | references (code) | nulls | distinct |
|---|---|---|---|---|---|---|---|
| `AD_PRINTCOLOR_ID` | NUMBER(10,0) | PK | yes | Print Color |  | 0 | 23 |
| `AD_CLIENT_ID` | NUMBER(10,0) |  | yes | Tenant |  | 0 | 1 |
| `AD_ORG_ID` | NUMBER(10,0) |  | yes | Organization |  | 0 | 1 |
| `ISACTIVE` | CHAR(1) |  | yes | Active |  | 0 | 1 |
| `CREATED` | DATE |  | yes | Created |  | 0 | 11 |
| `CREATEDBY` | NUMBER(10,0) |  | yes | Created By |  | 0 | 2 |
| `UPDATED` | DATE |  | yes | Updated |  | 0 | 4 |
| `UPDATEDBY` | NUMBER(10,0) |  | yes | Updated By |  | 0 | 2 |
| `NAME` | VARCHAR2(60 CHAR) |  | yes | Name |  | 0 | 23 |
| `ISDEFAULT` | CHAR(1) |  | yes | Default |  | 0 | 2 |
| `CODE` | VARCHAR2(2000 CHAR) |  | yes | Validation code |  | 0 | 23 |
| `AD_PRINTCOLOR_UU` | VARCHAR2(36 CHAR) |  |  | AD_PrintColor_UU |  | 0 | 23 |

*references (code)* is the table the application model's code says a column points to; *Foreign keys* below are the constraints the database declares. Counts come from the profile; no value is ever shown.

## Check constraints

| name | expression |
|---|---|
| `SYS_C0020578` | `IsActive in ('Y','N')` |

## Foreign keys

**References**

_None._

**Referenced by**

| table | columns | on delete |
|---|---|---|
| [AD_ORGTYPE](AD_ORGTYPE) | AD_ORGTYPE.AD_PRINTCOLOR_ID → AD_PRINTCOLOR.AD_PRINTCOLOR_ID | NO ACTION |
| [AD_PRINTCOLOR_TRL](AD_PRINTCOLOR_TRL) | AD_PRINTCOLOR_TRL.AD_PRINTCOLOR_ID → AD_PRINTCOLOR.AD_PRINTCOLOR_ID | CASCADE |
| [AD_PRINTFORMAT](AD_PRINTFORMAT) | AD_PRINTFORMAT.AD_PRINTCOLOR_ID → AD_PRINTCOLOR.AD_PRINTCOLOR_ID | NO ACTION |
| [AD_PRINTFORMATITEM](AD_PRINTFORMATITEM) | AD_PRINTFORMATITEM.AD_PRINTCOLOR_ID → AD_PRINTCOLOR.AD_PRINTCOLOR_ID | NO ACTION |
| [AD_PRINTTABLEFORMAT](AD_PRINTTABLEFORMAT) | AD_PRINTTABLEFORMAT.FUNCTBG_PRINTCOLOR_ID → AD_PRINTCOLOR.AD_PRINTCOLOR_ID | NO ACTION |
| [C_BP_GROUP](C_BP_GROUP) | C_BP_GROUP.AD_PRINTCOLOR_ID → AD_PRINTCOLOR.AD_PRINTCOLOR_ID | NO ACTION |
| [C_CHANNEL](C_CHANNEL) | C_CHANNEL.AD_PRINTCOLOR_ID → AD_PRINTCOLOR.AD_PRINTCOLOR_ID | NO ACTION |
| [C_POSKEY](C_POSKEY) | C_POSKEY.AD_PRINTCOLOR_ID → AD_PRINTCOLOR.AD_PRINTCOLOR_ID | NO ACTION |
| [C_POSKEYLAYOUT](C_POSKEYLAYOUT) | C_POSKEYLAYOUT.AD_PRINTCOLOR_ID → AD_PRINTCOLOR.AD_PRINTCOLOR_ID | NO ACTION |
| [M_PRODUCT_CATEGORY](M_PRODUCT_CATEGORY) | M_PRODUCT_CATEGORY.AD_PRINTCOLOR_ID → AD_PRINTCOLOR.AD_PRINTCOLOR_ID | NO ACTION |
| [PA_COLORSCHEMA](PA_COLORSCHEMA) | PA_COLORSCHEMA.AD_PRINTCOLOR1_ID → AD_PRINTCOLOR.AD_PRINTCOLOR_ID | NO ACTION |
| [PA_DOCUMENTSTATUS](PA_DOCUMENTSTATUS) | PA_DOCUMENTSTATUS.NAME_PRINTCOLOR_ID → AD_PRINTCOLOR.AD_PRINTCOLOR_ID | NO ACTION |

```mermaid
erDiagram
  AD_PRINTCOLOR ||--o{ AD_ORGTYPE : ""
  AD_PRINTCOLOR ||--o{ AD_PRINTCOLOR_TRL : ""
  AD_PRINTCOLOR ||--o{ AD_PRINTFORMAT : ""
  AD_PRINTCOLOR ||--o{ AD_PRINTFORMATITEM : ""
  AD_PRINTCOLOR ||--o{ AD_PRINTTABLEFORMAT : ""
  AD_PRINTCOLOR ||--o{ C_BP_GROUP : ""
  AD_PRINTCOLOR ||--o{ C_CHANNEL : ""
  AD_PRINTCOLOR ||--o{ C_POSKEY : ""
  AD_PRINTCOLOR ||--o{ C_POSKEYLAYOUT : ""
  AD_PRINTCOLOR ||--o{ M_PRODUCT_CATEGORY : ""
  AD_PRINTCOLOR ||--o{ PA_COLORSCHEMA : ""
  AD_PRINTCOLOR ||--o{ PA_DOCUMENTSTATUS : ""
```

## Write behaviour

- updates: **po_only**
- deletes: **deleted_by_users**
- change log: **recorded**
- evidence: 1 citation(s)

## Schema history

16 change(s); the latest:

| applied | release | operation | column | tickets |
|---|---|---|---|---|
| 2023-04-09T15:47 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2023-04-09T15:47 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2020-08-04T01:00 | i7.1z | `drop_column` | tmp_col_3_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `add_column` | tmp_col_2_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `add_column` | tmp_col_1_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `modify_column` | AD_PRINTCOLOR_UU | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `modify_column` | CODE | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `modify_column` | NAME | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `modify_column` | CODE | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `add_column` | tmp_col_3_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `drop_column` | tmp_col_1_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `modify_column` | NAME | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `modify_column` | NAME | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `drop_column` | tmp_col_2_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `modify_column` | CODE | IDEMPIERE-3862 |

## Notes

_Business notes about this table._
