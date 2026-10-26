<!-- ekos-docs:managed -->
# R_REQUESTACTION

Area [R](Area-R) · class **business** (proposed) · read from database `idempiere-db` (owner `ADEMPIERE`) · 2 row(s) when profiled

Application model: `org.compiere.model.X_R_RequestAction`, access level 7 - System - Client - Org.

## Columns

| column | type | key | not null | business name | references (code) | nulls | distinct |
|---|---|---|---|---|---|---|---|
| `R_REQUESTACTION_ID` | NUMBER(10,0) | PK | yes | Request History |  | 0 | 2 |
| `AD_CLIENT_ID` | NUMBER(10,0) |  | yes | Tenant |  | 0 | 1 |
| `AD_ORG_ID` | NUMBER(10,0) |  | yes | Organization |  | 0 | 1 |
| `ISACTIVE` | CHAR(1) |  | yes | Active |  | 0 | 1 |
| `CREATED` | DATE |  | yes | Created |  | 0 | 2 |
| `CREATEDBY` | NUMBER(10,0) |  | yes | Created By |  | 0 | 1 |
| `UPDATED` | DATE |  | yes | Updated |  | 0 | 2 |
| `UPDATEDBY` | NUMBER(10,0) |  | yes | Updated By |  | 0 | 1 |
| `R_REQUEST_ID` | NUMBER(10,0) |  | yes | Request | [R_REQUEST](R_REQUEST) | 0 | 1 |
| `R_GROUP_ID` | NUMBER(10,0) |  |  | Group | [R_GROUP](R_GROUP) | 1 | 1 |
| `R_CATEGORY_ID` | NUMBER(10,0) |  |  | Category | [R_CATEGORY](R_CATEGORY) | 2 | 0 |
| `R_STATUS_ID` | NUMBER(10,0) |  |  | Status | [R_STATUS](R_STATUS) | 2 | 0 |
| `R_RESOLUTION_ID` | NUMBER(10,0) |  |  | Resolution | [R_RESOLUTION](R_RESOLUTION) | 2 | 0 |
| `SALESREP_ID` | NUMBER(10,0) |  |  | Sales Representative | [AD_USER](AD_USER) | 2 | 0 |
| `AD_ROLE_ID` | NUMBER(10,0) |  |  | Role | [AD_ROLE](AD_ROLE) | 2 | 0 |
| `ISESCALATED` | CHAR(1) |  |  | Escalated |  | 2 | 0 |
| `ISINVOICED` | CHAR(1) |  |  | Invoiced |  | 2 | 0 |
| `CONFIDENTIALTYPE` | CHAR(1) |  |  | Confidentiality |  | 2 | 0 |
| `ISSELFSERVICE` | CHAR(1) |  |  | Self-Service |  | 2 | 0 |
| `PRIORITY` | CHAR(1) |  |  | Priority |  | 2 | 0 |
| `PRIORITYUSER` | CHAR(1) |  |  | User Importance |  | 2 | 0 |
| `C_BPARTNER_ID` | NUMBER(10,0) |  |  | Business Partner | [C_BPARTNER](C_BPARTNER) | 2 | 0 |
| `AD_USER_ID` | NUMBER(10,0) |  |  | User/Contact | [AD_USER](AD_USER) | 2 | 0 |
| `C_ORDER_ID` | NUMBER(10,0) |  |  | Order | [C_ORDER](C_ORDER) | 2 | 0 |
| `C_INVOICE_ID` | NUMBER(10,0) |  |  | Invoice | [C_INVOICE](C_INVOICE) | 2 | 0 |
| `C_PAYMENT_ID` | NUMBER(10,0) |  |  | Payment | [C_PAYMENT](C_PAYMENT) | 2 | 0 |
| `M_PRODUCT_ID` | NUMBER(10,0) |  |  | Product | [M_PRODUCT](M_PRODUCT) | 2 | 0 |
| `C_PROJECT_ID` | NUMBER(10,0) |  |  | Project | [C_PROJECT](C_PROJECT) | 2 | 0 |
| `SUMMARY` | VARCHAR2(2000 CHAR) |  |  | Summary |  | 1 | 1 |
| `DATENEXTACTION` | DATE |  |  | Date Next Action |  | 2 | 0 |
| `C_ACTIVITY_ID` | NUMBER(10,0) |  |  | Activity | [C_ACTIVITY](C_ACTIVITY) | 2 | 0 |
| `R_REQUESTTYPE_ID` | NUMBER(10,0) |  |  | Request Type | [R_REQUESTTYPE](R_REQUESTTYPE) | 1 | 1 |
| `A_ASSET_ID` | NUMBER(10,0) |  |  | Asset | [A_ASSET](A_ASSET) | 2 | 0 |
| `M_INOUT_ID` | NUMBER(10,0) |  |  | Shipment/Receipt | [M_INOUT](M_INOUT) | 2 | 0 |
| `M_RMA_ID` | NUMBER(10,0) |  |  | RMA | [M_RMA](M_RMA) | 2 | 0 |
| `NULLCOLUMNS` | VARCHAR2(255 CHAR) |  |  | Null Columns |  | 1 | 1 |
| `TASKSTATUS` | CHAR(1) |  |  | Task Status |  | 2 | 0 |
| `DATECOMPLETEPLAN` | DATE |  |  | Complete Plan |  | 2 | 0 |
| `QTYPLAN` | NUMBER |  |  | Quantity Plan |  | 2 | 0 |
| `QTYSPENT` | NUMBER |  |  | Quantity Used |  | 2 | 0 |
| `STARTDATE` | DATE |  |  | Start Date |  | 2 | 0 |
| `ENDDATE` | DATE |  |  | End Date |  | 2 | 0 |
| `DATESTARTPLAN` | DATE |  |  | Start Plan |  | 2 | 0 |
| `QTYINVOICED` | NUMBER |  |  | Quantity Invoiced |  | 2 | 0 |
| `M_PRODUCTSPENT_ID` | NUMBER(10,0) |  |  | Product Used | [M_PRODUCT](M_PRODUCT) | 2 | 0 |
| `R_REQUESTACTION_UU` | VARCHAR2(36 CHAR) |  |  | R_RequestAction_UU |  | 0 | 2 |

*references (code)* is the table the application model's code says a column points to; *Foreign keys* below are the constraints the database declares. Counts come from the profile; no value is ever shown.

## Check constraints

| name | expression |
|---|---|
| `SYS_C0019625` | `IsActive in ('Y','N')` |

## Foreign keys

**References**

| table | columns | on delete |
|---|---|---|
| [AD_ROLE](AD_ROLE) | R_REQUESTACTION.AD_ROLE_ID → AD_ROLE.AD_ROLE_ID | NO ACTION |
| [AD_USER](AD_USER) | R_REQUESTACTION.SALESREP_ID → AD_USER.AD_USER_ID | NO ACTION |
| [A_ASSET](A_ASSET) | R_REQUESTACTION.A_ASSET_ID → A_ASSET.A_ASSET_ID | NO ACTION |
| [C_ACTIVITY](C_ACTIVITY) | R_REQUESTACTION.C_ACTIVITY_ID → C_ACTIVITY.C_ACTIVITY_ID | NO ACTION |
| [C_BPARTNER](C_BPARTNER) | R_REQUESTACTION.C_BPARTNER_ID → C_BPARTNER.C_BPARTNER_ID | NO ACTION |
| [C_INVOICE](C_INVOICE) | R_REQUESTACTION.C_INVOICE_ID → C_INVOICE.C_INVOICE_ID | NO ACTION |
| [C_ORDER](C_ORDER) | R_REQUESTACTION.C_ORDER_ID → C_ORDER.C_ORDER_ID | NO ACTION |
| [C_PAYMENT](C_PAYMENT) | R_REQUESTACTION.C_PAYMENT_ID → C_PAYMENT.C_PAYMENT_ID | NO ACTION |
| [C_PROJECT](C_PROJECT) | R_REQUESTACTION.C_PROJECT_ID → C_PROJECT.C_PROJECT_ID | NO ACTION |
| [M_INOUT](M_INOUT) | R_REQUESTACTION.M_INOUT_ID → M_INOUT.M_INOUT_ID | NO ACTION |
| [M_PRODUCT](M_PRODUCT) | R_REQUESTACTION.M_PRODUCTSPENT_ID → M_PRODUCT.M_PRODUCT_ID | NO ACTION |
| [M_RMA](M_RMA) | R_REQUESTACTION.M_RMA_ID → M_RMA.M_RMA_ID | NO ACTION |
| [R_CATEGORY](R_CATEGORY) | R_REQUESTACTION.R_CATEGORY_ID → R_CATEGORY.R_CATEGORY_ID | NO ACTION |
| [R_GROUP](R_GROUP) | R_REQUESTACTION.R_GROUP_ID → R_GROUP.R_GROUP_ID | NO ACTION |
| [R_REQUEST](R_REQUEST) | R_REQUESTACTION.R_REQUEST_ID → R_REQUEST.R_REQUEST_ID | NO ACTION |
| [R_REQUESTTYPE](R_REQUESTTYPE) | R_REQUESTACTION.R_REQUESTTYPE_ID → R_REQUESTTYPE.R_REQUESTTYPE_ID | NO ACTION |
| [R_RESOLUTION](R_RESOLUTION) | R_REQUESTACTION.R_RESOLUTION_ID → R_RESOLUTION.R_RESOLUTION_ID | NO ACTION |
| [R_STATUS](R_STATUS) | R_REQUESTACTION.R_STATUS_ID → R_STATUS.R_STATUS_ID | NO ACTION |

**Referenced by**

_None._

```mermaid
erDiagram
  AD_ROLE ||--o{ R_REQUESTACTION : ""
  AD_USER ||--o{ R_REQUESTACTION : ""
  A_ASSET ||--o{ R_REQUESTACTION : ""
  C_ACTIVITY ||--o{ R_REQUESTACTION : ""
  C_BPARTNER ||--o{ R_REQUESTACTION : ""
  C_INVOICE ||--o{ R_REQUESTACTION : ""
  C_ORDER ||--o{ R_REQUESTACTION : ""
  C_PAYMENT ||--o{ R_REQUESTACTION : ""
  C_PROJECT ||--o{ R_REQUESTACTION : ""
  M_INOUT ||--o{ R_REQUESTACTION : ""
  M_PRODUCT ||--o{ R_REQUESTACTION : ""
  M_RMA ||--o{ R_REQUESTACTION : ""
  R_CATEGORY ||--o{ R_REQUESTACTION : ""
  R_GROUP ||--o{ R_REQUESTACTION : ""
  R_REQUEST ||--o{ R_REQUESTACTION : ""
  R_REQUESTTYPE ||--o{ R_REQUESTACTION : ""
  R_RESOLUTION ||--o{ R_REQUESTACTION : ""
  R_STATUS ||--o{ R_REQUESTACTION : ""
```

## Write behaviour

- updates: **po_only**
- deletes: **deleted_by_users**
- change log: **recorded**
- evidence: 1 citation(s)

## Schema history

51 change(s); the latest:

| applied | release | operation | column | tickets |
|---|---|---|---|---|
| 2023-04-09T15:47 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2023-04-09T15:47 | iD11 | `add_constraint` |  | IDEMPIERE-5567 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `drop_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |
| 2021-12-05T16:45 | i8.2z | `add_constraint` |  | IDEMPIERE-5075 |

## Notes

_Business notes about this table._
