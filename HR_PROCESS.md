<!-- ekos-docs:managed -->
# HR_PROCESS

Area [HR](Area-HR) · class **business** (proposed) · read from database `idempiere-db` (owner `ADEMPIERE`) · 0 row(s) when profiled

Application model: `org.eevolution.model.X_HR_Process`, access level 3 - Client - Org.

## Columns

| column | type | key | not null | business name | references (code) | nulls | distinct |
|---|---|---|---|---|---|---|---|
| `HR_JOB_ID` | NUMBER(10,0) |  |  | Payroll Job | [HR_JOB](HR_JOB) | 0 | 0 |
| `C_DOCTYPE_ID` | NUMBER(10,0) |  |  | Document Type | [C_DOCTYPE](C_DOCTYPE) | 0 | 0 |
| `C_PAYSELECTION_ID` | NUMBER(10,0) |  |  | Payment Selection | [C_PAYSELECTION](C_PAYSELECTION) | 0 | 0 |
| `HR_PROCESS_ID` | NUMBER(10,0) | PK | yes | Payroll Process |  | 0 | 0 |
| `HR_EMPLOYEE_ID` | NUMBER(10,0) |  |  | Payroll Employee | [HR_EMPLOYEE](HR_EMPLOYEE) | 0 | 0 |
| `NAME` | VARCHAR2(60 CHAR) |  | yes | Name |  | 0 | 0 |
| `C_DOCTYPETARGET_ID` | NUMBER(10,0) |  | yes | Target Document Type | [C_DOCTYPE](C_DOCTYPE) | 0 | 0 |
| `COLUMNSQL` | VARCHAR2(255 CHAR) |  |  | Column SQL |  | 0 | 0 |
| `CREATED` | DATE |  | yes | Created |  | 0 | 0 |
| `CREATEDBY` | NUMBER(10,0) |  | yes | Created By |  | 0 | 0 |
| `DATEACCT` | DATE |  | yes | Account Date |  | 0 | 0 |
| `DOCACTION` | CHAR(2) |  | yes | Document Action |  | 0 | 0 |
| `DOCSTATUS` | VARCHAR2(2 CHAR) |  | yes | Document Status |  | 0 | 0 |
| `DOCUMENTNO` | VARCHAR2(90 CHAR) |  |  | Document No |  | 0 | 0 |
| `HR_DEPARTMENT_ID` | NUMBER(10,0) |  |  | Payroll Department | [HR_DEPARTMENT](HR_DEPARTMENT) | 0 | 0 |
| `HR_PAYROLL_ID` | NUMBER(10,0) |  | yes | Payroll | [HR_PAYROLL](HR_PAYROLL) | 0 | 0 |
| `HR_PERIOD_ID` | NUMBER(10,0) |  |  | Payroll Period | [HR_PERIOD](HR_PERIOD) | 0 | 0 |
| `ISACTIVE` | CHAR(1) |  | yes | Active |  | 0 | 0 |
| `POSTED` | CHAR(1) |  | yes | Posted |  | 0 | 0 |
| `PROCESSED` | CHAR(1) |  | yes | Processed |  | 0 | 0 |
| `PROCESSING` | CHAR(1) |  |  | Process Now |  | 0 | 0 |
| `UPDATED` | DATE |  | yes | Updated |  | 0 | 0 |
| `AD_CLIENT_ID` | NUMBER(10,0) |  | yes | Tenant |  | 0 | 0 |
| `UPDATEDBY` | NUMBER(10,0) |  | yes | Updated By |  | 0 | 0 |
| `AD_ORG_ID` | NUMBER(10,0) |  | yes | Organization |  | 0 | 0 |
| `AD_PRINTFORMAT_ID` | NUMBER(10,0) |  |  | Print Format | [AD_PRINTFORMAT](AD_PRINTFORMAT) | 0 | 0 |
| `AD_WORKFLOW_ID` | NUMBER(10,0) |  |  | Workflow | [AD_WORKFLOW](AD_WORKFLOW) | 0 | 0 |
| `C_BPARTNER_ID` | NUMBER(10,0) |  |  | Business Partner | [C_BPARTNER](C_BPARTNER) | 0 | 0 |
| `C_CHARGE_ID` | NUMBER(10,0) |  |  | Charge | [C_CHARGE](C_CHARGE) | 0 | 0 |
| `REVERSAL_ID` | NUMBER(10,0) |  |  | Reversal ID | [HR_PROCESS](HR_PROCESS) | 0 | 0 |
| `PROCESSEDON` | NUMBER |  |  | Processed On |  | 0 | 0 |
| `HR_PROCESS_UU` | VARCHAR2(36 CHAR) |  |  | HR_Process_UU |  | 0 | 0 |

*references (code)* is the table the application model's code says a column points to; *Foreign keys* below are the constraints the database declares. Counts come from the profile; no value is ever shown.

## Check constraints

| name | expression |
|---|---|
| `SYS_C0021734` | `Processed IN ('Y','N')` |
| `SYS_C0021736` | `IsActive IN ('Y','N')` |

## Foreign keys

**References**

| table | columns | on delete |
|---|---|---|
| [AD_PRINTFORMAT](AD_PRINTFORMAT) | HR_PROCESS.AD_PRINTFORMAT_ID → AD_PRINTFORMAT.AD_PRINTFORMAT_ID | NO ACTION |
| [AD_WORKFLOW](AD_WORKFLOW) | HR_PROCESS.AD_WORKFLOW_ID → AD_WORKFLOW.AD_WORKFLOW_ID | NO ACTION |
| [C_BPARTNER](C_BPARTNER) | HR_PROCESS.C_BPARTNER_ID → C_BPARTNER.C_BPARTNER_ID | NO ACTION |
| [C_CHARGE](C_CHARGE) | HR_PROCESS.C_CHARGE_ID → C_CHARGE.C_CHARGE_ID | NO ACTION |
| [C_DOCTYPE](C_DOCTYPE) | HR_PROCESS.C_DOCTYPETARGET_ID → C_DOCTYPE.C_DOCTYPE_ID | NO ACTION |
| [C_PAYSELECTION](C_PAYSELECTION) | HR_PROCESS.C_PAYSELECTION_ID → C_PAYSELECTION.C_PAYSELECTION_ID | NO ACTION |
| [HR_DEPARTMENT](HR_DEPARTMENT) | HR_PROCESS.HR_DEPARTMENT_ID → HR_DEPARTMENT.HR_DEPARTMENT_ID | NO ACTION |
| [HR_EMPLOYEE](HR_EMPLOYEE) | HR_PROCESS.HR_EMPLOYEE_ID → HR_EMPLOYEE.HR_EMPLOYEE_ID | NO ACTION |
| [HR_JOB](HR_JOB) | HR_PROCESS.HR_JOB_ID → HR_JOB.HR_JOB_ID | NO ACTION |
| [HR_PAYROLL](HR_PAYROLL) | HR_PROCESS.HR_PAYROLL_ID → HR_PAYROLL.HR_PAYROLL_ID | NO ACTION |
| [HR_PERIOD](HR_PERIOD) | HR_PROCESS.HR_PERIOD_ID → HR_PERIOD.HR_PERIOD_ID | NO ACTION |
| [HR_PROCESS](HR_PROCESS) | HR_PROCESS.REVERSAL_ID → HR_PROCESS.HR_PROCESS_ID | NO ACTION |

**Referenced by**

| table | columns | on delete |
|---|---|---|
| [HR_MOVEMENT](HR_MOVEMENT) | HR_MOVEMENT.HR_PROCESS_ID → HR_PROCESS.HR_PROCESS_ID | NO ACTION |
| [HR_PROCESS](HR_PROCESS) | HR_PROCESS.REVERSAL_ID → HR_PROCESS.HR_PROCESS_ID | NO ACTION |
| `I_HR_MOVEMENT` | I_HR_MOVEMENT.HR_PROCESS_ID → HR_PROCESS.HR_PROCESS_ID | NO ACTION |

```mermaid
erDiagram
  AD_PRINTFORMAT ||--o{ HR_PROCESS : ""
  AD_WORKFLOW ||--o{ HR_PROCESS : ""
  C_BPARTNER ||--o{ HR_PROCESS : ""
  C_CHARGE ||--o{ HR_PROCESS : ""
  C_DOCTYPE ||--o{ HR_PROCESS : ""
  C_PAYSELECTION ||--o{ HR_PROCESS : ""
  HR_DEPARTMENT ||--o{ HR_PROCESS : ""
  HR_EMPLOYEE ||--o{ HR_PROCESS : ""
  HR_JOB ||--o{ HR_PROCESS : ""
  HR_PAYROLL ||--o{ HR_PROCESS : ""
  HR_PERIOD ||--o{ HR_PROCESS : ""
  HR_PROCESS ||--o{ HR_MOVEMENT : ""
  HR_PROCESS ||--o{ HR_PROCESS : ""
  HR_PROCESS ||--o{ I_HR_MOVEMENT : ""
```

## Write behaviour

- updates: **po_only**
- deletes: **deleted_by_users**
- change log: **recorded**
- evidence: 1 citation(s)

## Schema history

57 change(s); the latest:

| applied | release | operation | column | tickets |
|---|---|---|---|---|
| 2023-04-09T15:47 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2023-04-09T15:47 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |

## Notes

_Business notes about this table._
