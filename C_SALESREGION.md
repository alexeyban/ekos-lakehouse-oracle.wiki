<!-- ekos-docs:managed -->
# C_SALESREGION

Area [C](Area-C) · class **business** (proposed) · read from database `idempiere-db` (owner `ADEMPIERE`) · 2 row(s) when profiled

Application model: `org.compiere.model.X_C_SalesRegion`, access level 3 - Client - Org.

## Columns

| column | type | key | not null | business name | references (code) | nulls | distinct |
|---|---|---|---|---|---|---|---|
| `C_SALESREGION_ID` | NUMBER(10,0) | PK | yes | Sales Region |  | 0 | 2 |
| `AD_CLIENT_ID` | NUMBER(10,0) |  | yes | Tenant |  | 0 | 1 |
| `AD_ORG_ID` | NUMBER(10,0) |  | yes | Organization |  | 0 | 1 |
| `ISACTIVE` | CHAR(1) |  | yes | Active |  | 0 | 1 |
| `CREATED` | DATE |  | yes | Created |  | 0 | 2 |
| `CREATEDBY` | NUMBER(10,0) |  | yes | Created By |  | 0 | 1 |
| `UPDATED` | DATE |  | yes | Updated |  | 0 | 2 |
| `UPDATEDBY` | NUMBER(10,0) |  | yes | Updated By |  | 0 | 1 |
| `VALUE` | VARCHAR2(40 CHAR) |  | yes | Search Key |  | 0 | 2 |
| `NAME` | VARCHAR2(60 CHAR) |  | yes | Name |  | 0 | 2 |
| `DESCRIPTION` | VARCHAR2(255 CHAR) |  |  | Description |  | 2 | 0 |
| `ISSUMMARY` | CHAR(1) |  | yes | Summary Level |  | 0 | 1 |
| `SALESREP_ID` | NUMBER(10,0) |  |  | Sales Representative | [AD_USER](AD_USER) | 2 | 0 |
| `ISDEFAULT` | CHAR(1) |  | yes | Default |  | 0 | 1 |
| `C_SALESREGION_UU` | VARCHAR2(36 CHAR) |  |  | C_SalesRegion_UU |  | 0 | 2 |

*references (code)* is the table the application model's code says a column points to; *Foreign keys* below are the constraints the database declares. Counts come from the profile; no value is ever shown.

## Check constraints

| name | expression |
|---|---|
| `SYS_C0019858` | `IsActive in ('Y','N')` |

## Foreign keys

**References**

| table | columns | on delete |
|---|---|---|
| [AD_USER](AD_USER) | C_SALESREGION.SALESREP_ID → AD_USER.AD_USER_ID | NO ACTION |

**Referenced by**

| table | columns | on delete |
|---|---|---|
| [C_ACCTSCHEMA_ELEMENT](C_ACCTSCHEMA_ELEMENT) | C_ACCTSCHEMA_ELEMENT.C_SALESREGION_ID → C_SALESREGION.C_SALESREGION_ID | NO ACTION |
| [C_BPARTNER_LOCATION](C_BPARTNER_LOCATION) | C_BPARTNER_LOCATION.C_SALESREGION_ID → C_SALESREGION.C_SALESREGION_ID | SET NULL |
| [C_COMMISSIONLINE](C_COMMISSIONLINE) | C_COMMISSIONLINE.C_SALESREGION_ID → C_SALESREGION.C_SALESREGION_ID | NO ACTION |
| [C_SALESREGION_TRL](C_SALESREGION_TRL) | C_SALESREGION_TRL.C_SALESREGION_ID → C_SALESREGION.C_SALESREGION_ID | CASCADE |
| [C_VALIDCOMBINATION](C_VALIDCOMBINATION) | C_VALIDCOMBINATION.C_SALESREGION_ID → C_SALESREGION.C_SALESREGION_ID | NO ACTION |
| [FACT_ACCT](FACT_ACCT) | FACT_ACCT.C_SALESREGION_ID → C_SALESREGION.C_SALESREGION_ID | NO ACTION |
| [FACT_ACCT_SUMMARY](FACT_ACCT_SUMMARY) | FACT_ACCT_SUMMARY.C_SALESREGION_ID → C_SALESREGION.C_SALESREGION_ID | NO ACTION |
| [GL_DISTRIBUTION](GL_DISTRIBUTION) | GL_DISTRIBUTION.C_SALESREGION_ID → C_SALESREGION.C_SALESREGION_ID | NO ACTION |
| [GL_DISTRIBUTIONLINE](GL_DISTRIBUTIONLINE) | GL_DISTRIBUTIONLINE.C_SALESREGION_ID → C_SALESREGION.C_SALESREGION_ID | NO ACTION |
| [GL_JOURNALLINE](GL_JOURNALLINE) | GL_JOURNALLINE.C_SALESREGION_ID → C_SALESREGION.C_SALESREGION_ID | NO ACTION |
| `I_FAJOURNAL` | I_FAJOURNAL.C_SALESREGION_ID → C_SALESREGION.C_SALESREGION_ID | NO ACTION |
| `I_GLJOURNAL` | I_GLJOURNAL.C_SALESREGION_ID → C_SALESREGION.C_SALESREGION_ID | SET NULL |
| [PA_REPORTCOLUMN](PA_REPORTCOLUMN) | PA_REPORTCOLUMN.C_SALESREGION_ID → C_SALESREGION.C_SALESREGION_ID | NO ACTION |
| [PA_REPORTSOURCE](PA_REPORTSOURCE) | PA_REPORTSOURCE.C_SALESREGION_ID → C_SALESREGION.C_SALESREGION_ID | NO ACTION |

```mermaid
erDiagram
  AD_USER ||--o{ C_SALESREGION : ""
  C_SALESREGION ||--o{ C_ACCTSCHEMA_ELEMENT : ""
  C_SALESREGION ||--o{ C_BPARTNER_LOCATION : ""
  C_SALESREGION ||--o{ C_COMMISSIONLINE : ""
  C_SALESREGION ||--o{ C_SALESREGION_TRL : ""
  C_SALESREGION ||--o{ C_VALIDCOMBINATION : ""
  C_SALESREGION ||--o{ FACT_ACCT : ""
  C_SALESREGION ||--o{ FACT_ACCT_SUMMARY : ""
  C_SALESREGION ||--o{ GL_DISTRIBUTION : ""
  C_SALESREGION ||--o{ GL_DISTRIBUTIONLINE : ""
  C_SALESREGION ||--o{ GL_JOURNALLINE : ""
  C_SALESREGION ||--o{ I_FAJOURNAL : ""
  C_SALESREGION ||--o{ I_GLJOURNAL : ""
  C_SALESREGION ||--o{ PA_REPORTCOLUMN : ""
  C_SALESREGION ||--o{ PA_REPORTSOURCE : ""
```

## Write behaviour

- updates: **po_only**
- deletes: **deleted_by_users**
- change log: **recorded**
- evidence: 1 citation(s)

## Schema history

21 change(s); the latest:

| applied | release | operation | column | tickets |
|---|---|---|---|---|
| 2023-04-09T15:47 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2023-04-09T15:47 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2020-08-04T01:00 | i7.1z | `modify_column` | C_SALESREGION_UU | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `drop_column` | tmp_col_1_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `create_index` |  | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `add_column` | tmp_col_3_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `add_column` | tmp_col_2_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `drop_column` | tmp_col_3_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `add_column` | tmp_col_4_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `modify_column` | DESCRIPTION | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `modify_column` | VALUE | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `drop_column` | tmp_col_4_tmp | IDEMPIERE-3862 |
| 2020-08-04T01:00 | i7.1z | `modify_column` | NAME | IDEMPIERE-3862 |

## Notes

_Business notes about this table._
