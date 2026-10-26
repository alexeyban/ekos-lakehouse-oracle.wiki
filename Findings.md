<!-- ekos-docs:managed -->
# Findings

## Code ↔ database conflicts

Open conflicts about in-scope tables, by type:

| type | open | explained |
|---|---|---|
| `duplicate_definition` | 1 | 0 |
| `mandatory_but_nullable` | 111 | 0 |
| `model_column_missing` | 160 | 0 |
| `model_table_missing` | 9 | 0 |
| `routine_text_differs` | 1 | 0 |
| `table_without_model` | 147 | 0 |

| table | type | attribute | explanation |
|---|---|---|---|
| [AD_ALERT](AD_ALERT) | `mandatory_but_nullable` | `columns.AD_AlertProcessor_ID.nullable` | unexplained |
| [AD_ARCHIVE](AD_ARCHIVE) | `mandatory_but_nullable` | `columns.BinaryData.nullable` | unexplained |
| [AD_ATTACHMENTFILE](AD_ATTACHMENTFILE) | `model_table_missing` | `database_table` | unexplained |
| [AD_BROADCASTMESSAGE](AD_BROADCASTMESSAGE) | `mandatory_but_nullable` | `columns.BroadcastMessage.nullable` | unexplained |
| [AD_BROADCASTMESSAGE_TRL](AD_BROADCASTMESSAGE_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_CHARTDATASOURCE_TRL](AD_CHARTDATASOURCE_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_CHART_TRL](AD_CHART_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_COLOR_TRL](AD_COLOR_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_COLUMN](AD_COLUMN) | `mandatory_but_nullable` | `columns.AD_Element_ID.nullable` | unexplained |
| [AD_COLUMN](AD_COLUMN) | `mandatory_but_nullable` | `columns.IsToolbarButton.nullable` | unexplained |
| [AD_COLUMN_TRL](AD_COLUMN_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_CTXHELPMSG_TRL](AD_CTXHELPMSG_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_DESKTOPWORKBENCH](AD_DESKTOPWORKBENCH) | `table_without_model` | `model_class` | unexplained |
| [AD_DESKTOP](AD_DESKTOP) | `table_without_model` | `model_class` | unexplained |
| [AD_DESKTOP_TRL](AD_DESKTOP_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_ELEMENT_TRL](AD_ELEMENT_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_FIELDGROUP_TRL](AD_FIELDGROUP_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_FIELD](AD_FIELD) | `mandatory_but_nullable` | `columns.AD_Column_ID.nullable` | unexplained |
| [AD_FIELD_TRL](AD_FIELD_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_FORM_TRL](AD_FORM_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_INFOCOLUMN_TRL](AD_INFOCOLUMN_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_INFOWINDOW_TRL](AD_INFOWINDOW_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_LABELCATEGORY_TRL](AD_LABELCATEGORY_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_LABEL_TRL](AD_LABEL_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_MENU_TRL](AD_MENU_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_MESSAGE_TRL](AD_MESSAGE_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_ORGINFO](AD_ORGINFO) | `mandatory_but_nullable` | `columns.ReceiptFooterMsg.nullable` | unexplained |
| [AD_PACKAGE_EXP](AD_PACKAGE_EXP) | `model_column_missing` | `columns.IsIncludeOrganizationId` | unexplained |
| [AD_PACKAGE_EXP_COMMON](AD_PACKAGE_EXP_COMMON) | `table_without_model` | `model_class` | unexplained |
| [AD_PASSWORDRESETTOKEN](AD_PASSWORDRESETTOKEN) | `model_table_missing` | `database_table` | unexplained |
| [AD_PASSWORDRULE](AD_PASSWORDRULE) | `mandatory_but_nullable` | `columns.IsDictMatchBackwards.nullable` | unexplained |
| [AD_PASSWORDRULE](AD_PASSWORDRULE) | `mandatory_but_nullable` | `columns.IsUserNameRule.nullable` | unexplained |
| [AD_PASSWORDRULE](AD_PASSWORDRULE) | `mandatory_but_nullable` | `columns.IsUsingDictionary.nullable` | unexplained |
| [AD_PASSWORDRULE](AD_PASSWORDRULE) | `mandatory_but_nullable` | `columns.IsWhitespace.nullable` | unexplained |
| [AD_PINSTANCE](AD_PINSTANCE) | `mandatory_but_nullable` | `columns.IsRunAsJob.nullable` | unexplained |
| [AD_PINSTANCE](AD_PINSTANCE) | `model_column_missing` | `columns.ExternalTraceId` | unexplained |
| [AD_PRINTCOLOR_TRL](AD_PRINTCOLOR_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_PRINTFORMATITEM](AD_PRINTFORMATITEM) | `mandatory_but_nullable` | `columns.AD_PrintFormatChild_ID.nullable` | unexplained |
| [AD_PRINTFORMATITEM](AD_PRINTFORMATITEM) | `model_column_missing` | `columns.ScaleFactor` | unexplained |
| [AD_PRINTFORMATITEM_TRL](AD_PRINTFORMATITEM_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_PRINTFORMAT_TRL](AD_PRINTFORMAT_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_PRINTLABELLINE_TRL](AD_PRINTLABELLINE_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_PROCESS_DRILLRULE_TRL](AD_PROCESS_DRILLRULE_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_PROCESS_PARA_TRL](AD_PROCESS_PARA_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_PROCESS_TRL](AD_PROCESS_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_REFERENCE_TRL](AD_REFERENCE_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_REF_LIST_TRL](AD_REF_LIST_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_REF_TABLE](AD_REF_TABLE) | `model_column_missing` | `columns.DisplaySQL` | unexplained |
| [AD_REF_TABLE](AD_REF_TABLE) | `model_column_missing` | `columns.IsDisplayIdentifier` | unexplained |
| [AD_RELATIONTYPE](AD_RELATIONTYPE) | `mandatory_but_nullable` | `columns.EntityType.nullable` | unexplained |
| [AD_REPLICATION](AD_REPLICATION) | `mandatory_but_nullable` | `columns.Remote_Client_ID.nullable` | unexplained |
| [AD_REPLICATION](AD_REPLICATION) | `mandatory_but_nullable` | `columns.Remote_Org_ID.nullable` | unexplained |
| [AD_REQUIREDPLUGIN](AD_REQUIREDPLUGIN) | `model_table_missing` | `database_table` | unexplained |
| [AD_RULE](AD_RULE) | `mandatory_but_nullable` | `columns.EntityType.nullable` | unexplained |
| [AD_RULE](AD_RULE) | `mandatory_but_nullable` | `columns.EventType.nullable` | unexplained |
| [AD_RULE](AD_RULE) | `mandatory_but_nullable` | `columns.RuleType.nullable` | unexplained |
| [AD_SEQUENCE_NO](AD_SEQUENCE_NO) | `model_column_missing` | `columns.SequenceKey` | unexplained |
| [AD_STATUSLINEUSEDIN](AD_STATUSLINEUSEDIN) | `mandatory_but_nullable` | `columns.EntityType.nullable` | unexplained |
| [AD_SYSTEM](AD_SYSTEM) | `mandatory_but_nullable` | `columns.Info.nullable` | unexplained |
| [AD_SYSTEM](AD_SYSTEM) | `mandatory_but_nullable` | `columns.Version.nullable` | unexplained |
| [AD_TABLEATTRIBUTESET](AD_TABLEATTRIBUTESET) | `model_table_missing` | `database_table` | unexplained |
| [AD_TABLEATTRIBUTE](AD_TABLEATTRIBUTE) | `model_table_missing` | `database_table` | unexplained |
| [AD_TABLE_TRL](AD_TABLE_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_TAB_TRL](AD_TAB_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_TASK_TRL](AD_TASK_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_TREEBAR](AD_TREEBAR) | `model_column_missing` | `columns.AD_Menu_ID` | unexplained |
| [AD_TREENODE](AD_TREENODE) | `mandatory_but_nullable` | `columns.SeqNo.nullable` | unexplained |
| [AD_USERDEF_FORM](AD_USERDEF_FORM) | `model_table_missing` | `database_table` | unexplained |
| [AD_USERQUERY](AD_USERQUERY) | `mandatory_but_nullable` | `columns.AD_Tab_ID.nullable` | unexplained |
| [AD_USERQUERY](AD_USERQUERY) | `mandatory_but_nullable` | `columns.AD_Window_ID.nullable` | unexplained |
| [AD_USER](AD_USER) | `model_column_missing` | `columns.PasswordHashAlgorithm` | unexplained |
| [AD_USER](AD_USER) | `model_column_missing` | `columns.SaltAlgorithm` | unexplained |
| [AD_VAL_RULE](AD_VAL_RULE) | `mandatory_but_nullable` | `columns.Type.nullable` | unexplained |
| [AD_WF_NODE_TRL](AD_WF_NODE_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_WF_RESPONSIBLE](AD_WF_RESPONSIBLE) | `mandatory_but_nullable` | `columns.AD_Role_ID.nullable` | unexplained |
| [AD_WF_RESPONSIBLE](AD_WF_RESPONSIBLE) | `model_column_missing` | `columns.Override_ID` | unexplained |
| [AD_WINDOW](AD_WINDOW) | `mandatory_but_nullable` | `columns.WindowType.nullable` | unexplained |
| [AD_WINDOW_TRL](AD_WINDOW_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_WORKBENCHWINDOW](AD_WORKBENCHWINDOW) | `table_without_model` | `model_class` | unexplained |
| [AD_WORKBENCH](AD_WORKBENCH) | `table_without_model` | `model_class` | unexplained |
| [AD_WORKBENCH_TRL](AD_WORKBENCH_TRL) | `table_without_model` | `model_class` | unexplained |
| [AD_WORKFLOW_TRL](AD_WORKFLOW_TRL) | `table_without_model` | `model_class` | unexplained |
| [A_ASSET](A_ASSET) | `mandatory_but_nullable` | `columns.M_AttributeSetInstance_ID.nullable` | unexplained |
| [A_ASSET_ADDITION](A_ASSET_ADDITION) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [A_ASSET_ADDITION](A_ASSET_ADDITION) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [A_ASSET_CHANGE_AMT](A_ASSET_CHANGE_AMT) | `table_without_model` | `model_class` | unexplained |
| [A_ASSET_DISPOSED](A_ASSET_DISPOSED) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [A_ASSET_DISPOSED](A_ASSET_DISPOSED) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [A_ASSET_GROUP_ACCT](A_ASSET_GROUP_ACCT) | `mandatory_but_nullable` | `columns.A_Disposal_Loss_Acct.nullable` | unexplained |
| [A_ASSET_GROUP_ACCT](A_ASSET_GROUP_ACCT) | `mandatory_but_nullable` | `columns.A_Disposal_Revenue_Acct.nullable` | unexplained |
| [A_ASSET_GROUP_TRL](A_ASSET_GROUP_TRL) | `table_without_model` | `model_class` | unexplained |
| [A_ASSET_REVAL](A_ASSET_REVAL) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [A_ASSET_REVAL](A_ASSET_REVAL) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [A_ASSET_SPREAD](A_ASSET_SPREAD) | `table_without_model` | `model_class` | unexplained |
| [A_ASSET_TRANSFER](A_ASSET_TRANSFER) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [A_ASSET_TRANSFER](A_ASSET_TRANSFER) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [A_DEPRECIATION_ENTRY](A_DEPRECIATION_ENTRY) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [A_DEPRECIATION_ENTRY](A_DEPRECIATION_ENTRY) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [A_REGISTRATION](A_REGISTRATION) | `mandatory_but_nullable` | `columns.AssetServiceDate.nullable` | unexplained |
| [CM_ACCESSCONTAINER](CM_ACCESSCONTAINER) | `table_without_model` | `model_class` | unexplained |
| [CM_ACCESSLISTBPGROUP](CM_ACCESSLISTBPGROUP) | `table_without_model` | `model_class` | unexplained |
| [CM_ACCESSLISTROLE](CM_ACCESSLISTROLE) | `table_without_model` | `model_class` | unexplained |
| [CM_ACCESSMEDIA](CM_ACCESSMEDIA) | `table_without_model` | `model_class` | unexplained |
| [CM_ACCESSNEWSCHANNEL](CM_ACCESSNEWSCHANNEL) | `table_without_model` | `model_class` | unexplained |
| [CM_ACCESSPROFILE](CM_ACCESSPROFILE) | `table_without_model` | `model_class` | unexplained |
| [CM_ACCESSSTAGE](CM_ACCESSSTAGE) | `table_without_model` | `model_class` | unexplained |
| [CM_AD](CM_AD) | `table_without_model` | `model_class` | unexplained |
| [CM_AD_CAT](CM_AD_CAT) | `table_without_model` | `model_class` | unexplained |
| [CM_BROADCASTSERVER](CM_BROADCASTSERVER) | `table_without_model` | `model_class` | unexplained |
| [CM_CHATENTRY](CM_CHATENTRY) | `mandatory_but_nullable` | `columns.CharacterData.nullable` | unexplained |
| [CM_CONTAINERTTABLE](CM_CONTAINERTTABLE) | `table_without_model` | `model_class` | unexplained |
| [CM_CONTAINER](CM_CONTAINER) | `table_without_model` | `model_class` | unexplained |
| [CM_CONTAINER_ELEMENT](CM_CONTAINER_ELEMENT) | `table_without_model` | `model_class` | unexplained |
| [CM_CONTAINER_ELEMENT_TRL](CM_CONTAINER_ELEMENT_TRL) | `table_without_model` | `model_class` | unexplained |
| [CM_CONTAINER_TRL](CM_CONTAINER_TRL) | `table_without_model` | `model_class` | unexplained |
| [CM_CONTAINER_URL](CM_CONTAINER_URL) | `table_without_model` | `model_class` | unexplained |
| [CM_CSTAGETTABLE](CM_CSTAGETTABLE) | `table_without_model` | `model_class` | unexplained |
| [CM_CSTAGE](CM_CSTAGE) | `table_without_model` | `model_class` | unexplained |
| [CM_CSTAGE_ELEMENT](CM_CSTAGE_ELEMENT) | `table_without_model` | `model_class` | unexplained |
| [CM_CSTAGE_ELEMENT_TRL](CM_CSTAGE_ELEMENT_TRL) | `table_without_model` | `model_class` | unexplained |
| [CM_CSTAGE_TRL](CM_CSTAGE_TRL) | `table_without_model` | `model_class` | unexplained |
| [CM_MEDIADEPLOY](CM_MEDIADEPLOY) | `table_without_model` | `model_class` | unexplained |
| [CM_MEDIA](CM_MEDIA) | `table_without_model` | `model_class` | unexplained |
| [CM_MEDIA_SERVER](CM_MEDIA_SERVER) | `table_without_model` | `model_class` | unexplained |
| [CM_NEWSCHANNEL](CM_NEWSCHANNEL) | `table_without_model` | `model_class` | unexplained |
| [CM_NEWSITEM](CM_NEWSITEM) | `table_without_model` | `model_class` | unexplained |
| [CM_TEMPLATETABLE](CM_TEMPLATETABLE) | `table_without_model` | `model_class` | unexplained |
| [CM_TEMPLATE](CM_TEMPLATE) | `table_without_model` | `model_class` | unexplained |
| [CM_TEMPLATE_AD_CAT](CM_TEMPLATE_AD_CAT) | `table_without_model` | `model_class` | unexplained |
| [CM_WEBPROJECT](CM_WEBPROJECT) | `table_without_model` | `model_class` | unexplained |
| [CM_WEBPROJECT_DOMAIN](CM_WEBPROJECT_DOMAIN) | `table_without_model` | `model_class` | unexplained |
| [CM_WIKITOKEN](CM_WIKITOKEN) | `table_without_model` | `model_class` | unexplained |
| [CREATE$JAVA$LOB$TABLE](CREATE$JAVA$LOB$TABLE) | `table_without_model` | `model_class` | unexplained |
| [C_ACCTSCHEMA](C_ACCTSCHEMA) | `mandatory_but_nullable` | `columns.M_CostType_ID.nullable` | unexplained |
| [C_ACCTSCHEMA](C_ACCTSCHEMA) | `mandatory_but_nullable` | `columns.TaxCorrectionType.nullable` | unexplained |
| [C_ACCTSCHEMA](C_ACCTSCHEMA) | `model_column_missing` | `columns.BackDateDay` | unexplained |
| [C_ACCTSCHEMA](C_ACCTSCHEMA) | `model_column_missing` | `columns.EndDate` | unexplained |
| [C_ACCTSCHEMA](C_ACCTSCHEMA) | `model_column_missing` | `columns.StartDate` | unexplained |
| [C_ACCTSCHEMA_DEFAULT](C_ACCTSCHEMA_DEFAULT) | `mandatory_but_nullable` | `columns.P_RateVariance_Acct.nullable` | unexplained |
| [C_ACCTSCHEMA_ELEMENT](C_ACCTSCHEMA_ELEMENT) | `mandatory_but_nullable` | `columns.C_Element_ID.nullable` | unexplained |
| [C_ACCTSCHEMA_ELEMENT](C_ACCTSCHEMA_ELEMENT) | `mandatory_but_nullable` | `columns.Org_ID.nullable` | unexplained |
| [C_ACCTSCHEMA_ELEMENT](C_ACCTSCHEMA_ELEMENT) | `model_column_missing` | `columns.AD_Column2_ID` | unexplained |
| [C_ACCTSCHEMA_ELEMENT](C_ACCTSCHEMA_ELEMENT) | `model_column_missing` | `columns.A_Asset_ID` | unexplained |
| [C_ACCTSCHEMA_ELEMENT](C_ACCTSCHEMA_ELEMENT) | `model_column_missing` | `columns.C_Charge_ID` | unexplained |
| [C_ACCTSCHEMA_ELEMENT](C_ACCTSCHEMA_ELEMENT) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [C_ACCTSCHEMA_ELEMENT](C_ACCTSCHEMA_ELEMENT) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [C_ACCTSCHEMA_ELEMENT](C_ACCTSCHEMA_ELEMENT) | `model_column_missing` | `columns.C_Employee_ID` | unexplained |
| [C_ACCTSCHEMA_ELEMENT](C_ACCTSCHEMA_ELEMENT) | `model_column_missing` | `columns.M_AttributeSetInstance_ID` | unexplained |
| [C_ACCTSCHEMA_ELEMENT](C_ACCTSCHEMA_ELEMENT) | `model_column_missing` | `columns.M_Warehouse_ID` | unexplained |
| [C_ACTIVITY_TRL](C_ACTIVITY_TRL) | `table_without_model` | `model_class` | unexplained |
| [C_BANKTRANSFER](C_BANKTRANSFER) | `model_column_missing` | `columns.From_DocType_ID` | unexplained |
| [C_BANKTRANSFER](C_BANKTRANSFER) | `model_column_missing` | `columns.To_DocType_ID` | unexplained |
| [C_BPARTNER](C_BPARTNER) | `mandatory_but_nullable` | `columns.SO_CreditLimit.nullable` | unexplained |
| [C_BPARTNER](C_BPARTNER) | `mandatory_but_nullable` | `columns.SO_CreditUsed.nullable` | unexplained |
| [C_BPARTNER_LOCATION](C_BPARTNER_LOCATION) | `mandatory_but_nullable` | `columns.C_Location_ID.nullable` | unexplained |
| [C_BP_BANKACCOUNT](C_BP_BANKACCOUNT) | `mandatory_but_nullable` | `columns.A_Name.nullable` | unexplained |
| [C_BP_CUSTOMER_ACCT](C_BP_CUSTOMER_ACCT) | `mandatory_but_nullable` | `columns.C_Prepayment_Acct.nullable` | unexplained |
| [C_BP_CUSTOMER_ACCT](C_BP_CUSTOMER_ACCT) | `mandatory_but_nullable` | `columns.C_Receivable_Acct.nullable` | unexplained |
| [C_BP_CUSTOMER_ACCT](C_BP_CUSTOMER_ACCT) | `mandatory_but_nullable` | `columns.C_Receivable_Services_Acct.nullable` | unexplained |
| [C_BP_GROUP_ACCT](C_BP_GROUP_ACCT) | `mandatory_but_nullable` | `columns.C_Receivable_Services_Acct.nullable` | unexplained |
| [C_BP_VENDOR_ACCT](C_BP_VENDOR_ACCT) | `mandatory_but_nullable` | `columns.V_Liability_Acct.nullable` | unexplained |
| [C_BP_VENDOR_ACCT](C_BP_VENDOR_ACCT) | `mandatory_but_nullable` | `columns.V_Prepayment_Acct.nullable` | unexplained |
| [C_CAMPAIGN_TRL](C_CAMPAIGN_TRL) | `table_without_model` | `model_class` | unexplained |
| [C_CHARGE](C_CHARGE) | `mandatory_but_nullable` | `columns.C_TaxCategory_ID.nullable` | unexplained |
| [C_CHARGE](C_CHARGE) | `model_column_missing` | `columns.IsExcludedFromDiscount` | unexplained |
| [C_CHARGE_TRL](C_CHARGE_TRL) | `table_without_model` | `model_class` | unexplained |
| [C_COSTCENTER](C_COSTCENTER) | `model_table_missing` | `database_table` | unexplained |
| [C_COUNTRYGROUP_TRL](C_COUNTRYGROUP_TRL) | `table_without_model` | `model_class` | unexplained |
| [C_COUNTRY](C_COUNTRY) | `model_column_missing` | `columns.ISOCountryCodeAlpha3` | unexplained |
| [C_COUNTRY](C_COUNTRY) | `model_column_missing` | `columns.M49Code` | unexplained |
| [C_COUNTRY_TRL](C_COUNTRY_TRL) | `table_without_model` | `model_class` | unexplained |
| [C_CURRENCY](C_CURRENCY) | `mandatory_but_nullable` | `columns.RoundOffFactor.nullable` | unexplained |
| [C_CURRENCY_TRL](C_CURRENCY_TRL) | `table_without_model` | `model_class` | unexplained |
| [C_DEPARTMENT](C_DEPARTMENT) | `model_table_missing` | `database_table` | unexplained |
| [C_DOCTYPECOUNTER](C_DOCTYPECOUNTER) | `mandatory_but_nullable` | `columns.Counter_C_DocType_ID.nullable` | unexplained |
| [C_DOCTYPE](C_DOCTYPE) | `model_column_missing` | `columns.IsAlwaysPosted` | unexplained |
| [C_DOCTYPE](C_DOCTYPE) | `model_column_missing` | `columns.IsCanBeReactivated` | unexplained |
| [C_DOCTYPE_TRL](C_DOCTYPE_TRL) | `table_without_model` | `model_class` | unexplained |
| [C_DUNNINGLEVEL_TRL](C_DUNNINGLEVEL_TRL) | `table_without_model` | `model_class` | unexplained |
| [C_ELEMENTVALUE_TRL](C_ELEMENTVALUE_TRL) | `table_without_model` | `model_class` | unexplained |
| [C_ELEMENT](C_ELEMENT) | `mandatory_but_nullable` | `columns.AD_Tree_ID.nullable` | unexplained |
| [C_GREETING_TRL](C_GREETING_TRL) | `table_without_model` | `model_class` | unexplained |
| [C_INVOICEBATCHLINE](C_INVOICEBATCHLINE) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [C_INVOICEBATCHLINE](C_INVOICEBATCHLINE) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [C_INVOICELINE](C_INVOICELINE) | `mandatory_but_nullable` | `columns.C_Tax_ID.nullable` | unexplained |
| [C_INVOICELINE](C_INVOICELINE) | `mandatory_but_nullable` | `columns.M_AttributeSetInstance_ID.nullable` | unexplained |
| [C_INVOICELINE](C_INVOICELINE) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [C_INVOICELINE](C_INVOICELINE) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [C_INVOICELINE](C_INVOICELINE) | `model_column_missing` | `columns.C_Employee_ID` | unexplained |
| [C_INVOICESCHEDULE](C_INVOICESCHEDULE) | `mandatory_but_nullable` | `columns.Amt.nullable` | unexplained |
| [C_INVOICESCHEDULE](C_INVOICESCHEDULE) | `mandatory_but_nullable` | `columns.InvoiceDay.nullable` | unexplained |
| [C_INVOICESCHEDULE](C_INVOICESCHEDULE) | `mandatory_but_nullable` | `columns.InvoiceWeekDay.nullable` | unexplained |
| [C_INVOICE](C_INVOICE) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [C_INVOICE](C_INVOICE) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [C_INVOICE](C_INVOICE) | `model_column_missing` | `columns.C_Employee_ID` | unexplained |
| [C_LANDEDCOST](C_LANDEDCOST) | `model_column_missing` | `columns.Qty` | unexplained |
| [C_ORDERLINE](C_ORDERLINE) | `mandatory_but_nullable` | `columns.C_BPartner_Location_ID.nullable` | unexplained |
| [C_ORDERLINE](C_ORDERLINE) | `mandatory_but_nullable` | `columns.M_AttributeSetInstance_ID.nullable` | unexplained |
| [C_ORDERLINE](C_ORDERLINE) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [C_ORDERLINE](C_ORDERLINE) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [C_ORDER](C_ORDER) | `mandatory_but_nullable` | `columns.DatePromised.nullable` | unexplained |
| [C_ORDER](C_ORDER) | `mandatory_but_nullable` | `columns.FreightAmt.nullable` | unexplained |
| [C_ORDER](C_ORDER) | `mandatory_but_nullable` | `columns.SalesRep_ID.nullable` | unexplained |
| [C_ORDER](C_ORDER) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [C_ORDER](C_ORDER) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [C_PAYMENTBATCH](C_PAYMENTBATCH) | `mandatory_but_nullable` | `columns.C_PaymentProcessor_ID.nullable` | unexplained |
| [C_PAYMENTPROCESSOR](C_PAYMENTPROCESSOR) | `mandatory_but_nullable` | `columns.HostAddress.nullable` | unexplained |
| [C_PAYMENTPROCESSOR](C_PAYMENTPROCESSOR) | `mandatory_but_nullable` | `columns.HostPort.nullable` | unexplained |
| [C_PAYMENTTERM_TRL](C_PAYMENTTERM_TRL) | `table_without_model` | `model_class` | unexplained |
| [C_PAYMENTTRANSACTION](C_PAYMENTTRANSACTION) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [C_PAYMENTTRANSACTION](C_PAYMENTTRANSACTION) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [C_PAYMENT](C_PAYMENT) | `mandatory_but_nullable` | `columns.C_BPartner_ID.nullable` | unexplained |
| [C_PAYMENT](C_PAYMENT) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [C_PAYMENT](C_PAYMENT) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [C_PAYMENT](C_PAYMENT) | `model_column_missing` | `columns.C_Employee_ID` | unexplained |
| [C_PAYSELECTION](C_PAYSELECTION) | `mandatory_but_nullable` | `columns.Processing.nullable` | unexplained |
| [C_PROJECTISSUE](C_PROJECTISSUE) | `mandatory_but_nullable` | `columns.M_AttributeSetInstance_ID.nullable` | unexplained |
| [C_PROJECTPHASE](C_PROJECTPHASE) | `mandatory_but_nullable` | `columns.ProjInvoiceRule.nullable` | unexplained |
| [C_PROJECTTASK](C_PROJECTTASK) | `mandatory_but_nullable` | `columns.ProjInvoiceRule.nullable` | unexplained |
| [C_RECURRING](C_RECURRING) | `mandatory_but_nullable` | `columns.DateNextRun.nullable` | unexplained |
| [C_REGION_TRL](C_REGION_TRL) | `table_without_model` | `model_class` | unexplained |
| [C_REVENUERECOGNITION](C_REVENUERECOGNITION) | `mandatory_but_nullable` | `columns.RecognitionFrequency.nullable` | unexplained |
| [C_RFQLINE](C_RFQLINE) | `mandatory_but_nullable` | `columns.M_AttributeSetInstance_ID.nullable` | unexplained |
| [C_SALESREGION_TRL](C_SALESREGION_TRL) | `table_without_model` | `model_class` | unexplained |
| [C_SALESSTAGE_TRL](C_SALESSTAGE_TRL) | `table_without_model` | `model_class` | unexplained |
| [C_TAXCATEGORY_TRL](C_TAXCATEGORY_TRL) | `table_without_model` | `model_class` | unexplained |
| [C_TAX_TRL](C_TAX_TRL) | `table_without_model` | `model_class` | unexplained |
| [C_UOM_TRL](C_UOM_TRL) | `table_without_model` | `model_class` | unexplained |
| [C_WITHHOLDING](C_WITHHOLDING) | `mandatory_but_nullable` | `columns.Beneficiary.nullable` | unexplained |
| [DBREPLICASYNCVERIFIER](DBREPLICASYNCVERIFIER) | `table_without_model` | `model_class` | unexplained |
| [EXP_FORMATLINE](EXP_FORMATLINE) | `mandatory_but_nullable` | `columns.AD_Column_ID.nullable` | unexplained |
| [FACT_ACCT](FACT_ACCT) | `mandatory_but_nullable` | `columns.C_Period_ID.nullable` | unexplained |
| [FACT_ACCT](FACT_ACCT) | `mandatory_but_nullable` | `columns.GL_Category_ID.nullable` | unexplained |
| [FACT_ACCT](FACT_ACCT) | `model_column_missing` | `columns.C_Charge_ID` | unexplained |
| [FACT_ACCT](FACT_ACCT) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [FACT_ACCT](FACT_ACCT) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [FACT_ACCT](FACT_ACCT) | `model_column_missing` | `columns.C_Employee_ID` | unexplained |
| [FACT_ACCT](FACT_ACCT) | `model_column_missing` | `columns.CustomFieldText1` | unexplained |
| [FACT_ACCT](FACT_ACCT) | `model_column_missing` | `columns.CustomFieldText2` | unexplained |
| [FACT_ACCT](FACT_ACCT) | `model_column_missing` | `columns.CustomFieldText3` | unexplained |
| [FACT_ACCT](FACT_ACCT) | `model_column_missing` | `columns.CustomFieldText4` | unexplained |
| [FACT_ACCT](FACT_ACCT) | `model_column_missing` | `columns.M_AttributeSetInstance_ID` | unexplained |
| [FACT_ACCT](FACT_ACCT) | `model_column_missing` | `columns.M_Warehouse_ID` | unexplained |
| [FACT_ACCT_SUMMARY](FACT_ACCT_SUMMARY) | `model_column_missing` | `columns.A_Asset_ID` | unexplained |
| [FACT_ACCT_SUMMARY](FACT_ACCT_SUMMARY) | `model_column_missing` | `columns.C_Charge_ID` | unexplained |
| [FACT_ACCT_SUMMARY](FACT_ACCT_SUMMARY) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [FACT_ACCT_SUMMARY](FACT_ACCT_SUMMARY) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [FACT_ACCT_SUMMARY](FACT_ACCT_SUMMARY) | `model_column_missing` | `columns.C_Employee_ID` | unexplained |
| [FACT_ACCT_SUMMARY](FACT_ACCT_SUMMARY) | `model_column_missing` | `columns.CustomFieldText1` | unexplained |
| [FACT_ACCT_SUMMARY](FACT_ACCT_SUMMARY) | `model_column_missing` | `columns.CustomFieldText2` | unexplained |
| [FACT_ACCT_SUMMARY](FACT_ACCT_SUMMARY) | `model_column_missing` | `columns.CustomFieldText3` | unexplained |
| [FACT_ACCT_SUMMARY](FACT_ACCT_SUMMARY) | `model_column_missing` | `columns.CustomFieldText4` | unexplained |
| [FACT_ACCT_SUMMARY](FACT_ACCT_SUMMARY) | `model_column_missing` | `columns.M_AttributeSetInstance_ID` | unexplained |
| [FACT_ACCT_SUMMARY](FACT_ACCT_SUMMARY) | `model_column_missing` | `columns.M_Warehouse_ID` | unexplained |
| [GL_CATEGORY_TRL](GL_CATEGORY_TRL) | `table_without_model` | `model_class` | unexplained |
| [GL_DISTRIBUTIONLINE](GL_DISTRIBUTIONLINE) | `model_column_missing` | `columns.A_Asset_ID` | unexplained |
| [GL_DISTRIBUTIONLINE](GL_DISTRIBUTIONLINE) | `model_column_missing` | `columns.C_Charge_ID` | unexplained |
| [GL_DISTRIBUTIONLINE](GL_DISTRIBUTIONLINE) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [GL_DISTRIBUTIONLINE](GL_DISTRIBUTIONLINE) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [GL_DISTRIBUTIONLINE](GL_DISTRIBUTIONLINE) | `model_column_missing` | `columns.C_Employee_ID` | unexplained |
| [GL_DISTRIBUTIONLINE](GL_DISTRIBUTIONLINE) | `model_column_missing` | `columns.M_AttributeSetInstance_ID` | unexplained |
| [GL_DISTRIBUTIONLINE](GL_DISTRIBUTIONLINE) | `model_column_missing` | `columns.M_Warehouse_ID` | unexplained |
| [GL_DISTRIBUTIONLINE](GL_DISTRIBUTIONLINE) | `model_column_missing` | `columns.OverwriteAsset` | unexplained |
| [GL_DISTRIBUTIONLINE](GL_DISTRIBUTIONLINE) | `model_column_missing` | `columns.OverwriteAttributeSetInstance` | unexplained |
| [GL_DISTRIBUTIONLINE](GL_DISTRIBUTIONLINE) | `model_column_missing` | `columns.OverwriteCharge` | unexplained |
| [GL_DISTRIBUTIONLINE](GL_DISTRIBUTIONLINE) | `model_column_missing` | `columns.OverwriteCostCenter` | unexplained |
| [GL_DISTRIBUTIONLINE](GL_DISTRIBUTIONLINE) | `model_column_missing` | `columns.OverwriteDepartment` | unexplained |
| [GL_DISTRIBUTIONLINE](GL_DISTRIBUTIONLINE) | `model_column_missing` | `columns.OverwriteEmployee` | unexplained |
| [GL_DISTRIBUTIONLINE](GL_DISTRIBUTIONLINE) | `model_column_missing` | `columns.OverwriteWarehouse` | unexplained |
| [GL_DISTRIBUTION](GL_DISTRIBUTION) | `model_column_missing` | `columns.A_Asset_ID` | unexplained |
| [GL_DISTRIBUTION](GL_DISTRIBUTION) | `model_column_missing` | `columns.AnyAsset` | unexplained |
| [GL_DISTRIBUTION](GL_DISTRIBUTION) | `model_column_missing` | `columns.AnyAttributeSetInstance` | unexplained |
| [GL_DISTRIBUTION](GL_DISTRIBUTION) | `model_column_missing` | `columns.AnyCharge` | unexplained |
| [GL_DISTRIBUTION](GL_DISTRIBUTION) | `model_column_missing` | `columns.AnyCostCenter` | unexplained |
| [GL_DISTRIBUTION](GL_DISTRIBUTION) | `model_column_missing` | `columns.AnyDepartment` | unexplained |
| [GL_DISTRIBUTION](GL_DISTRIBUTION) | `model_column_missing` | `columns.AnyEmployee` | unexplained |
| [GL_DISTRIBUTION](GL_DISTRIBUTION) | `model_column_missing` | `columns.AnyWarehouse` | unexplained |
| [GL_DISTRIBUTION](GL_DISTRIBUTION) | `model_column_missing` | `columns.C_Charge_ID` | unexplained |
| [GL_DISTRIBUTION](GL_DISTRIBUTION) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [GL_DISTRIBUTION](GL_DISTRIBUTION) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [GL_DISTRIBUTION](GL_DISTRIBUTION) | `model_column_missing` | `columns.C_Employee_ID` | unexplained |
| [GL_DISTRIBUTION](GL_DISTRIBUTION) | `model_column_missing` | `columns.M_AttributeSetInstance_ID` | unexplained |
| [GL_DISTRIBUTION](GL_DISTRIBUTION) | `model_column_missing` | `columns.M_Warehouse_ID` | unexplained |
| [GL_JOURNALLINE](GL_JOURNALLINE) | `model_column_missing` | `columns.C_Charge_ID` | unexplained |
| [GL_JOURNALLINE](GL_JOURNALLINE) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [GL_JOURNALLINE](GL_JOURNALLINE) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [GL_JOURNALLINE](GL_JOURNALLINE) | `model_column_missing` | `columns.C_Employee_ID` | unexplained |
| [GL_JOURNALLINE](GL_JOURNALLINE) | `model_column_missing` | `columns.C_Tax_ID` | unexplained |
| [GL_JOURNALLINE](GL_JOURNALLINE) | `model_column_missing` | `columns.M_AttributeSetInstance_ID` | unexplained |
| [GL_JOURNALLINE](GL_JOURNALLINE) | `model_column_missing` | `columns.M_Warehouse_ID` | unexplained |
| [GL_JOURNAL](GL_JOURNAL) | `mandatory_but_nullable` | `columns.C_Currency_ID.nullable` | unexplained |
| [JAVA$CLASS$MD5$TABLE](JAVA$CLASS$MD5$TABLE) | `table_without_model` | `model_class` | unexplained |
| [K_CATEGORYVALUE](K_CATEGORYVALUE) | `table_without_model` | `model_class` | unexplained |
| [K_CATEGORY](K_CATEGORY) | `table_without_model` | `model_class` | unexplained |
| [K_COMMENT](K_COMMENT) | `table_without_model` | `model_class` | unexplained |
| [K_ENTRYCATEGORY](K_ENTRYCATEGORY) | `table_without_model` | `model_class` | unexplained |
| [K_ENTRYRELATED](K_ENTRYRELATED) | `table_without_model` | `model_class` | unexplained |
| [K_ENTRY](K_ENTRY) | `table_without_model` | `model_class` | unexplained |
| [K_INDEXSTOP](K_INDEXSTOP) | `table_without_model` | `model_class` | unexplained |
| [K_INDEX](K_INDEX) | `table_without_model` | `model_class` | unexplained |
| [K_SOURCE](K_SOURCE) | `table_without_model` | `model_class` | unexplained |
| [K_SYNONYM](K_SYNONYM) | `table_without_model` | `model_class` | unexplained |
| [K_TOPIC](K_TOPIC) | `table_without_model` | `model_class` | unexplained |
| [K_TYPE](K_TYPE) | `table_without_model` | `model_class` | unexplained |
| [M_ATTRIBUTESETINSTANCE](M_ATTRIBUTESETINSTANCE) | `mandatory_but_nullable` | `columns.M_AttributeSet_ID.nullable` | unexplained |
| [M_ATTRIBUTESET](M_ATTRIBUTESET) | `mandatory_but_nullable` | `columns.M_AttributeSet_Type.nullable` | unexplained |
| [M_ATTRIBUTESET](M_ATTRIBUTESET) | `model_column_missing` | `columns.EntityType` | unexplained |
| [M_ATTRIBUTEUSE](M_ATTRIBUTEUSE) | `model_column_missing` | `columns.DefaultValue` | unexplained |
| [M_ATTRIBUTEUSE](M_ATTRIBUTEUSE) | `model_column_missing` | `columns.EntityType` | unexplained |
| [M_ATTRIBUTEVALUE](M_ATTRIBUTEVALUE) | `model_column_missing` | `columns.EntityType` | unexplained |
| [M_ATTRIBUTE](M_ATTRIBUTE) | `model_column_missing` | `columns.DefaultValue` | unexplained |
| [M_ATTRIBUTE](M_ATTRIBUTE) | `model_column_missing` | `columns.EntityType` | unexplained |
| [M_BOMPRODUCT](M_BOMPRODUCT) | `table_without_model` | `model_class` | unexplained |
| [M_BOM](M_BOM) | `table_without_model` | `model_class` | unexplained |
| [M_COSTDETAIL](M_COSTDETAIL) | `model_column_missing` | `columns.BackDateProcessedOn` | unexplained |
| [M_COSTDETAIL](M_COSTDETAIL) | `model_column_missing` | `columns.DateAcct` | unexplained |
| [M_COSTDETAIL](M_COSTDETAIL) | `model_column_missing` | `columns.IsBackDate` | unexplained |
| [M_COSTDETAIL](M_COSTDETAIL) | `model_column_missing` | `columns.Ref_CostDetail_ID` | unexplained |
| [M_COSTHISTORY](M_COSTHISTORY) | `model_column_missing` | `columns.BackDateProcessedOn` | unexplained |
| [M_COSTHISTORY](M_COSTHISTORY) | `model_column_missing` | `columns.DateAcct` | unexplained |
| [M_COSTHISTORY](M_COSTHISTORY) | `model_column_missing` | `columns.IsBackDate` | unexplained |
| [M_COST](M_COST) | `mandatory_but_nullable` | `columns.CurrentCostPriceLL.nullable` | unexplained |
| [M_COST](M_COST) | `mandatory_but_nullable` | `columns.FutureCostPrice.nullable` | unexplained |
| [M_EDI](M_EDI) | `table_without_model` | `model_class` | unexplained |
| [M_EDI_INFO](M_EDI_INFO) | `table_without_model` | `model_class` | unexplained |
| [M_INOUTLINE](M_INOUTLINE) | `mandatory_but_nullable` | `columns.M_AttributeSetInstance_ID.nullable` | unexplained |
| [M_INOUTLINE](M_INOUTLINE) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [M_INOUTLINE](M_INOUTLINE) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [M_INOUT](M_INOUT) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [M_INOUT](M_INOUT) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [M_INVENTORYLINE](M_INVENTORYLINE) | `mandatory_but_nullable` | `columns.M_AttributeSetInstance_ID.nullable` | unexplained |
| [M_INVENTORYLINE](M_INVENTORYLINE) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [M_INVENTORYLINE](M_INVENTORYLINE) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [M_INVENTORYLINE](M_INVENTORYLINE) | `model_column_missing` | `columns.C_UOM_ID` | unexplained |
| [M_INVENTORYLINE](M_INVENTORYLINE) | `model_column_missing` | `columns.QtyEntered` | unexplained |
| [M_INVENTORY](M_INVENTORY) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [M_INVENTORY](M_INVENTORY) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [M_LOCATOR](M_LOCATOR) | `mandatory_but_nullable` | `columns.X.nullable` | unexplained |
| [M_LOCATOR](M_LOCATOR) | `mandatory_but_nullable` | `columns.Y.nullable` | unexplained |
| [M_LOCATOR](M_LOCATOR) | `mandatory_but_nullable` | `columns.Z.nullable` | unexplained |
| [M_MATCHINV](M_MATCHINV) | `mandatory_but_nullable` | `columns.DateAcct.nullable` | unexplained |
| [M_MATCHINV](M_MATCHINV) | `mandatory_but_nullable` | `columns.M_Product_ID.nullable` | unexplained |
| [M_MATCHPO](M_MATCHPO) | `mandatory_but_nullable` | `columns.DateAcct.nullable` | unexplained |
| [M_MATCHPO](M_MATCHPO) | `mandatory_but_nullable` | `columns.M_InOutLine_ID.nullable` | unexplained |
| [M_MATCHPO](M_MATCHPO) | `mandatory_but_nullable` | `columns.M_Product_ID.nullable` | unexplained |
| [M_MOVEMENTLINE](M_MOVEMENTLINE) | `mandatory_but_nullable` | `columns.Line.nullable` | unexplained |
| [M_MOVEMENTLINE](M_MOVEMENTLINE) | `mandatory_but_nullable` | `columns.TargetQty.nullable` | unexplained |
| [M_MOVEMENTLINE](M_MOVEMENTLINE) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [M_MOVEMENTLINE](M_MOVEMENTLINE) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [M_MOVEMENTLINE](M_MOVEMENTLINE) | `model_column_missing` | `columns.C_UOM_ID` | unexplained |
| [M_MOVEMENTLINE](M_MOVEMENTLINE) | `model_column_missing` | `columns.QtyEntered` | unexplained |
| [M_MOVEMENT](M_MOVEMENT) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [M_MOVEMENT](M_MOVEMENT) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [M_PRICELIST_TRL](M_PRICELIST_TRL) | `table_without_model` | `model_class` | unexplained |
| [M_PRICELIST_VERSION_TRL](M_PRICELIST_VERSION_TRL) | `table_without_model` | `model_class` | unexplained |
| [M_PRODUCTIONLINE](M_PRODUCTIONLINE) | `mandatory_but_nullable` | `columns.M_AttributeSetInstance_ID.nullable` | unexplained |
| [M_PRODUCTIONLINE](M_PRODUCTIONLINE) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [M_PRODUCTIONLINE](M_PRODUCTIONLINE) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [M_PRODUCTION](M_PRODUCTION) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [M_PRODUCTION](M_PRODUCTION) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [M_PRODUCT](M_PRODUCT) | `mandatory_but_nullable` | `columns.IsPhantom.nullable` | unexplained |
| [M_PRODUCT](M_PRODUCT) | `mandatory_but_nullable` | `columns.M_AttributeSetInstance_ID.nullable` | unexplained |
| [M_PRODUCT](M_PRODUCT) | `model_column_missing` | `columns.IsBOMPriceOverride` | unexplained |
| [M_PRODUCT_ACCT](M_PRODUCT_ACCT) | `mandatory_but_nullable` | `columns.P_CostAdjustment_Acct.nullable` | unexplained |
| [M_PRODUCT_ACCT](M_PRODUCT_ACCT) | `mandatory_but_nullable` | `columns.P_InventoryClearing_Acct.nullable` | unexplained |
| [M_PRODUCT_ACCT](M_PRODUCT_ACCT) | `mandatory_but_nullable` | `columns.P_RateVariance_Acct.nullable` | unexplained |
| [M_PRODUCT_BOM_OLD](M_PRODUCT_BOM_OLD) | `table_without_model` | `model_class` | unexplained |
| [M_PRODUCT_CATEGORY_ACCT](M_PRODUCT_CATEGORY_ACCT) | `mandatory_but_nullable` | `columns.P_CostAdjustment_Acct.nullable` | unexplained |
| [M_PRODUCT_CATEGORY_ACCT](M_PRODUCT_CATEGORY_ACCT) | `mandatory_but_nullable` | `columns.P_InventoryClearing_Acct.nullable` | unexplained |
| [M_PRODUCT_CATEGORY_ACCT](M_PRODUCT_CATEGORY_ACCT) | `mandatory_but_nullable` | `columns.P_RateVariance_Acct.nullable` | unexplained |
| [M_PRODUCT_CATEGORY_TRL](M_PRODUCT_CATEGORY_TRL) | `table_without_model` | `model_class` | unexplained |
| [M_PRODUCT_TRL](M_PRODUCT_TRL) | `table_without_model` | `model_class` | unexplained |
| [M_PROMOTIONDISTRIBUTION](M_PROMOTIONDISTRIBUTION) | `table_without_model` | `model_class` | unexplained |
| [M_PROMOTIONGROUPLINE](M_PROMOTIONGROUPLINE) | `table_without_model` | `model_class` | unexplained |
| [M_PROMOTIONGROUP](M_PROMOTIONGROUP) | `table_without_model` | `model_class` | unexplained |
| [M_PROMOTIONLINE](M_PROMOTIONLINE) | `table_without_model` | `model_class` | unexplained |
| [M_PROMOTIONPRECONDITION](M_PROMOTIONPRECONDITION) | `table_without_model` | `model_class` | unexplained |
| [M_PROMOTIONREWARD](M_PROMOTIONREWARD) | `table_without_model` | `model_class` | unexplained |
| [M_PROMOTION](M_PROMOTION) | `table_without_model` | `model_class` | unexplained |
| [M_RMALINE](M_RMALINE) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [M_RMALINE](M_RMALINE) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [M_RMA](M_RMA) | `mandatory_but_nullable` | `columns.M_RMAType_ID.nullable` | unexplained |
| [M_SUBSTITUTE](M_SUBSTITUTE) | `mandatory_but_nullable` | `columns.Name.nullable` | unexplained |
| [M_WAREHOUSE](M_WAREHOUSE) | `model_column_missing` | `columns.IsDisableInventoryPopup` | unexplained |
| [PA_DASHBOARDCONTENT_TRL](PA_DASHBOARDCONTENT_TRL) | `table_without_model` | `model_class` | unexplained |
| [PA_DOCUMENTSTATUS](PA_DOCUMENTSTATUS) | `model_column_missing` | `columns.AD_FieldGroup_ID` | unexplained |
| [PA_DOCUMENTSTATUS](PA_DOCUMENTSTATUS) | `model_column_missing` | `columns.AD_InfoWindow_ID` | unexplained |
| [PA_DOCUMENTSTATUS](PA_DOCUMENTSTATUS) | `model_column_missing` | `columns.AD_Process_ID` | unexplained |
| [PA_DOCUMENTSTATUS](PA_DOCUMENTSTATUS) | `model_column_missing` | `columns.Help` | unexplained |
| [PA_DOCUMENTSTATUS](PA_DOCUMENTSTATUS) | `model_column_missing` | `columns.IsHideWhenZero` | unexplained |
| [PA_DOCUMENTSTATUS](PA_DOCUMENTSTATUS) | `model_column_missing` | `columns.Name_PrintColorZero_ID` | unexplained |
| [PA_DOCUMENTSTATUS_TRL](PA_DOCUMENTSTATUS_TRL) | `table_without_model` | `model_class` | unexplained |
| [PA_GOAL](PA_GOAL) | `mandatory_but_nullable` | `columns.GoalPerformance.nullable` | unexplained |
| [PA_GOAL](PA_GOAL) | `mandatory_but_nullable` | `columns.MeasureActual.nullable` | unexplained |
| [PA_GOAL](PA_GOAL) | `mandatory_but_nullable` | `columns.RelativeWeight.nullable` | unexplained |
| [PA_REPORTCOLUMN_TRL](PA_REPORTCOLUMN_TRL) | `table_without_model` | `model_class` | unexplained |
| [PA_REPORTLINE_TRL](PA_REPORTLINE_TRL) | `table_without_model` | `model_class` | unexplained |
| [PP_ORDER](PP_ORDER) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [PP_ORDER](PP_ORDER) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [PP_ORDER_BOMLINE_TRL](PP_ORDER_BOMLINE_TRL) | `table_without_model` | `model_class` | unexplained |
| [PP_ORDER_BOM_TRL](PP_ORDER_BOM_TRL) | `table_without_model` | `model_class` | unexplained |
| [PP_ORDER_NODE_TRL](PP_ORDER_NODE_TRL) | `table_without_model` | `model_class` | unexplained |
| [PP_ORDER_WORKFLOW](PP_ORDER_WORKFLOW) | `mandatory_but_nullable` | `columns.Cost.nullable` | unexplained |
| [PP_ORDER_WORKFLOW_TRL](PP_ORDER_WORKFLOW_TRL) | `table_without_model` | `model_class` | unexplained |
| [PP_PRODUCT_BOMLINE_TRL](PP_PRODUCT_BOMLINE_TRL) | `table_without_model` | `model_class` | unexplained |
| [PP_PRODUCT_BOM_TRL](PP_PRODUCT_BOM_TRL) | `table_without_model` | `model_class` | unexplained |
| [PP_WF_NODE_ASSET](PP_WF_NODE_ASSET) | `duplicate_definition` | `columns` | unexplained |
| [R_ISSUESOURCE](R_ISSUESOURCE) | `table_without_model` | `model_class` | unexplained |
| [R_MAILTEXT](R_MAILTEXT) | `mandatory_but_nullable` | `columns.MailText.nullable` | unexplained |
| [R_MAILTEXT_TRL](R_MAILTEXT_TRL) | `table_without_model` | `model_class` | unexplained |
| [R_REQUEST](R_REQUEST) | `model_column_missing` | `columns.C_CostCenter_ID` | unexplained |
| [R_REQUEST](R_REQUEST) | `model_column_missing` | `columns.C_Department_ID` | unexplained |
| [SSO_PRINCIPALCONFIG](SSO_PRINCIPALCONFIG) | `model_column_missing` | `columns.SSO_LoginButtonImage_ID` | unexplained |
| [S_TIMEEXPENSELINE](S_TIMEEXPENSELINE) | `mandatory_but_nullable` | `columns.DateExpense.nullable` | unexplained |
| [TESTUU_TRL](TESTUU_TRL) | `table_without_model` | `model_class` | unexplained |
| [T_FACT_ACCT_HISTORY](T_FACT_ACCT_HISTORY) | `model_table_missing` | `database_table` | unexplained |
| [U_BLACKLISTCHEQUE](U_BLACKLISTCHEQUE) | `table_without_model` | `model_class` | unexplained |
| [W_ADVERTISEMENT](W_ADVERTISEMENT) | `table_without_model` | `model_class` | unexplained |
| [W_BASKETLINE](W_BASKETLINE) | `table_without_model` | `model_class` | unexplained |
| [W_BASKET](W_BASKET) | `table_without_model` | `model_class` | unexplained |
| [W_CLICKCOUNT](W_CLICKCOUNT) | `table_without_model` | `model_class` | unexplained |
| [W_CLICK](W_CLICK) | `table_without_model` | `model_class` | unexplained |
| [W_COUNTERCOUNT](W_COUNTERCOUNT) | `table_without_model` | `model_class` | unexplained |
| [W_COUNTER](W_COUNTER) | `table_without_model` | `model_class` | unexplained |
| [W_MAILMSG](W_MAILMSG) | `table_without_model` | `model_class` | unexplained |
| [W_MAILMSG_TRL](W_MAILMSG_TRL) | `table_without_model` | `model_class` | unexplained |
| [W_STORE](W_STORE) | `table_without_model` | `model_class` | unexplained |
| [W_STORE_TRL](W_STORE_TRL) | `table_without_model` | `model_class` | unexplained |
| `AD_COLUMN_SYNC` | `routine_text_differs` | `text` | unexplained |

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
| `no_updated_column` | deleted_by_app, deleted_by_users, deleted_by_cascade | 1 |
| `no_updated_column` | deleted_by_users, deleted_by_cascade | 1 |
| `no_updated_column` | never_deleted_in_code | 3 |
| `po_only` | deleted_by_app | 3 |
| `po_only` | deleted_by_app, deleted_by_cascade | 4 |
| `po_only` | deleted_by_app, deleted_by_users | 24 |
| `po_only` | deleted_by_app, deleted_by_users, deleted_by_cascade | 18 |
| `po_only` | deleted_by_cascade | 52 |
| `po_only` | deleted_by_users | 434 |
| `po_only` | deleted_by_users, deleted_by_cascade | 127 |
| `po_only` | deleted_by_users, purged | 1 |
| `po_only` | never_deleted_in_code | 3 |
| `po_only` | soft_delete_only | 46 |
| `raw_sql_sets_updated` | deleted_by_app, deleted_by_users, deleted_by_cascade | 2 |
| `raw_sql_sets_updated` | deleted_by_cascade | 2 |
| `raw_sql_sets_updated` | deleted_by_users, deleted_by_cascade | 2 |
| `raw_sql_sets_updated` | soft_delete_only | 1 |
| `raw_sql_skips_updated` | deleted_by_app | 2 |
| `raw_sql_skips_updated` | deleted_by_app, deleted_by_cascade | 2 |
| `raw_sql_skips_updated` | deleted_by_app, deleted_by_users | 10 |
| `raw_sql_skips_updated` | deleted_by_app, deleted_by_users, deleted_by_cascade | 17 |
| `raw_sql_skips_updated` | deleted_by_app, purged | 2 |
| `raw_sql_skips_updated` | deleted_by_cascade | 13 |
| `raw_sql_skips_updated` | deleted_by_users | 35 |
| `raw_sql_skips_updated` | deleted_by_users, deleted_by_cascade | 37 |
| `raw_sql_skips_updated` | deleted_by_users, purged | 2 |
| `raw_sql_skips_updated` | soft_delete_only | 6 |
