<!-- ekos-docs:managed -->
# Findings

## Code ↔ database conflicts

Open conflicts about in-scope tables, by type:

| type | open | explained |
|---|---|---|
| `model_column_missing` | 26 | 0 |
| `model_table_missing` | 9 | 0 |

| table | type | attribute | explanation |
|---|---|---|---|
| [AD_ATTACHMENTFILE](Sales-AD_ATTACHMENTFILE) | `model_table_missing` | `database_table` | unexplained |
| [AD_PASSWORDRESETTOKEN](Sales-AD_PASSWORDRESETTOKEN) | `model_table_missing` | `database_table` | unexplained |
| [AD_REQUIREDPLUGIN](Sales-AD_REQUIREDPLUGIN) | `model_table_missing` | `database_table` | unexplained |
| [AD_TABLEATTRIBUTESET](Sales-AD_TABLEATTRIBUTESET) | `model_table_missing` | `database_table` | unexplained |
| [AD_TABLEATTRIBUTE](Sales-AD_TABLEATTRIBUTE) | `model_table_missing` | `database_table` | unexplained |
| [AD_USERDEF_FORM](Sales-AD_USERDEF_FORM) | `model_table_missing` | `database_table` | unexplained |
| [AD_USER](Sales-AD_USER) | `model_column_missing` | `columns.PasswordHashAlgorithm` | unexplained |
| [AD_USER](Sales-AD_USER) | `model_column_missing` | `columns.SaltAlgorithm` | unexplained |
| [C_CHARGE](Sales-C_CHARGE) | `model_column_missing` | `columns.IsExcludedFromDiscount` | unexplained |
| [C_COSTCENTER](Sales-C_COSTCENTER) | `model_table_missing` | `database_table` | unexplained |
| [C_COUNTRY](Sales-C_COUNTRY) | `model_column_missing` | `columns.ISOCountryCodeAlpha3` | unexplained |
| [C_COUNTRY](Sales-C_COUNTRY) | `model_column_missing` | `columns.M49Code` | unexplained |
| [C_DEPARTMENT](Sales-C_DEPARTMENT) | `model_table_missing` | `database_table` | unexplained |
| [C_DOCTYPE](Sales-C_DOCTYPE) | `model_column_missing` | `columns.IsAlwaysPosted` | unexplained |
| [C_DOCTYPE](Sales-C_DOCTYPE) | `model_column_missing` | `columns.IsCanBeReactivated` | unexplained |
| [C_INVOICELINE](Sales-C_INVOICELINE) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [C_INVOICELINE](Sales-C_INVOICELINE) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [C_INVOICELINE](Sales-C_INVOICELINE) | `model_column_missing` | `columns.C_Employee_ID` | unexplained |
| [C_INVOICE](Sales-C_INVOICE) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [C_INVOICE](Sales-C_INVOICE) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [C_INVOICE](Sales-C_INVOICE) | `model_column_missing` | `columns.C_Employee_ID` | unexplained |
| [C_ORDERLINE](Sales-C_ORDERLINE) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [C_ORDERLINE](Sales-C_ORDERLINE) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [C_ORDER](Sales-C_ORDER) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [C_ORDER](Sales-C_ORDER) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [C_PAYMENT](Sales-C_PAYMENT) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [C_PAYMENT](Sales-C_PAYMENT) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [C_PAYMENT](Sales-C_PAYMENT) | `model_column_missing` | `columns.C_Employee_ID` | unexplained |
| [M_INOUTLINE](Sales-M_INOUTLINE) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [M_INOUTLINE](Sales-M_INOUTLINE) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [M_INOUT](Sales-M_INOUT) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [M_INOUT](Sales-M_INOUT) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [M_PRODUCT](Sales-M_PRODUCT) | `model_column_missing` | `columns.IsBOMPriceOverride` | unexplained |
| [M_WAREHOUSE](Sales-M_WAREHOUSE) | `model_column_missing` | `columns.IsDisableInventoryPopup` | unexplained |
| [T_FACT_ACCT_HISTORY](Sales-T_FACT_ACCT_HISTORY) | `model_table_missing` | `database_table` | unexplained |

## Invalid database objects

| kind | name | status |
|---|---|---|
| View | `AD_ORG_V` | INVALID |
| View | `C_DUNNING_HEADER_VT` | INVALID |
| View | `C_DUNNING_HEADER_V` | INVALID |
| View | `C_INVOICE_CANDIDATE_V` | INVALID |
| View | `C_INVOICE_HEADER_VT` | INVALID |
| View | `C_INVOICE_HEADER_V` | INVALID |
| View | `C_ORDER_HEADER_VT` | INVALID |
| View | `C_ORDER_HEADER_V` | INVALID |
| View | `C_ORDER_LINETAX_VT` | INVALID |
| View | `C_ORDER_LINETAX_V` | INVALID |
| View | `C_PAYSELECTION_CHECK_VT` | INVALID |
| View | `C_PAYSELECTION_CHECK_V` | INVALID |
| View | `C_PROJECT_HEADER_VT` | INVALID |
| View | `C_PROJECT_HEADER_V` | INVALID |
| View | `C_RFQRESPONSE_VT` | INVALID |
| View | `C_RFQRESPONSE_V` | INVALID |
| View | `DD_ORDER_HEADER_VT` | INVALID |
| View | `DD_ORDER_HEADER_V` | INVALID |
| View | `M_INOUT_HEADER_VT` | INVALID |
| View | `M_INOUT_HEADER_V` | INVALID |
| View | `RV_BPARTNER` | INVALID |
| View | `RV_C_INVOICELINE` | INVALID |
| View | `RV_C_INVOICE_CUSTOMERPRODQTR` | INVALID |
| View | `RV_C_INVOICE_CUSTOMERVENDQTR` | INVALID |
| View | `RV_C_INVOICE_DAY` | INVALID |
| View | `RV_C_INVOICE_MONTH` | INVALID |
| View | `RV_C_INVOICE_PRODMONTH` | INVALID |
| View | `RV_C_INVOICE_PRODUCTMONTH` | INVALID |
| View | `RV_C_INVOICE_PRODUCTQTR` | INVALID |
| View | `RV_C_INVOICE_PRODWEEK` | INVALID |
| View | `RV_C_INVOICE_VENDORMONTH` | INVALID |
| View | `RV_C_INVOICE_WEEK` | INVALID |
| View | `RV_C_INVOICE` | INVALID |
| View | `RV_DD_ORDERDETAIL` | INVALID |
| View | `RV_FACT_ACCT` | INVALID |
| View | `RV_FACT_ADAXA` | INVALID |
| View | `RV_FACT_SIMPLE` | INVALID |
| View | `RV_OPENITEMTODATE` | INVALID |
| View | `RV_OPENITEM` | INVALID |
| View | `T_RV_RECONCILIATION` | INVALID |

## Write behaviour classes

| updates | deletes | tables |
|---|---|---|
| `po_only` | deleted_by_app | 1 |
| `po_only` | deleted_by_app, deleted_by_users | 1 |
| `po_only` | deleted_by_app, deleted_by_users, deleted_by_cascade | 1 |
| `po_only` | deleted_by_users | 12 |
| `po_only` | deleted_by_users, deleted_by_cascade | 3 |
| `po_only` | soft_delete_only | 2 |
| `raw_sql_skips_updated` | deleted_by_app | 2 |
| `raw_sql_skips_updated` | deleted_by_app, deleted_by_users | 2 |
| `raw_sql_skips_updated` | deleted_by_app, deleted_by_users, deleted_by_cascade | 3 |
| `raw_sql_skips_updated` | deleted_by_users | 2 |
| `raw_sql_skips_updated` | deleted_by_users, deleted_by_cascade | 3 |
| `raw_sql_skips_updated` | soft_delete_only | 1 |
