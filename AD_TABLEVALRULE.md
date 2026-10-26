<!-- ekos-docs:managed -->
# AD_TABLEVALRULE

Area [AD](Area-AD) · class **config** (proposed) · read from database `idempiere-db` (owner `ADEMPIERE`) · 0 row(s) when profiled

Application model: `org.compiere.model.X_AD_TableValRule`, access level 6 - System - Client.

## Columns

| column | type | key | not null | business name | references (code) | nulls | distinct |
|---|---|---|---|---|---|---|---|
| `AD_CLIENT_ID` | NUMBER(10,0) |  | yes | Tenant |  | 0 | 0 |
| `AD_ORG_ID` | NUMBER(10,0) |  | yes | Organization |  | 0 | 0 |
| `CREATED` | DATE |  | yes | Created |  | 0 | 0 |
| `CREATEDBY` | NUMBER(10,0) |  | yes | Created By |  | 0 | 0 |
| `UPDATED` | DATE |  | yes | Updated |  | 0 | 0 |
| `UPDATEDBY` | NUMBER(10,0) |  | yes | Updated By |  | 0 | 0 |
| `ISACTIVE` | CHAR(1) |  | yes | Active |  | 0 | 0 |
| `AD_TABLEVALRULE_UU` | VARCHAR2(36 CHAR) |  |  | AD_TableValRule_UU |  | 0 | 0 |
| `DESCRIPTION` | VARCHAR2(255 CHAR) |  |  | Description |  | 0 | 0 |
| `AD_TABLE_ID` | NUMBER(10,0) |  | yes | Table | [AD_TABLE](AD_TABLE) | 0 | 0 |
| `CODE` | VARCHAR2(4000 CHAR) |  | yes | Validation code |  | 0 | 0 |
| `AD_ROLE_ID` | NUMBER(10,0) |  |  | Role | [AD_ROLE](AD_ROLE) | 0 | 0 |
| `AD_USER_ID` | NUMBER(10,0) |  |  | User/Contact | [AD_USER](AD_USER) | 0 | 0 |

*references (code)* is the table the application model's code says a column points to; *Foreign keys* below are the constraints the database declares. Counts come from the profile; no value is ever shown.

## Check constraints

| name | expression |
|---|---|
| `SYS_C0021547` | `IsActive IN ('Y','N')` |

## Foreign keys

**References**

| table | columns | on delete |
|---|---|---|
| [AD_CLIENT](AD_CLIENT) | AD_TABLEVALRULE.AD_CLIENT_ID → AD_CLIENT.AD_CLIENT_ID | NO ACTION |
| [AD_ORG](AD_ORG) | AD_TABLEVALRULE.AD_ORG_ID → AD_ORG.AD_ORG_ID | NO ACTION |
| [AD_ROLE](AD_ROLE) | AD_TABLEVALRULE.AD_ROLE_ID → AD_ROLE.AD_ROLE_ID | CASCADE |
| [AD_TABLE](AD_TABLE) | AD_TABLEVALRULE.AD_TABLE_ID → AD_TABLE.AD_TABLE_ID | NO ACTION |
| [AD_USER](AD_USER) | AD_TABLEVALRULE.AD_USER_ID → AD_USER.AD_USER_ID | NO ACTION |

**Referenced by**

_None._

```mermaid
erDiagram
  AD_CLIENT ||--o{ AD_TABLEVALRULE : ""
  AD_ORG ||--o{ AD_TABLEVALRULE : ""
  AD_ROLE ||--o{ AD_TABLEVALRULE : ""
  AD_TABLE ||--o{ AD_TABLEVALRULE : ""
  AD_USER ||--o{ AD_TABLEVALRULE : ""
```

## Write behaviour

- updates: **po_only**
- deletes: **deleted_by_users, deleted_by_cascade**
- change log: **recorded**
- evidence: 2 citation(s)

## Schema history

44 change(s); the latest:

| applied | release | operation | column | tickets |
|---|---|---|---|---|
| 2024-01-25T15:53 | iD11 | `add_constraint` |  | IDEMPIERE-6013 |
| 2024-01-25T15:53 | iD11 | `add_column` | AD_Role_ID | IDEMPIERE-6013 |
| 2024-01-25T15:53 | iD11 | `add_constraint` |  | IDEMPIERE-6013 |
| 2024-01-25T15:53 | iD11 | `add_constraint` |  | IDEMPIERE-6013 |
| 2024-01-25T15:53 | iD11 | `add_constraint` |  | IDEMPIERE-6013 |
| 2024-01-25T15:53 | iD11 | `add_column` | AD_Role_ID | IDEMPIERE-6013 |
| 2024-01-25T15:53 | iD11 | `add_column` | AD_TableValRule_UU | IDEMPIERE-6013 |
| 2024-01-25T15:53 | iD11 | `add_column` | AD_Table_ID | IDEMPIERE-6013 |
| 2024-01-25T15:53 | iD11 | `add_constraint` |  | IDEMPIERE-6013 |
| 2024-01-25T15:53 | iD11 | `add_constraint` |  | IDEMPIERE-6013 |
| 2024-01-25T15:53 | iD11 | `create_table` |  | IDEMPIERE-6013 |
| 2024-01-25T15:53 | iD11 | `add_column` | IsActive | IDEMPIERE-6013 |
| 2024-01-25T15:53 | iD11 | `add_column` | AD_TableValRule_UU | IDEMPIERE-6013 |
| 2024-01-25T15:53 | iD11 | `add_constraint` |  | IDEMPIERE-6013 |
| 2024-01-25T15:53 | iD11 | `add_column` | CreatedBy | IDEMPIERE-6013 |

## Notes

_Business notes about this table._
