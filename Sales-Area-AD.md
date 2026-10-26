<!-- ekos-docs:managed -->
# Area AD

260 table(s), 12 in scope.

```mermaid
erDiagram
  AD_CLIENT ||--o{ AD_ORG : ""
  AD_CLIENT ||--o{ AD_USER : ""
  AD_ORG ||--o{ AD_USER : ""
  AD_USER ||--o{ AD_USER : ""
  AD_ARCHIVE_BLOB {
  }
  AD_ATTACHMENTFILE {
  }
  AD_ATTACHMENT_ENTRY {
  }
  AD_IMAGE_BLOB {
  }
  AD_PASSWORDRESETTOKEN {
  }
  AD_REQUIREDPLUGIN {
  }
  AD_TABLEATTRIBUTE {
  }
  AD_TABLEATTRIBUTESET {
  }
  AD_USERDEF_FORM {
  }
```

| table | class | scope | rows | description |
|---|---|---|---|---|
| `AD_ACCESSLOG` | log | out | 0 |  |
| `AD_ALERT` | config | out | 1 |  |
| `AD_ALERTPROCESSOR` | config | out | 1 |  |
| `AD_ALERTPROCESSORLOG` | log | out | 0 |  |
| `AD_ALERTRECIPIENT` | config | out | 1 |  |
| `AD_ALERTRULE` | config | out | 1 |  |
| `AD_ARCHIVE` | config | out | 0 |  |
| [AD_ARCHIVE_BLOB](Sales-AD_ARCHIVE_BLOB) | unclassified | in |  |  |
| `AD_ATTACHMENT` | config | out | 1 |  |
| [AD_ATTACHMENTFILE](Sales-AD_ATTACHMENTFILE) | unclassified | in |  |  |
| `AD_ATTACHMENTNOTE` | config | out | 0 |  |
| [AD_ATTACHMENT_ENTRY](Sales-AD_ATTACHMENT_ENTRY) | unclassified | in |  |  |
| `AD_ATTRIBUTE` | config | out | 0 | User Defined Attributes |
| `AD_ATTRIBUTE_VALUE` | config | out | 0 | Values for user defined attributes |
| `AD_AUTHORIZATIONACCOUNT` | config | out | 0 |  |
| `AD_AUTHORIZATIONCREDENTIAL` | config | out | 0 |  |
| `AD_AUTHORIZATIONPROVIDER` | config | out | 2 |  |
| `AD_AUTHORIZATIONSCOPEPROV` | config | out | 3 |  |
| `AD_BROADCASTMESSAGE` | config | out | 0 |  |
| `AD_BROADCASTMESSAGE_TRL` | translation | out | 0 |  |
| `AD_CHANGELOG` | log | out | 0 |  |
| `AD_CHART` | config | out | 4 |  |
| `AD_CHARTDATASOURCE` | config | out | 6 |  |
| `AD_CHARTDATASOURCE_TRL` | translation | out | 6 |  |
| `AD_CHART_TRL` | translation | out | 4 |  |
| [AD_CLIENT](Sales-AD_CLIENT) | config | in | 2 |  |
| `AD_CLIENTINFO` | config | out | 2 |  |
| `AD_CLIENTSHARE` | config | out | 0 |  |
| `AD_COLOR` | config | out | 0 |  |
| `AD_COLOR_TRL` | translation | out | 0 |  |
| `AD_COLUMN` | config | out | 26006 | AD Column definition |
| `AD_COLUMN_ACCESS` | config | out | 0 |  |
| `AD_COLUMN_TRL` | translation | out | 26006 |  |
| `AD_CTXHELP` | config | out | 0 |  |
| `AD_CTXHELPMSG` | config | out | 0 |  |
| `AD_CTXHELPMSG_TRL` | translation | out | 0 |  |
| `AD_CTXHELPSUGGESTION` | config | out | 0 |  |
| `AD_DESKTOP` | config | out | 1 |  |
| `AD_DESKTOPWORKBENCH` | config | out | 1 |  |
| `AD_DESKTOP_TRL` | translation | out | 1 |  |
| `AD_DOCUMENT_ACTION_ACCESS` | config | out | 2156 |  |
| `AD_ELEMENT` | config | out | 5923 |  |
| `AD_ELEMENT_TRL` | translation | out | 5923 |  |
| `AD_ENTITYTYPE` | config | out | 12 |  |
| `AD_ERROR` | config | out | 0 |  |
| `AD_FIELD` | config | out | 20951 |  |
| `AD_FIELDGROUP` | config | out | 77 |  |
| `AD_FIELDGROUP_TRL` | translation | out | 77 |  |
| `AD_FIELDSUGGESTION` | config | out | 0 |  |
| `AD_FIELD_TRL` | translation | out | 20951 |  |
| `AD_FIND` | config | out | 0 | Search Window |
| `AD_FORM` | config | out | 50 |  |
| `AD_FORM_ACCESS` | config | out | 134 |  |
| `AD_FORM_TRL` | translation | out | 50 |  |
| `AD_HOUSEKEEPING` | config | out | 9 |  |
| `AD_IMAGE` | config | out | 10 |  |
| [AD_IMAGE_BLOB](Sales-AD_IMAGE_BLOB) | unclassified | in |  |  |
| `AD_IMPFORMAT` | config | out | 15 |  |
| `AD_IMPFORMAT_ROW` | config | out | 163 |  |
| `AD_IMPORTTEMPLATE` | config | out | 0 |  |
| `AD_IMPORTTEMPLATEACCESS` | config | out | 0 |  |
| `AD_INDEXCOLUMN` | config | out | 1518 |  |
| `AD_INFOCOLUMN` | config | out | 198 |  |
| `AD_INFOCOLUMN_TRL` | translation | out | 198 |  |
| `AD_INFOPROCESS` | config | out | 11 |  |
| `AD_INFORELATED` | config | out | 0 |  |
| `AD_INFOWINDOW` | config | out | 17 |  |
| `AD_INFOWINDOW_ACCESS` | config | out | 76 |  |
| `AD_INFOWINDOW_TRL` | translation | out | 17 |  |
| `AD_ISSUE` | config | out | 0 | Compiere Automatic Issue Reporting |
| `AD_LABEL` | config | out | 0 |  |
| `AD_LABELASSIGNMENT` | config | out | 0 |  |
| `AD_LABELCATEGORY` | config | out | 0 |  |
| `AD_LABELCATEGORYTABLE` | config | out | 0 |  |
| `AD_LABELCATEGORY_TRL` | translation | out | 0 |  |
| `AD_LABELPRINTER` | config | out | 0 |  |
| `AD_LABELPRINTERFUNCTION` | config | out | 0 |  |
| `AD_LABEL_TRL` | translation | out | 0 |  |
| `AD_LANGUAGE` | config | out | 109 |  |
| `AD_LDAPACCESS` | config | out | 0 |  |
| `AD_LDAPPROCESSOR` | config | out | 1 |  |
| `AD_LDAPPROCESSORLOG` | log | out | 0 |  |
| `AD_MENU` | config | out | 808 |  |
| `AD_MENU_TRL` | translation | out | 808 |  |
| `AD_MESSAGE` | config | out | 2061 |  |
| `AD_MESSAGE_TRL` | translation | out | 2061 |  |
| `AD_MIGRATIONSCRIPT` | config | out | 1211 |  |
| `AD_MODELGENERATORTEMPLATE` | config | out | 0 |  |
| `AD_MODELVALIDATOR` | config | out | 3 |  |
| `AD_MODIFICATION` | config | out | 0 |  |
| `AD_NOTE` | config | out | 0 |  |
| [AD_ORG](Sales-AD_ORG) | config | in | 10 |  |
| `AD_ORGINFO` | config | out | 10 |  |
| `AD_ORGTYPE` | config | out | 3 |  |
| `AD_PACKAGE_EXP` | config | out | 0 |  |
| `AD_PACKAGE_EXP_COMMON` | config | out | 0 |  |
| `AD_PACKAGE_EXP_DETAIL` | config | out | 0 |  |
| `AD_PACKAGE_IMP` | config | out | 0 |  |
| `AD_PACKAGE_IMP_BACKUP` | config | out | 0 |  |
| `AD_PACKAGE_IMP_DETAIL` | config | out | 0 |  |
| `AD_PACKAGE_IMP_INST` | config | out | 0 |  |
| `AD_PACKAGE_IMP_PROC` | config | out | 0 |  |
| `AD_PACKAGE_UUID_MAP` | config | out | 0 |  |
| [AD_PASSWORDRESETTOKEN](Sales-AD_PASSWORDRESETTOKEN) | unclassified | in |  |  |
| `AD_PASSWORDRULE` | config | out | 0 |  |
| `AD_PASSWORD_HISTORY` | config | out | 0 |  |
| `AD_PINSTANCE` | config | out | 0 | Internal Process Table |
| `AD_PINSTANCE_LOG` | log | out | 0 |  |
| `AD_PINSTANCE_PARA` | config | out | 0 |  |
| `AD_POSTIT` | config | out | 0 |  |
| `AD_PREFERENCE` | config | out | 17 |  |
| `AD_PRINTCOLOR` | config | out | 23 |  |
| `AD_PRINTCOLOR_TRL` | translation | out | 23 |  |
| `AD_PRINTFONT` | config | out | 66 |  |
| `AD_PRINTFORM` | config | out | 2 |  |
| `AD_PRINTFORMAT` | config | out | 92 |  |
| `AD_PRINTFORMATITEM` | config | out | 2737 |  |
| `AD_PRINTFORMATITEM_TRL` | translation | out | 2737 |  |
| `AD_PRINTFORMAT_TRL` | translation | out | 92 |  |
| `AD_PRINTGRAPH` | config | out | 0 |  |
| `AD_PRINTHEADERFOOTER` | config | out | 0 |  |
| `AD_PRINTLABEL` | config | out | 0 |  |
| `AD_PRINTLABELLINE` | config | out | 0 |  |
| `AD_PRINTLABELLINE_TRL` | translation | out | 0 |  |
| `AD_PRINTPAPER` | config | out | 4 |  |
| `AD_PRINTTABLEFORMAT` | config | out | 2 |  |
| `AD_PRIVATE_ACCESS` | config | out | 0 |  |
| `AD_PROCESS` | config | out | 472 |  |
| `AD_PROCESS_ACCESS` | config | out | 1297 |  |
| `AD_PROCESS_DRILLRULE` | config | out | 0 |  |
| `AD_PROCESS_DRILLRULE_PARA` | config | out | 0 |  |
| `AD_PROCESS_DRILLRULE_TRL` | translation | out | 0 |  |
| `AD_PROCESS_PARA` | config | out | 1187 |  |
| `AD_PROCESS_PARA_TRL` | translation | out | 1187 |  |
| `AD_PROCESS_TRL` | translation | out | 472 |  |
| `AD_RECENTITEM` | config | out | 0 |  |
| `AD_RECORD_ACCESS` | config | out | 0 |  |
| `AD_REFERENCE` | config | out | 586 |  |
| `AD_REFERENCE_TRL` | translation | out | 586 |  |
| `AD_REF_LIST` | config | out | 1499 |  |
| `AD_REF_LIST_TRL` | translation | out | 1499 |  |
| `AD_REF_TABLE` | config | out | 233 |  |
| `AD_REGISTRATION` | config | out | 0 | System Registration (Singeton) |
| `AD_RELATIONTYPE` | config | out | 6 |  |
| `AD_REPLICATION` | config | out | 1 |  |
| `AD_REPLICATIONDOCUMENT` | config | out | 1 |  |
| `AD_REPLICATIONSTRATEGY` | config | out | 2 |  |
| `AD_REPLICATIONTABLE` | config | out | 473 |  |
| `AD_REPLICATION_LOG` | log | out | 0 |  |
| `AD_REPLICATION_RUN` | config | out | 0 |  |
| `AD_REPORTVIEW` | config | out | 102 |  |
| `AD_REPORTVIEW_COL` | config | out | 0 |  |
| `AD_REPORTVIEW_COLUMN` | config | out | 0 |  |
| [AD_REQUIREDPLUGIN](Sales-AD_REQUIREDPLUGIN) | unclassified | in |  |  |
| `AD_ROLE` | config | out | 5 |  |
| `AD_ROLE_INCLUDED` | config | out | 0 |  |
| `AD_ROLE_ORGACCESS` | config | out | 18 | Base For OrgList |
| `AD_RULE` | config | out | 4 |  |
| `AD_SCHEDULE` | config | out | 5 |  |
| `AD_SCHEDULER` | config | out | 0 |  |
| `AD_SCHEDULERLOG` | log | out | 0 |  |
| `AD_SCHEDULERRECIPIENT` | config | out | 1 |  |
| `AD_SCHEDULER_PARA` | config | out | 14 |  |
| `AD_SEARCHDEFINITION` | config | out | 2 |  |
| `AD_SEQUENCE` | config | out | 1438 |  |
| `AD_SEQUENCE_AUDIT` | config | out | 0 |  |
| `AD_SEQUENCE_NO` | config | out | 0 |  |
| `AD_SESSION` | config | out | 0 |  |
| `AD_SMTP` | config | out | 0 |  |
| `AD_STATUSLINE` | config | out | 7 |  |
| `AD_STATUSLINEUSEDIN` | config | out | 14 |  |
| `AD_STORAGEPROVIDER` | config | out | 0 |  |
| `AD_STYLE` | config | out | 1 |  |
| `AD_STYLELINE` | config | out | 1 |  |
| `AD_SYSCONFIG` | config | out | 192 |  |
| `AD_SYSTEM` | config | out | 1 |  |
| `AD_TAB` | config | out | 1137 |  |
| `AD_TABLE` | config | out | 1056 | AD_Table definition |
| [AD_TABLEATTRIBUTE](Sales-AD_TABLEATTRIBUTE) | unclassified | in |  |  |
| [AD_TABLEATTRIBUTESET](Sales-AD_TABLEATTRIBUTESET) | unclassified | in |  |  |
| `AD_TABLEINDEX` | config | out | 1181 |  |
| `AD_TABLEPARTITION` | config | out | 0 |  |
| `AD_TABLEVALRULE` | config | out | 0 |  |
| `AD_TABLE_ACCESS` | config | out | 1 |  |
| `AD_TABLE_SCRIPTVALIDATOR` | config | out | 0 |  |
| `AD_TABLE_TRL` | translation | out | 1056 |  |
| `AD_TAB_CUSTOMIZATION` | config | out | 0 |  |
| `AD_TAB_TRL` | translation | out | 1137 |  |
| `AD_TASK` | config | out | 3 |  |
| `AD_TASKINSTANCE` | config | out | 0 |  |
| `AD_TASK_ACCESS` | config | out | 3 |  |
| `AD_TASK_TRL` | translation | out | 3 |  |
| `AD_TOOLBARBUTTON` | config | out | 86 |  |
| `AD_TOOLBARBUTTONRESTRICT` | config | out | 0 |  |
| `AD_TREE` | config | out | 23 |  |
| `AD_TREEBAR` | config | out | 24 | User Shortcuts |
| `AD_TREENODE` | config | out | 406 | Generic TreeNodes |
| `AD_TREENODEBP` | config | out | 18 | TreeNodes for Business Partners |
| `AD_TREENODECMC` | config | out | 5 | Contariner Tree Nodes |
| `AD_TREENODECMM` | config | out | 3 | Media Tree Nodes |
| `AD_TREENODECMS` | config | out | 5 | Container Stage Tree Nodes |
| `AD_TREENODECMT` | config | out | 4 | Template Tree Nodes |
| `AD_TREENODEMM` | config | out | 809 | TreeNodes for Menues |
| `AD_TREENODEPR` | config | out | 55 | TreeNodes for Products |
| `AD_TREENODEU1` | config | out | 0 | User Defined Tree Nodes 3 |
| `AD_TREENODEU2` | config | out | 0 | User Defined Tree Nodes 4 |
| `AD_TREENODEU3` | config | out | 0 |  |
| `AD_TREENODEU4` | config | out | 0 |  |
| `AD_TREE_FAVORITE` | config | out | 4 |  |
| `AD_TREE_FAVORITE_NODE` | config | out | 24 |  |
| [AD_USER](Sales-AD_USER) | config | in | 9 |  |
| `AD_USERBPACCESS` | config | out | 0 |  |
| `AD_USERDEF_FIELD` | config | out | 0 |  |
| [AD_USERDEF_FORM](Sales-AD_USERDEF_FORM) | unclassified | in |  |  |
| `AD_USERDEF_INFO` | config | out | 0 |  |
| `AD_USERDEF_INFO_COLUMN` | config | out | 0 |  |
| `AD_USERDEF_INFO_RELATED` | config | out | 0 |  |
| `AD_USERDEF_PROC` | config | out | 0 |  |
| `AD_USERDEF_PROC_PARAMETER` | config | out | 0 |  |
| `AD_USERDEF_TAB` | config | out | 0 |  |
| `AD_USERDEF_THEME` | config | out | 0 |  |
| `AD_USERDEF_THEME_DETAIL` | config | out | 0 |  |
| `AD_USERDEF_WIN` | config | out | 0 |  |
| `AD_USERMAIL` | config | out | 1 |  |
| `AD_USERPREFERENCE` | config | out | 0 |  |
| `AD_USERQUERY` | config | out | 2 |  |
| `AD_USER_ORGACCESS` | config | out | 0 |  |
| `AD_USER_ROLES` | config | out | 11 |  |
| `AD_USER_SUBSTITUTE` | config | out | 0 |  |
| `AD_VAL_RULE` | config | out | 330 |  |
| `AD_VERIFYMIGRATION` | config | out | 0 |  |
| `AD_VIEWCOLUMN` | config | out | 17638 |  |
| `AD_VIEWCOMPONENT` | config | out | 229 |  |
| `AD_WF_ACTIVITY` | config | out | 13 |  |
| `AD_WF_ACTIVITYAPPROVER` | config | out | 0 |  |
| `AD_WF_ACTIVITYRESULT` | config | out | 0 |  |
| `AD_WF_BLOCK` | config | out | 0 |  |
| `AD_WF_EVENTAUDIT` | config | out | 13 |  |
| `AD_WF_NEXTCONDITION` | config | out | 1 |  |
| `AD_WF_NODE` | config | out | 262 |  |
| `AD_WF_NODENEXT` | config | out | 207 |  |
| `AD_WF_NODE_PARA` | config | out | 1 |  |
| `AD_WF_NODE_TRL` | translation | out | 262 |  |
| `AD_WF_PROCESS` | config | out | 11 |  |
| `AD_WF_PROCESSDATA` | config | out | 0 |  |
| `AD_WF_RESPONSIBLE` | config | out | 2 |  |
| `AD_WINDOW` | config | out | 447 |  |
| `AD_WINDOW_ACCESS` | config | out | 1266 |  |
| `AD_WINDOW_TRL` | translation | out | 447 |  |
| `AD_WIZARDPROCESS` | config | out | 0 |  |
| `AD_WLISTBOX_CUSTOMIZATION` | config | out | 0 |  |
| `AD_WORKBENCH` | config | out | 1 |  |
| `AD_WORKBENCHWINDOW` | config | out | 2 |  |
| `AD_WORKBENCH_TRL` | translation | out | 1 |  |
| `AD_WORKFLOW` | config | out | 58 |  |
| `AD_WORKFLOWPROCESSOR` | config | out | 1 |  |
| `AD_WORKFLOWPROCESSORLOG` | log | out | 0 |  |
| `AD_WORKFLOW_ACCESS` | config | out | 177 |  |
| `AD_WORKFLOW_TRL` | translation | out | 58 |  |
| `AD_ZOOMCONDITION` | config | out | 11 |  |
