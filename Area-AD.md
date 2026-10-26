<!-- ekos-docs:managed -->
# Area AD

260 table(s), 252 in scope.

```mermaid
erDiagram
  AD_CLIENT ||--o{ AD_COLUMN : ""
  AD_CLIENT ||--o{ AD_FIELD : ""
  AD_CLIENT ||--o{ AD_LANGUAGE : ""
  AD_CLIENT ||--o{ AD_MENU : ""
  AD_CLIENT ||--o{ AD_MESSAGE : ""
  AD_CLIENT ||--o{ AD_ORG : ""
  AD_CLIENT ||--o{ AD_REFERENCE : ""
  AD_CLIENT ||--o{ AD_ROLE : ""
  AD_CLIENT ||--o{ AD_TAB : ""
  AD_CLIENT ||--o{ AD_TABLE : ""
  AD_CLIENT ||--o{ AD_TASK : ""
  AD_CLIENT ||--o{ AD_USER : ""
  AD_CLIENT ||--o{ AD_VAL_RULE : ""
  AD_CLIENT ||--o{ AD_WF_NODE : ""
  AD_CLIENT ||--o{ AD_WF_PROCESS : ""
  AD_CLIENT ||--o{ AD_WINDOW : ""
  AD_CLIENT ||--o{ AD_WORKFLOW : ""
  AD_COLUMN ||--o{ AD_FIELD : ""
  AD_COLUMN ||--o{ AD_TAB : ""
  AD_COLUMN ||--o{ AD_TREE : ""
  AD_COLUMN ||--o{ AD_WF_NODE : ""
  AD_ENTITYTYPE ||--o{ AD_COLUMN : ""
  AD_ENTITYTYPE ||--o{ AD_FIELD : ""
  AD_ENTITYTYPE ||--o{ AD_FORM : ""
  AD_ENTITYTYPE ||--o{ AD_IMAGE : ""
  AD_ENTITYTYPE ||--o{ AD_INFOCOLUMN : ""
  AD_ENTITYTYPE ||--o{ AD_INFOWINDOW : ""
  AD_ENTITYTYPE ||--o{ AD_MENU : ""
  AD_ENTITYTYPE ||--o{ AD_MESSAGE : ""
  AD_ENTITYTYPE ||--o{ AD_PACKAGE_EXP_DETAIL : ""
  AD_ENTITYTYPE ||--o{ AD_PROCESS : ""
  AD_ENTITYTYPE ||--o{ AD_PROCESS_PARA : ""
  AD_ENTITYTYPE ||--o{ AD_REFERENCE : ""
  AD_ENTITYTYPE ||--o{ AD_STYLE : ""
  AD_ENTITYTYPE ||--o{ AD_TAB : ""
  AD_ENTITYTYPE ||--o{ AD_TABLE : ""
  AD_ENTITYTYPE ||--o{ AD_TASK : ""
  AD_ENTITYTYPE ||--o{ AD_VAL_RULE : ""
  AD_ENTITYTYPE ||--o{ AD_WF_NODE : ""
  AD_ENTITYTYPE ||--o{ AD_WINDOW : ""
  AD_ENTITYTYPE ||--o{ AD_WORKFLOW : ""
  AD_FORM ||--o{ AD_MENU : ""
  AD_FORM ||--o{ AD_PACKAGE_EXP_COMMON : ""
  AD_FORM ||--o{ AD_PACKAGE_EXP_DETAIL : ""
  AD_FORM ||--o{ AD_PROCESS : ""
  AD_FORM ||--o{ AD_WF_NODE : ""
  AD_IMAGE ||--o{ AD_TAB : ""
  AD_IMAGE ||--o{ AD_USER : ""
  AD_IMAGE ||--o{ AD_WF_NODE : ""
  AD_IMAGE ||--o{ AD_WINDOW : ""
  AD_INFOWINDOW ||--o{ AD_COLUMN : ""
  AD_INFOWINDOW ||--o{ AD_INFOCOLUMN : ""
  AD_INFOWINDOW ||--o{ AD_MENU : ""
  AD_INFOWINDOW ||--o{ AD_PACKAGE_EXP_DETAIL : ""
  AD_INFOWINDOW ||--o{ AD_WF_NODE : ""
  AD_LANGUAGE ||--o{ AD_CLIENT : ""
  AD_MENU ||--o{ AD_PACKAGE_EXP_COMMON : ""
  AD_MENU ||--o{ AD_PACKAGE_EXP_DETAIL : ""
  AD_MESSAGE ||--o{ AD_COLUMN : ""
  AD_MESSAGE ||--o{ AD_PACKAGE_EXP_DETAIL : ""
  AD_MESSAGE ||--o{ AD_WF_PROCESS : ""
  AD_ORG ||--o{ AD_COLUMN : ""
  AD_ORG ||--o{ AD_FIELD : ""
  AD_ORG ||--o{ AD_LANGUAGE : ""
  AD_ORG ||--o{ AD_MENU : ""
  AD_ORG ||--o{ AD_MESSAGE : ""
  AD_ORG ||--o{ AD_REFERENCE : ""
  AD_ORG ||--o{ AD_ROLE : ""
  AD_ORG ||--o{ AD_TAB : ""
  AD_ORG ||--o{ AD_TABLE : ""
  AD_ORG ||--o{ AD_TASK : ""
  AD_ORG ||--o{ AD_USER : ""
  AD_ORG ||--o{ AD_VAL_RULE : ""
  AD_ORG ||--o{ AD_WF_NODE : ""
  AD_ORG ||--o{ AD_WF_PROCESS : ""
  AD_ORG ||--o{ AD_WINDOW : ""
  AD_ORG ||--o{ AD_WORKFLOW : ""
  AD_PRINTFORMAT ||--o{ AD_PACKAGE_EXP_DETAIL : ""
  AD_PRINTFORMAT ||--o{ AD_PROCESS : ""
  AD_PROCESS ||--o{ AD_COLUMN : ""
  AD_PROCESS ||--o{ AD_INFOWINDOW : ""
  AD_PROCESS ||--o{ AD_MENU : ""
  AD_PROCESS ||--o{ AD_PACKAGE_EXP_COMMON : ""
  AD_PROCESS ||--o{ AD_PACKAGE_EXP_DETAIL : ""
  AD_PROCESS ||--o{ AD_PRINTFORMAT : ""
  AD_PROCESS ||--o{ AD_PROCESS_PARA : ""
  AD_PROCESS ||--o{ AD_TAB : ""
  AD_PROCESS ||--o{ AD_WF_NODE : ""
  AD_REFERENCE ||--o{ AD_COLUMN : ""
  AD_REFERENCE ||--o{ AD_FIELD : ""
  AD_REFERENCE ||--o{ AD_INFOCOLUMN : ""
  AD_REFERENCE ||--o{ AD_PACKAGE_EXP_DETAIL : ""
  AD_REFERENCE ||--o{ AD_PROCESS_PARA : ""
  AD_ROLE ||--o{ AD_PACKAGE_EXP_COMMON : ""
  AD_ROLE ||--o{ AD_PACKAGE_EXP_DETAIL : ""
  AD_STYLE ||--o{ AD_FIELD : ""
  AD_STYLE ||--o{ AD_INFOCOLUMN : ""
  AD_TAB ||--o{ AD_FIELD : ""
  AD_TAB ||--o{ AD_TAB : ""
  AD_TABLE ||--o{ AD_COLUMN : ""
  AD_TABLE ||--o{ AD_INFOWINDOW : ""
  AD_TABLE ||--o{ AD_PACKAGE_EXP_COMMON : ""
  AD_TABLE ||--o{ AD_PACKAGE_EXP_DETAIL : ""
  AD_TABLE ||--o{ AD_PRINTFORMAT : ""
  AD_TABLE ||--o{ AD_TAB : ""
  AD_TABLE ||--o{ AD_TREE : ""
  AD_TABLE ||--o{ AD_WF_PROCESS : ""
  AD_TABLE ||--o{ AD_WORKFLOW : ""
  AD_TASK ||--o{ AD_MENU : ""
  AD_TASK ||--o{ AD_WF_NODE : ""
  AD_TREE ||--o{ AD_ROLE : ""
  AD_USER ||--o{ AD_ROLE : ""
  AD_USER ||--o{ AD_USER : ""
  AD_USER ||--o{ AD_WF_PROCESS : ""
  AD_VAL_RULE ||--o{ AD_COLUMN : ""
  AD_VAL_RULE ||--o{ AD_FIELD : ""
  AD_VAL_RULE ||--o{ AD_INFOCOLUMN : ""
  AD_VAL_RULE ||--o{ AD_PACKAGE_EXP_DETAIL : ""
  AD_VAL_RULE ||--o{ AD_PROCESS_PARA : ""
  AD_VAL_RULE ||--o{ AD_TABLE : ""
  AD_WF_NODE ||--o{ AD_WORKFLOW : ""
  AD_WF_PROCESS ||--o{ AD_WF_PROCESS : ""
  AD_WINDOW ||--o{ AD_INFOWINDOW : ""
  AD_WINDOW ||--o{ AD_MENU : ""
  AD_WINDOW ||--o{ AD_PACKAGE_EXP_COMMON : ""
  AD_WINDOW ||--o{ AD_PACKAGE_EXP_DETAIL : ""
  AD_WINDOW ||--o{ AD_PRINTFORMAT : ""
  AD_WINDOW ||--o{ AD_TAB : ""
  AD_WINDOW ||--o{ AD_TABLE : ""
  AD_WINDOW ||--o{ AD_WF_NODE : ""
  AD_WORKFLOW ||--o{ AD_MENU : ""
  AD_WORKFLOW ||--o{ AD_PACKAGE_EXP_COMMON : ""
  AD_WORKFLOW ||--o{ AD_PACKAGE_EXP_DETAIL : ""
  AD_WORKFLOW ||--o{ AD_PROCESS : ""
  AD_WORKFLOW ||--o{ AD_WF_NODE : ""
  AD_WORKFLOW ||--o{ AD_WF_PROCESS : ""
```

The diagram shows the 30 most connected tables; 222 more are listed below.

| table | class | scope | rows | description |
|---|---|---|---|---|
| `AD_ACCESSLOG` | log | out | 0 |  |
| [AD_ALERT](AD_ALERT) | config | in | 1 |  |
| [AD_ALERTPROCESSOR](AD_ALERTPROCESSOR) | config | in | 1 |  |
| `AD_ALERTPROCESSORLOG` | log | out | 0 |  |
| [AD_ALERTRECIPIENT](AD_ALERTRECIPIENT) | config | in | 1 |  |
| [AD_ALERTRULE](AD_ALERTRULE) | config | in | 1 |  |
| [AD_ARCHIVE](AD_ARCHIVE) | config | in | 0 |  |
| [AD_ARCHIVE_BLOB](AD_ARCHIVE_BLOB) | unclassified | in |  |  |
| [AD_ATTACHMENT](AD_ATTACHMENT) | config | in | 1 |  |
| [AD_ATTACHMENTFILE](AD_ATTACHMENTFILE) | unclassified | in |  |  |
| [AD_ATTACHMENTNOTE](AD_ATTACHMENTNOTE) | config | in | 0 |  |
| [AD_ATTACHMENT_ENTRY](AD_ATTACHMENT_ENTRY) | unclassified | in |  |  |
| [AD_ATTRIBUTE](AD_ATTRIBUTE) | config | in | 0 | User Defined Attributes |
| [AD_ATTRIBUTE_VALUE](AD_ATTRIBUTE_VALUE) | config | in | 0 | Values for user defined attributes |
| [AD_AUTHORIZATIONACCOUNT](AD_AUTHORIZATIONACCOUNT) | config | in | 0 |  |
| [AD_AUTHORIZATIONCREDENTIAL](AD_AUTHORIZATIONCREDENTIAL) | config | in | 0 |  |
| [AD_AUTHORIZATIONPROVIDER](AD_AUTHORIZATIONPROVIDER) | config | in | 2 |  |
| [AD_AUTHORIZATIONSCOPEPROV](AD_AUTHORIZATIONSCOPEPROV) | config | in | 3 |  |
| [AD_BROADCASTMESSAGE](AD_BROADCASTMESSAGE) | config | in | 0 |  |
| [AD_BROADCASTMESSAGE_TRL](AD_BROADCASTMESSAGE_TRL) | translation | in | 0 |  |
| `AD_CHANGELOG` | log | out | 0 |  |
| [AD_CHART](AD_CHART) | config | in | 4 |  |
| [AD_CHARTDATASOURCE](AD_CHARTDATASOURCE) | config | in | 6 |  |
| [AD_CHARTDATASOURCE_TRL](AD_CHARTDATASOURCE_TRL) | translation | in | 6 |  |
| [AD_CHART_TRL](AD_CHART_TRL) | translation | in | 4 |  |
| [AD_CLIENT](AD_CLIENT) | config | in | 2 |  |
| [AD_CLIENTINFO](AD_CLIENTINFO) | config | in | 2 |  |
| [AD_CLIENTSHARE](AD_CLIENTSHARE) | config | in | 0 |  |
| [AD_COLOR](AD_COLOR) | config | in | 0 |  |
| [AD_COLOR_TRL](AD_COLOR_TRL) | translation | in | 0 |  |
| [AD_COLUMN](AD_COLUMN) | config | in | 26006 | AD Column definition |
| [AD_COLUMN_ACCESS](AD_COLUMN_ACCESS) | config | in | 0 |  |
| [AD_COLUMN_TRL](AD_COLUMN_TRL) | translation | in | 26006 |  |
| [AD_CTXHELP](AD_CTXHELP) | config | in | 0 |  |
| [AD_CTXHELPMSG](AD_CTXHELPMSG) | config | in | 0 |  |
| [AD_CTXHELPMSG_TRL](AD_CTXHELPMSG_TRL) | translation | in | 0 |  |
| [AD_CTXHELPSUGGESTION](AD_CTXHELPSUGGESTION) | config | in | 0 |  |
| [AD_DESKTOP](AD_DESKTOP) | config | in | 1 |  |
| [AD_DESKTOPWORKBENCH](AD_DESKTOPWORKBENCH) | config | in | 1 |  |
| [AD_DESKTOP_TRL](AD_DESKTOP_TRL) | translation | in | 1 |  |
| [AD_DOCUMENT_ACTION_ACCESS](AD_DOCUMENT_ACTION_ACCESS) | config | in | 2156 |  |
| [AD_ELEMENT](AD_ELEMENT) | config | in | 5923 |  |
| [AD_ELEMENT_TRL](AD_ELEMENT_TRL) | translation | in | 5923 |  |
| [AD_ENTITYTYPE](AD_ENTITYTYPE) | config | in | 12 |  |
| [AD_ERROR](AD_ERROR) | config | in | 0 |  |
| [AD_FIELD](AD_FIELD) | config | in | 20951 |  |
| [AD_FIELDGROUP](AD_FIELDGROUP) | config | in | 77 |  |
| [AD_FIELDGROUP_TRL](AD_FIELDGROUP_TRL) | translation | in | 77 |  |
| [AD_FIELDSUGGESTION](AD_FIELDSUGGESTION) | config | in | 0 |  |
| [AD_FIELD_TRL](AD_FIELD_TRL) | translation | in | 20951 |  |
| [AD_FIND](AD_FIND) | config | in | 0 | Search Window |
| [AD_FORM](AD_FORM) | config | in | 50 |  |
| [AD_FORM_ACCESS](AD_FORM_ACCESS) | config | in | 134 |  |
| [AD_FORM_TRL](AD_FORM_TRL) | translation | in | 50 |  |
| [AD_HOUSEKEEPING](AD_HOUSEKEEPING) | config | in | 9 |  |
| [AD_IMAGE](AD_IMAGE) | config | in | 10 |  |
| [AD_IMAGE_BLOB](AD_IMAGE_BLOB) | unclassified | in |  |  |
| [AD_IMPFORMAT](AD_IMPFORMAT) | config | in | 15 |  |
| [AD_IMPFORMAT_ROW](AD_IMPFORMAT_ROW) | config | in | 163 |  |
| [AD_IMPORTTEMPLATE](AD_IMPORTTEMPLATE) | config | in | 0 |  |
| [AD_IMPORTTEMPLATEACCESS](AD_IMPORTTEMPLATEACCESS) | config | in | 0 |  |
| [AD_INDEXCOLUMN](AD_INDEXCOLUMN) | config | in | 1518 |  |
| [AD_INFOCOLUMN](AD_INFOCOLUMN) | config | in | 198 |  |
| [AD_INFOCOLUMN_TRL](AD_INFOCOLUMN_TRL) | translation | in | 198 |  |
| [AD_INFOPROCESS](AD_INFOPROCESS) | config | in | 11 |  |
| [AD_INFORELATED](AD_INFORELATED) | config | in | 0 |  |
| [AD_INFOWINDOW](AD_INFOWINDOW) | config | in | 17 |  |
| [AD_INFOWINDOW_ACCESS](AD_INFOWINDOW_ACCESS) | config | in | 76 |  |
| [AD_INFOWINDOW_TRL](AD_INFOWINDOW_TRL) | translation | in | 17 |  |
| [AD_ISSUE](AD_ISSUE) | config | in | 0 | Compiere Automatic Issue Reporting |
| [AD_LABEL](AD_LABEL) | config | in | 0 |  |
| [AD_LABELASSIGNMENT](AD_LABELASSIGNMENT) | config | in | 0 |  |
| [AD_LABELCATEGORY](AD_LABELCATEGORY) | config | in | 0 |  |
| [AD_LABELCATEGORYTABLE](AD_LABELCATEGORYTABLE) | config | in | 0 |  |
| [AD_LABELCATEGORY_TRL](AD_LABELCATEGORY_TRL) | translation | in | 0 |  |
| [AD_LABELPRINTER](AD_LABELPRINTER) | config | in | 0 |  |
| [AD_LABELPRINTERFUNCTION](AD_LABELPRINTERFUNCTION) | config | in | 0 |  |
| [AD_LABEL_TRL](AD_LABEL_TRL) | translation | in | 0 |  |
| [AD_LANGUAGE](AD_LANGUAGE) | config | in | 109 |  |
| [AD_LDAPACCESS](AD_LDAPACCESS) | config | in | 0 |  |
| [AD_LDAPPROCESSOR](AD_LDAPPROCESSOR) | config | in | 1 |  |
| `AD_LDAPPROCESSORLOG` | log | out | 0 |  |
| [AD_MENU](AD_MENU) | config | in | 808 |  |
| [AD_MENU_TRL](AD_MENU_TRL) | translation | in | 808 |  |
| [AD_MESSAGE](AD_MESSAGE) | config | in | 2061 |  |
| [AD_MESSAGE_TRL](AD_MESSAGE_TRL) | translation | in | 2061 |  |
| [AD_MIGRATIONSCRIPT](AD_MIGRATIONSCRIPT) | config | in | 1211 |  |
| [AD_MODELGENERATORTEMPLATE](AD_MODELGENERATORTEMPLATE) | config | in | 0 |  |
| [AD_MODELVALIDATOR](AD_MODELVALIDATOR) | config | in | 3 |  |
| [AD_MODIFICATION](AD_MODIFICATION) | config | in | 0 |  |
| [AD_NOTE](AD_NOTE) | config | in | 0 |  |
| [AD_ORG](AD_ORG) | config | in | 10 |  |
| [AD_ORGINFO](AD_ORGINFO) | config | in | 10 |  |
| [AD_ORGTYPE](AD_ORGTYPE) | config | in | 3 |  |
| [AD_PACKAGE_EXP](AD_PACKAGE_EXP) | config | in | 0 |  |
| [AD_PACKAGE_EXP_COMMON](AD_PACKAGE_EXP_COMMON) | config | in | 0 |  |
| [AD_PACKAGE_EXP_DETAIL](AD_PACKAGE_EXP_DETAIL) | config | in | 0 |  |
| [AD_PACKAGE_IMP](AD_PACKAGE_IMP) | config | in | 0 |  |
| [AD_PACKAGE_IMP_BACKUP](AD_PACKAGE_IMP_BACKUP) | config | in | 0 |  |
| [AD_PACKAGE_IMP_DETAIL](AD_PACKAGE_IMP_DETAIL) | config | in | 0 |  |
| [AD_PACKAGE_IMP_INST](AD_PACKAGE_IMP_INST) | config | in | 0 |  |
| [AD_PACKAGE_IMP_PROC](AD_PACKAGE_IMP_PROC) | config | in | 0 |  |
| [AD_PACKAGE_UUID_MAP](AD_PACKAGE_UUID_MAP) | config | in | 0 |  |
| [AD_PASSWORDRESETTOKEN](AD_PASSWORDRESETTOKEN) | unclassified | in |  |  |
| [AD_PASSWORDRULE](AD_PASSWORDRULE) | config | in | 0 |  |
| [AD_PASSWORD_HISTORY](AD_PASSWORD_HISTORY) | config | in | 0 |  |
| [AD_PINSTANCE](AD_PINSTANCE) | config | in | 0 | Internal Process Table |
| `AD_PINSTANCE_LOG` | log | out | 0 |  |
| [AD_PINSTANCE_PARA](AD_PINSTANCE_PARA) | config | in | 0 |  |
| [AD_POSTIT](AD_POSTIT) | config | in | 0 |  |
| [AD_PREFERENCE](AD_PREFERENCE) | config | in | 17 |  |
| [AD_PRINTCOLOR](AD_PRINTCOLOR) | config | in | 23 |  |
| [AD_PRINTCOLOR_TRL](AD_PRINTCOLOR_TRL) | translation | in | 23 |  |
| [AD_PRINTFONT](AD_PRINTFONT) | config | in | 66 |  |
| [AD_PRINTFORM](AD_PRINTFORM) | config | in | 2 |  |
| [AD_PRINTFORMAT](AD_PRINTFORMAT) | config | in | 92 |  |
| [AD_PRINTFORMATITEM](AD_PRINTFORMATITEM) | config | in | 2737 |  |
| [AD_PRINTFORMATITEM_TRL](AD_PRINTFORMATITEM_TRL) | translation | in | 2737 |  |
| [AD_PRINTFORMAT_TRL](AD_PRINTFORMAT_TRL) | translation | in | 92 |  |
| [AD_PRINTGRAPH](AD_PRINTGRAPH) | config | in | 0 |  |
| [AD_PRINTHEADERFOOTER](AD_PRINTHEADERFOOTER) | config | in | 0 |  |
| [AD_PRINTLABEL](AD_PRINTLABEL) | config | in | 0 |  |
| [AD_PRINTLABELLINE](AD_PRINTLABELLINE) | config | in | 0 |  |
| [AD_PRINTLABELLINE_TRL](AD_PRINTLABELLINE_TRL) | translation | in | 0 |  |
| [AD_PRINTPAPER](AD_PRINTPAPER) | config | in | 4 |  |
| [AD_PRINTTABLEFORMAT](AD_PRINTTABLEFORMAT) | config | in | 2 |  |
| [AD_PRIVATE_ACCESS](AD_PRIVATE_ACCESS) | config | in | 0 |  |
| [AD_PROCESS](AD_PROCESS) | config | in | 472 |  |
| [AD_PROCESS_ACCESS](AD_PROCESS_ACCESS) | config | in | 1297 |  |
| [AD_PROCESS_DRILLRULE](AD_PROCESS_DRILLRULE) | config | in | 0 |  |
| [AD_PROCESS_DRILLRULE_PARA](AD_PROCESS_DRILLRULE_PARA) | config | in | 0 |  |
| [AD_PROCESS_DRILLRULE_TRL](AD_PROCESS_DRILLRULE_TRL) | translation | in | 0 |  |
| [AD_PROCESS_PARA](AD_PROCESS_PARA) | config | in | 1187 |  |
| [AD_PROCESS_PARA_TRL](AD_PROCESS_PARA_TRL) | translation | in | 1187 |  |
| [AD_PROCESS_TRL](AD_PROCESS_TRL) | translation | in | 472 |  |
| [AD_RECENTITEM](AD_RECENTITEM) | config | in | 0 |  |
| [AD_RECORD_ACCESS](AD_RECORD_ACCESS) | config | in | 0 |  |
| [AD_REFERENCE](AD_REFERENCE) | config | in | 586 |  |
| [AD_REFERENCE_TRL](AD_REFERENCE_TRL) | translation | in | 586 |  |
| [AD_REF_LIST](AD_REF_LIST) | config | in | 1499 |  |
| [AD_REF_LIST_TRL](AD_REF_LIST_TRL) | translation | in | 1499 |  |
| [AD_REF_TABLE](AD_REF_TABLE) | config | in | 233 |  |
| [AD_REGISTRATION](AD_REGISTRATION) | config | in | 0 | System Registration (Singeton) |
| [AD_RELATIONTYPE](AD_RELATIONTYPE) | config | in | 6 |  |
| [AD_REPLICATION](AD_REPLICATION) | config | in | 1 |  |
| [AD_REPLICATIONDOCUMENT](AD_REPLICATIONDOCUMENT) | config | in | 1 |  |
| [AD_REPLICATIONSTRATEGY](AD_REPLICATIONSTRATEGY) | config | in | 2 |  |
| [AD_REPLICATIONTABLE](AD_REPLICATIONTABLE) | config | in | 473 |  |
| `AD_REPLICATION_LOG` | log | out | 0 |  |
| [AD_REPLICATION_RUN](AD_REPLICATION_RUN) | config | in | 0 |  |
| [AD_REPORTVIEW](AD_REPORTVIEW) | config | in | 102 |  |
| [AD_REPORTVIEW_COL](AD_REPORTVIEW_COL) | config | in | 0 |  |
| [AD_REPORTVIEW_COLUMN](AD_REPORTVIEW_COLUMN) | config | in | 0 |  |
| [AD_REQUIREDPLUGIN](AD_REQUIREDPLUGIN) | unclassified | in |  |  |
| [AD_ROLE](AD_ROLE) | config | in | 5 |  |
| [AD_ROLE_INCLUDED](AD_ROLE_INCLUDED) | config | in | 0 |  |
| [AD_ROLE_ORGACCESS](AD_ROLE_ORGACCESS) | config | in | 18 | Base For OrgList |
| [AD_RULE](AD_RULE) | config | in | 4 |  |
| [AD_SCHEDULE](AD_SCHEDULE) | config | in | 5 |  |
| [AD_SCHEDULER](AD_SCHEDULER) | config | in | 0 |  |
| `AD_SCHEDULERLOG` | log | out | 0 |  |
| [AD_SCHEDULERRECIPIENT](AD_SCHEDULERRECIPIENT) | config | in | 1 |  |
| [AD_SCHEDULER_PARA](AD_SCHEDULER_PARA) | config | in | 14 |  |
| [AD_SEARCHDEFINITION](AD_SEARCHDEFINITION) | config | in | 2 |  |
| [AD_SEQUENCE](AD_SEQUENCE) | config | in | 1438 |  |
| [AD_SEQUENCE_AUDIT](AD_SEQUENCE_AUDIT) | config | in | 0 |  |
| [AD_SEQUENCE_NO](AD_SEQUENCE_NO) | config | in | 0 |  |
| [AD_SESSION](AD_SESSION) | config | in | 0 |  |
| [AD_SMTP](AD_SMTP) | config | in | 0 |  |
| [AD_STATUSLINE](AD_STATUSLINE) | config | in | 7 |  |
| [AD_STATUSLINEUSEDIN](AD_STATUSLINEUSEDIN) | config | in | 14 |  |
| [AD_STORAGEPROVIDER](AD_STORAGEPROVIDER) | config | in | 0 |  |
| [AD_STYLE](AD_STYLE) | config | in | 1 |  |
| [AD_STYLELINE](AD_STYLELINE) | config | in | 1 |  |
| [AD_SYSCONFIG](AD_SYSCONFIG) | config | in | 192 |  |
| [AD_SYSTEM](AD_SYSTEM) | config | in | 1 |  |
| [AD_TAB](AD_TAB) | config | in | 1137 |  |
| [AD_TABLE](AD_TABLE) | config | in | 1056 | AD_Table definition |
| [AD_TABLEATTRIBUTE](AD_TABLEATTRIBUTE) | unclassified | in |  |  |
| [AD_TABLEATTRIBUTESET](AD_TABLEATTRIBUTESET) | unclassified | in |  |  |
| [AD_TABLEINDEX](AD_TABLEINDEX) | config | in | 1181 |  |
| [AD_TABLEPARTITION](AD_TABLEPARTITION) | config | in | 0 |  |
| [AD_TABLEVALRULE](AD_TABLEVALRULE) | config | in | 0 |  |
| [AD_TABLE_ACCESS](AD_TABLE_ACCESS) | config | in | 1 |  |
| [AD_TABLE_SCRIPTVALIDATOR](AD_TABLE_SCRIPTVALIDATOR) | config | in | 0 |  |
| [AD_TABLE_TRL](AD_TABLE_TRL) | translation | in | 1056 |  |
| [AD_TAB_CUSTOMIZATION](AD_TAB_CUSTOMIZATION) | config | in | 0 |  |
| [AD_TAB_TRL](AD_TAB_TRL) | translation | in | 1137 |  |
| [AD_TASK](AD_TASK) | config | in | 3 |  |
| [AD_TASKINSTANCE](AD_TASKINSTANCE) | config | in | 0 |  |
| [AD_TASK_ACCESS](AD_TASK_ACCESS) | config | in | 3 |  |
| [AD_TASK_TRL](AD_TASK_TRL) | translation | in | 3 |  |
| [AD_TOOLBARBUTTON](AD_TOOLBARBUTTON) | config | in | 86 |  |
| [AD_TOOLBARBUTTONRESTRICT](AD_TOOLBARBUTTONRESTRICT) | config | in | 0 |  |
| [AD_TREE](AD_TREE) | config | in | 23 |  |
| [AD_TREEBAR](AD_TREEBAR) | config | in | 24 | User Shortcuts |
| [AD_TREENODE](AD_TREENODE) | config | in | 406 | Generic TreeNodes |
| [AD_TREENODEBP](AD_TREENODEBP) | config | in | 18 | TreeNodes for Business Partners |
| [AD_TREENODECMC](AD_TREENODECMC) | config | in | 5 | Contariner Tree Nodes |
| [AD_TREENODECMM](AD_TREENODECMM) | config | in | 3 | Media Tree Nodes |
| [AD_TREENODECMS](AD_TREENODECMS) | config | in | 5 | Container Stage Tree Nodes |
| [AD_TREENODECMT](AD_TREENODECMT) | config | in | 4 | Template Tree Nodes |
| [AD_TREENODEMM](AD_TREENODEMM) | config | in | 809 | TreeNodes for Menues |
| [AD_TREENODEPR](AD_TREENODEPR) | config | in | 55 | TreeNodes for Products |
| [AD_TREENODEU1](AD_TREENODEU1) | config | in | 0 | User Defined Tree Nodes 3 |
| [AD_TREENODEU2](AD_TREENODEU2) | config | in | 0 | User Defined Tree Nodes 4 |
| [AD_TREENODEU3](AD_TREENODEU3) | config | in | 0 |  |
| [AD_TREENODEU4](AD_TREENODEU4) | config | in | 0 |  |
| [AD_TREE_FAVORITE](AD_TREE_FAVORITE) | config | in | 4 |  |
| [AD_TREE_FAVORITE_NODE](AD_TREE_FAVORITE_NODE) | config | in | 24 |  |
| [AD_USER](AD_USER) | config | in | 9 |  |
| [AD_USERBPACCESS](AD_USERBPACCESS) | config | in | 0 |  |
| [AD_USERDEF_FIELD](AD_USERDEF_FIELD) | config | in | 0 |  |
| [AD_USERDEF_FORM](AD_USERDEF_FORM) | unclassified | in |  |  |
| [AD_USERDEF_INFO](AD_USERDEF_INFO) | config | in | 0 |  |
| [AD_USERDEF_INFO_COLUMN](AD_USERDEF_INFO_COLUMN) | config | in | 0 |  |
| [AD_USERDEF_INFO_RELATED](AD_USERDEF_INFO_RELATED) | config | in | 0 |  |
| [AD_USERDEF_PROC](AD_USERDEF_PROC) | config | in | 0 |  |
| [AD_USERDEF_PROC_PARAMETER](AD_USERDEF_PROC_PARAMETER) | config | in | 0 |  |
| [AD_USERDEF_TAB](AD_USERDEF_TAB) | config | in | 0 |  |
| [AD_USERDEF_THEME](AD_USERDEF_THEME) | config | in | 0 |  |
| [AD_USERDEF_THEME_DETAIL](AD_USERDEF_THEME_DETAIL) | config | in | 0 |  |
| [AD_USERDEF_WIN](AD_USERDEF_WIN) | config | in | 0 |  |
| [AD_USERMAIL](AD_USERMAIL) | config | in | 1 |  |
| [AD_USERPREFERENCE](AD_USERPREFERENCE) | config | in | 0 |  |
| [AD_USERQUERY](AD_USERQUERY) | config | in | 2 |  |
| [AD_USER_ORGACCESS](AD_USER_ORGACCESS) | config | in | 0 |  |
| [AD_USER_ROLES](AD_USER_ROLES) | config | in | 11 |  |
| [AD_USER_SUBSTITUTE](AD_USER_SUBSTITUTE) | config | in | 0 |  |
| [AD_VAL_RULE](AD_VAL_RULE) | config | in | 330 |  |
| [AD_VERIFYMIGRATION](AD_VERIFYMIGRATION) | config | in | 0 |  |
| [AD_VIEWCOLUMN](AD_VIEWCOLUMN) | config | in | 17638 |  |
| [AD_VIEWCOMPONENT](AD_VIEWCOMPONENT) | config | in | 229 |  |
| [AD_WF_ACTIVITY](AD_WF_ACTIVITY) | config | in | 13 |  |
| [AD_WF_ACTIVITYAPPROVER](AD_WF_ACTIVITYAPPROVER) | config | in | 0 |  |
| [AD_WF_ACTIVITYRESULT](AD_WF_ACTIVITYRESULT) | config | in | 0 |  |
| [AD_WF_BLOCK](AD_WF_BLOCK) | config | in | 0 |  |
| [AD_WF_EVENTAUDIT](AD_WF_EVENTAUDIT) | config | in | 13 |  |
| [AD_WF_NEXTCONDITION](AD_WF_NEXTCONDITION) | config | in | 1 |  |
| [AD_WF_NODE](AD_WF_NODE) | config | in | 262 |  |
| [AD_WF_NODENEXT](AD_WF_NODENEXT) | config | in | 207 |  |
| [AD_WF_NODE_PARA](AD_WF_NODE_PARA) | config | in | 1 |  |
| [AD_WF_NODE_TRL](AD_WF_NODE_TRL) | translation | in | 262 |  |
| [AD_WF_PROCESS](AD_WF_PROCESS) | config | in | 11 |  |
| [AD_WF_PROCESSDATA](AD_WF_PROCESSDATA) | config | in | 0 |  |
| [AD_WF_RESPONSIBLE](AD_WF_RESPONSIBLE) | config | in | 2 |  |
| [AD_WINDOW](AD_WINDOW) | config | in | 447 |  |
| [AD_WINDOW_ACCESS](AD_WINDOW_ACCESS) | config | in | 1266 |  |
| [AD_WINDOW_TRL](AD_WINDOW_TRL) | translation | in | 447 |  |
| [AD_WIZARDPROCESS](AD_WIZARDPROCESS) | config | in | 0 |  |
| [AD_WLISTBOX_CUSTOMIZATION](AD_WLISTBOX_CUSTOMIZATION) | config | in | 0 |  |
| [AD_WORKBENCH](AD_WORKBENCH) | config | in | 1 |  |
| [AD_WORKBENCHWINDOW](AD_WORKBENCHWINDOW) | config | in | 2 |  |
| [AD_WORKBENCH_TRL](AD_WORKBENCH_TRL) | translation | in | 1 |  |
| [AD_WORKFLOW](AD_WORKFLOW) | config | in | 58 |  |
| [AD_WORKFLOWPROCESSOR](AD_WORKFLOWPROCESSOR) | config | in | 1 |  |
| `AD_WORKFLOWPROCESSORLOG` | log | out | 0 |  |
| [AD_WORKFLOW_ACCESS](AD_WORKFLOW_ACCESS) | config | in | 177 |  |
| [AD_WORKFLOW_TRL](AD_WORKFLOW_TRL) | translation | in | 58 |  |
| [AD_ZOOMCONDITION](AD_ZOOMCONDITION) | config | in | 11 |  |
