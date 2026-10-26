<!-- ekos-docs:managed -->
# Area C

198 table(s), 24 in scope.

```mermaid
erDiagram
  C_ALLOCATIONHDR ||--o{ C_ALLOCATIONHDR : ""
  C_ALLOCATIONHDR ||--o{ C_ALLOCATIONLINE : ""
  C_BPARTNER ||--o{ C_ALLOCATIONLINE : ""
  C_BPARTNER ||--o{ C_BPARTNER : ""
  C_BPARTNER ||--o{ C_BPARTNER_LOCATION : ""
  C_BPARTNER ||--o{ C_CHARGE : ""
  C_BPARTNER ||--o{ C_INVOICE : ""
  C_BPARTNER ||--o{ C_ORDER : ""
  C_BPARTNER ||--o{ C_ORDERLINE : ""
  C_BPARTNER ||--o{ C_PAYMENT : ""
  C_BPARTNER_LOCATION ||--o{ C_INVOICE : ""
  C_BPARTNER_LOCATION ||--o{ C_ORDER : ""
  C_BPARTNER_LOCATION ||--o{ C_ORDERLINE : ""
  C_BP_GROUP ||--o{ C_BPARTNER : ""
  C_CHARGE ||--o{ C_ALLOCATIONLINE : ""
  C_CHARGE ||--o{ C_INVOICE : ""
  C_CHARGE ||--o{ C_INVOICELINE : ""
  C_CHARGE ||--o{ C_ORDER : ""
  C_CHARGE ||--o{ C_ORDERLINE : ""
  C_CHARGE ||--o{ C_PAYMENT : ""
  C_COUNTRY ||--o{ C_COUNTRY : ""
  C_COUNTRY ||--o{ C_LOCATION : ""
  C_COUNTRY ||--o{ C_REGION : ""
  C_COUNTRY ||--o{ C_TAX : ""
  C_CURRENCY ||--o{ C_ALLOCATIONHDR : ""
  C_CURRENCY ||--o{ C_COUNTRY : ""
  C_CURRENCY ||--o{ C_INVOICE : ""
  C_CURRENCY ||--o{ C_ORDER : ""
  C_CURRENCY ||--o{ C_ORDERLINE : ""
  C_CURRENCY ||--o{ C_PAYMENT : ""
  C_DOCTYPE ||--o{ C_ALLOCATIONHDR : ""
  C_DOCTYPE ||--o{ C_DOCTYPE : ""
  C_DOCTYPE ||--o{ C_INVOICE : ""
  C_DOCTYPE ||--o{ C_ORDER : ""
  C_DOCTYPE ||--o{ C_PAYMENT : ""
  C_INVOICE ||--o{ C_ALLOCATIONLINE : ""
  C_INVOICE ||--o{ C_INVOICE : ""
  C_INVOICE ||--o{ C_INVOICELINE : ""
  C_INVOICE ||--o{ C_INVOICETAX : ""
  C_INVOICE ||--o{ C_PAYMENT : ""
  C_INVOICELINE ||--o{ C_INVOICELINE : ""
  C_LOCATION ||--o{ C_BPARTNER_LOCATION : ""
  C_ORDER ||--o{ C_ALLOCATIONLINE : ""
  C_ORDER ||--o{ C_INVOICE : ""
  C_ORDER ||--o{ C_ORDER : ""
  C_ORDER ||--o{ C_ORDERLINE : ""
  C_ORDER ||--o{ C_ORDERTAX : ""
  C_ORDER ||--o{ C_PAYMENT : ""
  C_ORDERLINE ||--o{ C_INVOICELINE : ""
  C_ORDERLINE ||--o{ C_ORDERLINE : ""
  C_PAYMENT ||--o{ C_ALLOCATIONLINE : ""
  C_PAYMENT ||--o{ C_INVOICE : ""
  C_PAYMENT ||--o{ C_ORDER : ""
  C_PAYMENT ||--o{ C_PAYMENT : ""
  C_PAYMENTTERM ||--o{ C_BPARTNER : ""
  C_PAYMENTTERM ||--o{ C_INVOICE : ""
  C_PAYMENTTERM ||--o{ C_ORDER : ""
  C_REGION ||--o{ C_LOCATION : ""
  C_REGION ||--o{ C_TAX : ""
  C_TAX ||--o{ C_INVOICELINE : ""
  C_TAX ||--o{ C_INVOICETAX : ""
  C_TAX ||--o{ C_ORDERLINE : ""
  C_TAX ||--o{ C_ORDERTAX : ""
  C_TAX ||--o{ C_TAX : ""
  C_TAXCATEGORY ||--o{ C_CHARGE : ""
  C_TAXCATEGORY ||--o{ C_TAX : ""
  C_UOM ||--o{ C_INVOICELINE : ""
  C_UOM ||--o{ C_ORDERLINE : ""
  C_COSTCENTER {
  }
  C_DEPARTMENT {
  }
```

| table | class | scope | rows | description |
|---|---|---|---|---|
| `C_1099BOX` | business | out | 0 |  |
| `C_ACCTPROCESSOR` | business | out | 1 |  |
| `C_ACCTPROCESSORLOG` | log | out | 0 |  |
| `C_ACCTSCHEMA` | business | out | 2 |  |
| `C_ACCTSCHEMA_DEFAULT` | business | out | 2 |  |
| `C_ACCTSCHEMA_ELEMENT` | business | out | 12 |  |
| `C_ACCTSCHEMA_GL` | business | out | 2 |  |
| `C_ACTIVITY` | business | out | 0 |  |
| `C_ACTIVITY_TRL` | translation | out | 0 |  |
| `C_ADDRESSTRANSACTION` | business | out | 0 |  |
| `C_ADDRESSVALIDATION` | business | out | 0 |  |
| `C_ADDRESSVALIDATIONCFG` | business | out | 0 |  |
| [C_ALLOCATIONHDR](Sales-C_ALLOCATIONHDR) | business | in | 2 |  |
| [C_ALLOCATIONLINE](Sales-C_ALLOCATIONLINE) | business | in | 2 | The total of Amount+DiscountAmt+WriteOffAmt is the receivables/payables |
| `C_BANK` | business | out | 2 |  |
| `C_BANKACCOUNT` | business | out | 3 | Own Bank Account |
| `C_BANKACCOUNTDOC` | business | out | 2 |  |
| `C_BANKACCOUNT_ACCT` | business | out | 6 |  |
| `C_BANKACCOUNT_PROCESSOR` | business | out | 2 |  |
| `C_BANKSTATEMENT` | business | out | 2 |  |
| `C_BANKSTATEMENTLINE` | business | out | 2 |  |
| `C_BANKSTATEMENTLOADER` | business | out | 0 |  |
| `C_BANKSTATEMENTMATCHER` | business | out | 0 |  |
| `C_BANKTRANSFER` | business | out | 0 |  |
| [C_BPARTNER](Sales-C_BPARTNER) | business | in | 18 |  |
| [C_BPARTNER_LOCATION](Sales-C_BPARTNER_LOCATION) | business | in | 16 |  |
| `C_BPARTNER_PRODUCT` | business | out | 1 |  |
| `C_BP_BANKACCOUNT` | business | out | 1 | Default Payment Info |
| `C_BP_CUSTOMER_ACCT` | business | out | 36 |  |
| `C_BP_EDI` | business | out | 0 |  |
| `C_BP_EMPLOYEE_ACCT` | business | out | 17 |  |
| [C_BP_GROUP](Sales-C_BP_GROUP) | business | in | 3 |  |
| `C_BP_GROUP_ACCT` | business | out | 6 |  |
| `C_BP_RELATION` | business | out | 1 |  |
| `C_BP_SHIPPINGACCT` | business | out | 0 |  |
| `C_BP_VENDOR_ACCT` | business | out | 36 |  |
| `C_BP_WITHHOLDING` | business | out | 0 |  |
| `C_CALENDAR` | business | out | 1 |  |
| `C_CAMPAIGN` | business | out | 2 |  |
| `C_CAMPAIGN_TRL` | translation | out | 2 |  |
| `C_CASH` | business | out | 3 |  |
| `C_CASHBOOK` | business | out | 2 |  |
| `C_CASHBOOK_ACCT` | business | out | 4 |  |
| `C_CASHLINE` | business | out | 5 |  |
| `C_CASHPLAN` | business | out | 0 |  |
| `C_CASHPLANLINE` | business | out | 0 |  |
| `C_CHANNEL` | business | out | 2 |  |
| [C_CHARGE](Sales-C_CHARGE) | business | in | 3 |  |
| `C_CHARGETYPE` | business | out | 0 |  |
| `C_CHARGETYPE_DOCTYPE` | business | out | 0 |  |
| `C_CHARGE_ACCT` | business | out | 6 |  |
| `C_CHARGE_TRL` | translation | out | 3 |  |
| `C_CITY` | business | out | 1 |  |
| `C_COMMISSION` | business | out | 1 |  |
| `C_COMMISSIONAMT` | business | out | 0 |  |
| `C_COMMISSIONDETAIL` | business | out | 0 |  |
| `C_COMMISSIONLINE` | business | out | 1 |  |
| `C_COMMISSIONRUN` | business | out | 0 |  |
| `C_CONTACTACTIVITY` | business | out | 0 |  |
| `C_CONVERSIONTYPE` | business | out | 4 |  |
| `C_CONVERSION_RATE` | business | out | 4 |  |
| [C_COSTCENTER](Sales-C_COSTCENTER) | unclassified | in |  |  |
| [C_COUNTRY](Sales-C_COUNTRY) | business | in | 251 |  |
| `C_COUNTRYGROUP` | business | out | 0 |  |
| `C_COUNTRYGROUPCOUNTRY` | business | out | 0 |  |
| `C_COUNTRYGROUP_TRL` | translation | out | 0 |  |
| `C_COUNTRY_TRL` | translation | out | 251 |  |
| [C_CURRENCY](Sales-C_CURRENCY) | business | in | 175 |  |
| `C_CURRENCY_ACCT` | business | out | 0 |  |
| `C_CURRENCY_TRL` | translation | out | 175 |  |
| `C_CYCLE` | business | out | 2 |  |
| `C_CYCLEPHASE` | business | out | 10 |  |
| `C_CYCLESTEP` | business | out | 4 |  |
| [C_DEPARTMENT](Sales-C_DEPARTMENT) | unclassified | in |  |  |
| `C_DEPOSITBATCH` | business | out | 0 |  |
| `C_DEPOSITBATCHLINE` | business | out | 0 |  |
| `C_DOCBASEGROUP` | business | out | 0 |  |
| `C_DOCBASEGROUPLINE` | business | out | 0 |  |
| [C_DOCTYPE](Sales-C_DOCTYPE) | business | in | 52 |  |
| `C_DOCTYPECOUNTER` | business | out | 1 |  |
| `C_DOCTYPE_TRL` | translation | out | 52 |  |
| `C_DUNNING` | business | out | 2 |  |
| `C_DUNNINGLEVEL` | business | out | 2 |  |
| `C_DUNNINGLEVEL_TRL` | translation | out | 2 |  |
| `C_DUNNINGRUN` | business | out | 0 |  |
| `C_DUNNINGRUNENTRY` | business | out | 0 |  |
| `C_DUNNINGRUNLINE` | business | out | 0 |  |
| `C_ELEMENT` | business | out | 1 | Defines the element of an account key |
| `C_ELEMENTVALUE` | business | out | 379 | Element Values |
| `C_ELEMENTVALUE_TRL` | translation | out | 379 |  |
| `C_GREETING` | business | out | 1 |  |
| `C_GREETING_TRL` | translation | out | 1 |  |
| `C_INTERORG_ACCT` | business | out | 0 |  |
| [C_INVOICE](Sales-C_INVOICE) | business | in | 8 |  |
| `C_INVOICEBATCH` | business | out | 0 |  |
| `C_INVOICEBATCHLINE` | business | out | 0 |  |
| [C_INVOICELINE](Sales-C_INVOICELINE) | business | in | 24 |  |
| `C_INVOICEPAYSCHEDULE` | business | out | 2 |  |
| `C_INVOICESCHEDULE` | business | out | 1 |  |
| [C_INVOICETAX](Sales-C_INVOICETAX) | business | in | 8 |  |
| `C_JOB` | business | out | 4 |  |
| `C_JOBASSIGNMENT` | business | out | 0 |  |
| `C_JOBCATEGORY` | business | out | 4 |  |
| `C_JOBREMUNERATION` | business | out | 0 |  |
| `C_LANDEDCOST` | business | out | 0 |  |
| `C_LANDEDCOSTALLOCATION` | business | out | 0 |  |
| [C_LOCATION](Sales-C_LOCATION) | business | in | 34 |  |
| `C_NONBUSINESSDAY` | business | out | 1 |  |
| `C_ONLINETRXHISTORY` | business | out | 0 |  |
| `C_OPPORTUNITY` | business | out | 0 |  |
| [C_ORDER](Sales-C_ORDER) | business | in | 8 | Sales & Purchase Order |
| `C_ORDERLANDEDCOST` | business | out | 0 |  |
| `C_ORDERLANDEDCOSTALLOCATION` | business | out | 0 |  |
| [C_ORDERLINE](Sales-C_ORDERLINE) | business | in | 27 |  |
| `C_ORDERPAYSCHEDULE` | business | out | 0 |  |
| `C_ORDERSOURCE` | business | out | 0 |  |
| [C_ORDERTAX](Sales-C_ORDERTAX) | business | in | 8 |  |
| `C_ORGASSIGNMENT` | business | out | 0 |  |
| [C_PAYMENT](Sales-C_PAYMENT) | business | in | 2 | The Payment Line |
| `C_PAYMENTALLOCATE` | business | out | 0 |  |
| `C_PAYMENTBATCH` | business | out | 0 | For Batch Processing (usually payments or direct debit) |
| `C_PAYMENTPROCESSOR` | business | out | 2 | Process Definition for Payments/Receipts (Check, CC, etc.) |
| [C_PAYMENTTERM](Sales-C_PAYMENTTERM) | business | in | 5 |  |
| `C_PAYMENTTERM_TRL` | translation | out | 5 |  |
| `C_PAYMENTTRANSACTION` | business | out | 0 |  |
| `C_PAYSCHEDULE` | business | out | 2 |  |
| `C_PAYSELECTION` | business | out | 1 | Default values for PaySelectionLine |
| `C_PAYSELECTIONCHECK` | business | out | 1 |  |
| `C_PAYSELECTIONLINE` | business | out | 1 |  |
| `C_PERIOD` | business | out | 360 |  |
| `C_PERIODCONTROL` | business | out | 10464 |  |
| `C_PHASE` | business | out | 13 |  |
| `C_POS` | business | out | 1 |  |
| `C_POSKEY` | business | out | 163 |  |
| `C_POSKEYLAYOUT` | business | out | 5 |  |
| `C_POSPAYMENT` | business | out | 0 |  |
| `C_POSTENDERTYPE` | business | out | 0 |  |
| `C_PROJECT` | business | out | 2 |  |
| `C_PROJECTISSUE` | business | out | 0 |  |
| `C_PROJECTISSUEMA` | business | out | 0 |  |
| `C_PROJECTLINE` | business | out | 1 |  |
| `C_PROJECTPHASE` | business | out | 0 |  |
| `C_PROJECTTASK` | business | out | 0 |  |
| `C_PROJECTTYPE` | business | out | 4 |  |
| `C_PROJECT_ACCT` | business | out | 4 |  |
| `C_RECURRING` | business | out | 1 |  |
| `C_RECURRINGGROUP` | business | out | 0 |  |
| `C_RECURRING_RUN` | business | out | 0 |  |
| [C_REGION](Sales-C_REGION) | business | in | 399 |  |
| `C_REGION_TRL` | translation | out | 399 |  |
| `C_REMUNERATION` | business | out | 0 |  |
| `C_REVENUERECOGNITION` | business | out | 2 |  |
| `C_REVENUERECOGNITION_PLAN` | business | out | 0 | Based on on Plan, the GL Journals are generated |
| `C_REVENUERECOGNITION_RUN` | business | out | 0 |  |
| `C_REVENUERECOG_SERVICE` | business | out | 0 |  |
| `C_RFQ` | business | out | 1 |  |
| `C_RFQLINE` | business | out | 2 |  |
| `C_RFQLINEQTY` | business | out | 2 |  |
| `C_RFQRESPONSE` | business | out | 0 |  |
| `C_RFQRESPONSELINE` | business | out | 0 |  |
| `C_RFQRESPONSELINEQTY` | business | out | 0 |  |
| `C_RFQ_TOPIC` | business | out | 1 |  |
| `C_RFQ_TOPICSUBSCRIBER` | business | out | 2 |  |
| `C_RFQ_TOPICSUBSCRIBERONLY` | business | out | 0 |  |
| `C_SALESREGION` | business | out | 2 |  |
| `C_SALESREGION_TRL` | translation | out | 2 |  |
| `C_SALESSTAGE` | business | out | 0 |  |
| `C_SALESSTAGE_TRL` | translation | out | 0 |  |
| `C_SERVICELEVEL` | business | out | 0 |  |
| `C_SERVICELEVELLINE` | business | out | 0 |  |
| `C_SUBACCT` | business | out | 0 |  |
| `C_SUBSCRIPTION` | business | out | 0 |  |
| `C_SUBSCRIPTIONTYPE` | business | out | 0 |  |
| `C_SUBSCRIPTION_DELIVERY` | business | out | 0 |  |
| `C_TASK` | business | out | 9 |  |
| [C_TAX](Sales-C_TAX) | business | in | 6 |  |
| `C_TAXBASE` | business | out | 0 |  |
| [C_TAXCATEGORY](Sales-C_TAXCATEGORY) | business | in | 1 |  |
| `C_TAXCATEGORY_TRL` | translation | out | 1 |  |
| `C_TAXDECLARATION` | business | out | 0 |  |
| `C_TAXDECLARATIONACCT` | business | out | 0 |  |
| `C_TAXDECLARATIONLINE` | business | out | 0 |  |
| `C_TAXDEFINITION` | business | out | 0 |  |
| `C_TAXGROUP` | business | out | 0 |  |
| `C_TAXPOSTAL` | business | out | 0 |  |
| `C_TAXPROVIDER` | business | out | 0 |  |
| `C_TAXPROVIDERCFG` | business | out | 0 |  |
| `C_TAXTYPE` | business | out | 0 |  |
| `C_TAX_ACCT` | business | out | 12 |  |
| `C_TAX_TRL` | translation | out | 6 |  |
| [C_UOM](Sales-C_UOM) | business | in | 15 |  |
| `C_UOM_CONVERSION` | business | out | 1 |  |
| `C_UOM_TRL` | translation | out | 15 |  |
| `C_USERREMUNERATION` | business | out | 0 |  |
| `C_VALIDCOMBINATION` | business | out | 157 |  |
| `C_WITHHOLDING` | business | out | 0 | Withholding Certificate |
| `C_WITHHOLDING_ACCT` | business | out | 0 |  |
| `C_YEAR` | business | out | 30 |  |
