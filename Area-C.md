<!-- ekos-docs:managed -->
# Area C

198 table(s), 197 in scope.

```mermaid
erDiagram
  C_ACCTSCHEMA ||--o{ C_ACCTSCHEMA_ELEMENT : ""
  C_ACCTSCHEMA ||--o{ C_VALIDCOMBINATION : ""
  C_ACTIVITY ||--o{ C_ACCTSCHEMA_ELEMENT : ""
  C_ACTIVITY ||--o{ C_CASHPLANLINE : ""
  C_ACTIVITY ||--o{ C_INVOICE : ""
  C_ACTIVITY ||--o{ C_INVOICEBATCHLINE : ""
  C_ACTIVITY ||--o{ C_INVOICELINE : ""
  C_ACTIVITY ||--o{ C_ORDER : ""
  C_ACTIVITY ||--o{ C_ORDERLINE : ""
  C_ACTIVITY ||--o{ C_PAYMENT : ""
  C_ACTIVITY ||--o{ C_PAYMENTTRANSACTION : ""
  C_ACTIVITY ||--o{ C_PROJECT : ""
  C_ACTIVITY ||--o{ C_VALIDCOMBINATION : ""
  C_BANKACCOUNT ||--o{ C_BANKTRANSFER : ""
  C_BANKACCOUNT ||--o{ C_CASHLINE : ""
  C_BANKACCOUNT ||--o{ C_ELEMENTVALUE : ""
  C_BANKACCOUNT ||--o{ C_PAYMENT : ""
  C_BANKACCOUNT ||--o{ C_PAYMENTTRANSACTION : ""
  C_BANKTRANSFER ||--o{ C_ALLOCATIONLINE : ""
  C_BANKTRANSFER ||--o{ C_PAYMENT : ""
  C_BPARTNER ||--o{ C_ACCTSCHEMA_ELEMENT : ""
  C_BPARTNER ||--o{ C_ALLOCATIONLINE : ""
  C_BPARTNER ||--o{ C_BANKSTATEMENTLINE : ""
  C_BPARTNER ||--o{ C_BANKTRANSFER : ""
  C_BPARTNER ||--o{ C_BPARTNER : ""
  C_BPARTNER ||--o{ C_BPARTNER_LOCATION : ""
  C_BPARTNER ||--o{ C_CASHPLANLINE : ""
  C_BPARTNER ||--o{ C_CHARGE : ""
  C_BPARTNER ||--o{ C_INVOICE : ""
  C_BPARTNER ||--o{ C_INVOICEBATCHLINE : ""
  C_BPARTNER ||--o{ C_ORDER : ""
  C_BPARTNER ||--o{ C_ORDERLINE : ""
  C_BPARTNER ||--o{ C_PAYMENT : ""
  C_BPARTNER ||--o{ C_PAYMENTTRANSACTION : ""
  C_BPARTNER ||--o{ C_PROJECT : ""
  C_BPARTNER ||--o{ C_VALIDCOMBINATION : ""
  C_BPARTNER_LOCATION ||--o{ C_INVOICE : ""
  C_BPARTNER_LOCATION ||--o{ C_INVOICEBATCHLINE : ""
  C_BPARTNER_LOCATION ||--o{ C_ORDER : ""
  C_BPARTNER_LOCATION ||--o{ C_ORDERLINE : ""
  C_BPARTNER_LOCATION ||--o{ C_PROJECT : ""
  C_CAMPAIGN ||--o{ C_ACCTSCHEMA_ELEMENT : ""
  C_CAMPAIGN ||--o{ C_CASHPLANLINE : ""
  C_CAMPAIGN ||--o{ C_INVOICE : ""
  C_CAMPAIGN ||--o{ C_INVOICELINE : ""
  C_CAMPAIGN ||--o{ C_ORDER : ""
  C_CAMPAIGN ||--o{ C_ORDERLINE : ""
  C_CAMPAIGN ||--o{ C_PAYMENT : ""
  C_CAMPAIGN ||--o{ C_PAYMENTTRANSACTION : ""
  C_CAMPAIGN ||--o{ C_PROJECT : ""
  C_CAMPAIGN ||--o{ C_VALIDCOMBINATION : ""
  C_CASHLINE ||--o{ C_ALLOCATIONLINE : ""
  C_CASHLINE ||--o{ C_INVOICE : ""
  C_CASHLINE ||--o{ C_ORDER : ""
  C_CASHPLANLINE ||--o{ C_INVOICE : ""
  C_CASHPLANLINE ||--o{ C_ORDER : ""
  C_CHARGE ||--o{ C_ALLOCATIONLINE : ""
  C_CHARGE ||--o{ C_BANKSTATEMENTLINE : ""
  C_CHARGE ||--o{ C_BANKTRANSFER : ""
  C_CHARGE ||--o{ C_CASHLINE : ""
  C_CHARGE ||--o{ C_CASHPLANLINE : ""
  C_CHARGE ||--o{ C_INVOICE : ""
  C_CHARGE ||--o{ C_INVOICEBATCHLINE : ""
  C_CHARGE ||--o{ C_INVOICELINE : ""
  C_CHARGE ||--o{ C_ORDER : ""
  C_CHARGE ||--o{ C_ORDERLINE : ""
  C_CHARGE ||--o{ C_PAYMENT : ""
  C_CHARGE ||--o{ C_PAYMENTTRANSACTION : ""
  C_COUNTRY ||--o{ C_COUNTRY : ""
  C_COUNTRY ||--o{ C_LOCATION : ""
  C_COUNTRY ||--o{ C_TAX : ""
  C_CURRENCY ||--o{ C_ACCTSCHEMA : ""
  C_CURRENCY ||--o{ C_BANKACCOUNT : ""
  C_CURRENCY ||--o{ C_BANKSTATEMENTLINE : ""
  C_CURRENCY ||--o{ C_BANKTRANSFER : ""
  C_CURRENCY ||--o{ C_CASHLINE : ""
  C_CURRENCY ||--o{ C_COUNTRY : ""
  C_CURRENCY ||--o{ C_ELEMENTVALUE : ""
  C_CURRENCY ||--o{ C_INVOICE : ""
  C_CURRENCY ||--o{ C_ORDER : ""
  C_CURRENCY ||--o{ C_ORDERLINE : ""
  C_CURRENCY ||--o{ C_PAYMENT : ""
  C_CURRENCY ||--o{ C_PAYMENTTRANSACTION : ""
  C_CURRENCY ||--o{ C_PROJECT : ""
  C_DOCTYPE ||--o{ C_DOCTYPE : ""
  C_DOCTYPE ||--o{ C_INVOICE : ""
  C_DOCTYPE ||--o{ C_INVOICEBATCHLINE : ""
  C_DOCTYPE ||--o{ C_ORDER : ""
  C_DOCTYPE ||--o{ C_PAYMENT : ""
  C_ELEMENTVALUE ||--o{ C_ACCTSCHEMA_ELEMENT : ""
  C_ELEMENTVALUE ||--o{ C_CASHPLANLINE : ""
  C_ELEMENTVALUE ||--o{ C_INVOICE : ""
  C_ELEMENTVALUE ||--o{ C_INVOICEBATCHLINE : ""
  C_ELEMENTVALUE ||--o{ C_INVOICELINE : ""
  C_ELEMENTVALUE ||--o{ C_ORDER : ""
  C_ELEMENTVALUE ||--o{ C_ORDERLINE : ""
  C_ELEMENTVALUE ||--o{ C_PAYMENT : ""
  C_ELEMENTVALUE ||--o{ C_PAYMENTTRANSACTION : ""
  C_ELEMENTVALUE ||--o{ C_VALIDCOMBINATION : ""
  C_INVOICE ||--o{ C_ALLOCATIONLINE : ""
  C_INVOICE ||--o{ C_BANKSTATEMENTLINE : ""
  C_INVOICE ||--o{ C_CASHLINE : ""
  C_INVOICE ||--o{ C_INVOICE : ""
  C_INVOICE ||--o{ C_INVOICEBATCHLINE : ""
  C_INVOICE ||--o{ C_INVOICELINE : ""
  C_INVOICE ||--o{ C_PAYMENT : ""
  C_INVOICE ||--o{ C_PAYMENTTRANSACTION : ""
  C_INVOICELINE ||--o{ C_INVOICEBATCHLINE : ""
  C_INVOICELINE ||--o{ C_INVOICELINE : ""
  C_LOCATION ||--o{ C_ACCTSCHEMA_ELEMENT : ""
  C_LOCATION ||--o{ C_BPARTNER_LOCATION : ""
  C_LOCATION ||--o{ C_VALIDCOMBINATION : ""
  C_ORDER ||--o{ C_ALLOCATIONLINE : ""
  C_ORDER ||--o{ C_INVOICE : ""
  C_ORDER ||--o{ C_ORDER : ""
  C_ORDER ||--o{ C_ORDERLINE : ""
  C_ORDER ||--o{ C_PAYMENT : ""
  C_ORDER ||--o{ C_PAYMENTTRANSACTION : ""
  C_ORDER ||--o{ C_PROJECTPHASE : ""
  C_ORDERLINE ||--o{ C_INVOICELINE : ""
  C_ORDERLINE ||--o{ C_ORDERLINE : ""
  C_PAYMENT ||--o{ C_ALLOCATIONLINE : ""
  C_PAYMENT ||--o{ C_BANKSTATEMENTLINE : ""
  C_PAYMENT ||--o{ C_CASHLINE : ""
  C_PAYMENT ||--o{ C_INVOICE : ""
  C_PAYMENT ||--o{ C_ORDER : ""
  C_PAYMENT ||--o{ C_PAYMENT : ""
  C_PAYMENT ||--o{ C_PAYMENTTRANSACTION : ""
  C_PAYMENTTERM ||--o{ C_BPARTNER : ""
  C_PAYMENTTERM ||--o{ C_INVOICE : ""
  C_PAYMENTTERM ||--o{ C_ORDER : ""
  C_PAYMENTTERM ||--o{ C_PROJECT : ""
  C_PAYMENTTRANSACTION ||--o{ C_PAYMENTTRANSACTION : ""
  C_PROJECT ||--o{ C_ACCTSCHEMA_ELEMENT : ""
  C_PROJECT ||--o{ C_CASHPLANLINE : ""
  C_PROJECT ||--o{ C_INVOICE : ""
  C_PROJECT ||--o{ C_INVOICEBATCHLINE : ""
  C_PROJECT ||--o{ C_INVOICELINE : ""
  C_PROJECT ||--o{ C_ORDER : ""
  C_PROJECT ||--o{ C_ORDERLINE : ""
  C_PROJECT ||--o{ C_PAYMENT : ""
  C_PROJECT ||--o{ C_PAYMENTTRANSACTION : ""
  C_PROJECT ||--o{ C_PROJECTPHASE : ""
  C_PROJECT ||--o{ C_VALIDCOMBINATION : ""
  C_PROJECTPHASE ||--o{ C_CASHPLANLINE : ""
  C_PROJECTPHASE ||--o{ C_INVOICELINE : ""
  C_PROJECTPHASE ||--o{ C_ORDERLINE : ""
  C_TAX ||--o{ C_INVOICEBATCHLINE : ""
  C_TAX ||--o{ C_INVOICELINE : ""
  C_TAX ||--o{ C_ORDERLINE : ""
  C_TAX ||--o{ C_TAX : ""
```

The diagram shows the 30 most connected tables; 167 more are listed below.

| table | class | scope | rows | description |
|---|---|---|---|---|
| [C_1099BOX](C_1099BOX) | business | in | 0 |  |
| [C_ACCTPROCESSOR](C_ACCTPROCESSOR) | business | in | 1 |  |
| `C_ACCTPROCESSORLOG` | log | out | 0 |  |
| [C_ACCTSCHEMA](C_ACCTSCHEMA) | business | in | 2 |  |
| [C_ACCTSCHEMA_DEFAULT](C_ACCTSCHEMA_DEFAULT) | business | in | 2 |  |
| [C_ACCTSCHEMA_ELEMENT](C_ACCTSCHEMA_ELEMENT) | business | in | 12 |  |
| [C_ACCTSCHEMA_GL](C_ACCTSCHEMA_GL) | business | in | 2 |  |
| [C_ACTIVITY](C_ACTIVITY) | business | in | 0 |  |
| [C_ACTIVITY_TRL](C_ACTIVITY_TRL) | translation | in | 0 |  |
| [C_ADDRESSTRANSACTION](C_ADDRESSTRANSACTION) | business | in | 0 |  |
| [C_ADDRESSVALIDATION](C_ADDRESSVALIDATION) | business | in | 0 |  |
| [C_ADDRESSVALIDATIONCFG](C_ADDRESSVALIDATIONCFG) | business | in | 0 |  |
| [C_ALLOCATIONHDR](C_ALLOCATIONHDR) | business | in | 2 |  |
| [C_ALLOCATIONLINE](C_ALLOCATIONLINE) | business | in | 2 | The total of Amount+DiscountAmt+WriteOffAmt is the receivables/payables |
| [C_BANK](C_BANK) | business | in | 2 |  |
| [C_BANKACCOUNT](C_BANKACCOUNT) | business | in | 3 | Own Bank Account |
| [C_BANKACCOUNTDOC](C_BANKACCOUNTDOC) | business | in | 2 |  |
| [C_BANKACCOUNT_ACCT](C_BANKACCOUNT_ACCT) | business | in | 6 |  |
| [C_BANKACCOUNT_PROCESSOR](C_BANKACCOUNT_PROCESSOR) | business | in | 2 |  |
| [C_BANKSTATEMENT](C_BANKSTATEMENT) | business | in | 2 |  |
| [C_BANKSTATEMENTLINE](C_BANKSTATEMENTLINE) | business | in | 2 |  |
| [C_BANKSTATEMENTLOADER](C_BANKSTATEMENTLOADER) | business | in | 0 |  |
| [C_BANKSTATEMENTMATCHER](C_BANKSTATEMENTMATCHER) | business | in | 0 |  |
| [C_BANKTRANSFER](C_BANKTRANSFER) | business | in | 0 |  |
| [C_BPARTNER](C_BPARTNER) | business | in | 18 |  |
| [C_BPARTNER_LOCATION](C_BPARTNER_LOCATION) | business | in | 16 |  |
| [C_BPARTNER_PRODUCT](C_BPARTNER_PRODUCT) | business | in | 1 |  |
| [C_BP_BANKACCOUNT](C_BP_BANKACCOUNT) | business | in | 1 | Default Payment Info |
| [C_BP_CUSTOMER_ACCT](C_BP_CUSTOMER_ACCT) | business | in | 36 |  |
| [C_BP_EDI](C_BP_EDI) | business | in | 0 |  |
| [C_BP_EMPLOYEE_ACCT](C_BP_EMPLOYEE_ACCT) | business | in | 17 |  |
| [C_BP_GROUP](C_BP_GROUP) | business | in | 3 |  |
| [C_BP_GROUP_ACCT](C_BP_GROUP_ACCT) | business | in | 6 |  |
| [C_BP_RELATION](C_BP_RELATION) | business | in | 1 |  |
| [C_BP_SHIPPINGACCT](C_BP_SHIPPINGACCT) | business | in | 0 |  |
| [C_BP_VENDOR_ACCT](C_BP_VENDOR_ACCT) | business | in | 36 |  |
| [C_BP_WITHHOLDING](C_BP_WITHHOLDING) | business | in | 0 |  |
| [C_CALENDAR](C_CALENDAR) | business | in | 1 |  |
| [C_CAMPAIGN](C_CAMPAIGN) | business | in | 2 |  |
| [C_CAMPAIGN_TRL](C_CAMPAIGN_TRL) | translation | in | 2 |  |
| [C_CASH](C_CASH) | business | in | 3 |  |
| [C_CASHBOOK](C_CASHBOOK) | business | in | 2 |  |
| [C_CASHBOOK_ACCT](C_CASHBOOK_ACCT) | business | in | 4 |  |
| [C_CASHLINE](C_CASHLINE) | business | in | 5 |  |
| [C_CASHPLAN](C_CASHPLAN) | business | in | 0 |  |
| [C_CASHPLANLINE](C_CASHPLANLINE) | business | in | 0 |  |
| [C_CHANNEL](C_CHANNEL) | business | in | 2 |  |
| [C_CHARGE](C_CHARGE) | business | in | 3 |  |
| [C_CHARGETYPE](C_CHARGETYPE) | business | in | 0 |  |
| [C_CHARGETYPE_DOCTYPE](C_CHARGETYPE_DOCTYPE) | business | in | 0 |  |
| [C_CHARGE_ACCT](C_CHARGE_ACCT) | business | in | 6 |  |
| [C_CHARGE_TRL](C_CHARGE_TRL) | translation | in | 3 |  |
| [C_CITY](C_CITY) | business | in | 1 |  |
| [C_COMMISSION](C_COMMISSION) | business | in | 1 |  |
| [C_COMMISSIONAMT](C_COMMISSIONAMT) | business | in | 0 |  |
| [C_COMMISSIONDETAIL](C_COMMISSIONDETAIL) | business | in | 0 |  |
| [C_COMMISSIONLINE](C_COMMISSIONLINE) | business | in | 1 |  |
| [C_COMMISSIONRUN](C_COMMISSIONRUN) | business | in | 0 |  |
| [C_CONTACTACTIVITY](C_CONTACTACTIVITY) | business | in | 0 |  |
| [C_CONVERSIONTYPE](C_CONVERSIONTYPE) | business | in | 4 |  |
| [C_CONVERSION_RATE](C_CONVERSION_RATE) | business | in | 4 |  |
| [C_COSTCENTER](C_COSTCENTER) | unclassified | in |  |  |
| [C_COUNTRY](C_COUNTRY) | business | in | 251 |  |
| [C_COUNTRYGROUP](C_COUNTRYGROUP) | business | in | 0 |  |
| [C_COUNTRYGROUPCOUNTRY](C_COUNTRYGROUPCOUNTRY) | business | in | 0 |  |
| [C_COUNTRYGROUP_TRL](C_COUNTRYGROUP_TRL) | translation | in | 0 |  |
| [C_COUNTRY_TRL](C_COUNTRY_TRL) | translation | in | 251 |  |
| [C_CURRENCY](C_CURRENCY) | business | in | 175 |  |
| [C_CURRENCY_ACCT](C_CURRENCY_ACCT) | business | in | 0 |  |
| [C_CURRENCY_TRL](C_CURRENCY_TRL) | translation | in | 175 |  |
| [C_CYCLE](C_CYCLE) | business | in | 2 |  |
| [C_CYCLEPHASE](C_CYCLEPHASE) | business | in | 10 |  |
| [C_CYCLESTEP](C_CYCLESTEP) | business | in | 4 |  |
| [C_DEPARTMENT](C_DEPARTMENT) | unclassified | in |  |  |
| [C_DEPOSITBATCH](C_DEPOSITBATCH) | business | in | 0 |  |
| [C_DEPOSITBATCHLINE](C_DEPOSITBATCHLINE) | business | in | 0 |  |
| [C_DOCBASEGROUP](C_DOCBASEGROUP) | business | in | 0 |  |
| [C_DOCBASEGROUPLINE](C_DOCBASEGROUPLINE) | business | in | 0 |  |
| [C_DOCTYPE](C_DOCTYPE) | business | in | 52 |  |
| [C_DOCTYPECOUNTER](C_DOCTYPECOUNTER) | business | in | 1 |  |
| [C_DOCTYPE_TRL](C_DOCTYPE_TRL) | translation | in | 52 |  |
| [C_DUNNING](C_DUNNING) | business | in | 2 |  |
| [C_DUNNINGLEVEL](C_DUNNINGLEVEL) | business | in | 2 |  |
| [C_DUNNINGLEVEL_TRL](C_DUNNINGLEVEL_TRL) | translation | in | 2 |  |
| [C_DUNNINGRUN](C_DUNNINGRUN) | business | in | 0 |  |
| [C_DUNNINGRUNENTRY](C_DUNNINGRUNENTRY) | business | in | 0 |  |
| [C_DUNNINGRUNLINE](C_DUNNINGRUNLINE) | business | in | 0 |  |
| [C_ELEMENT](C_ELEMENT) | business | in | 1 | Defines the element of an account key |
| [C_ELEMENTVALUE](C_ELEMENTVALUE) | business | in | 379 | Element Values |
| [C_ELEMENTVALUE_TRL](C_ELEMENTVALUE_TRL) | translation | in | 379 |  |
| [C_GREETING](C_GREETING) | business | in | 1 |  |
| [C_GREETING_TRL](C_GREETING_TRL) | translation | in | 1 |  |
| [C_INTERORG_ACCT](C_INTERORG_ACCT) | business | in | 0 |  |
| [C_INVOICE](C_INVOICE) | business | in | 8 |  |
| [C_INVOICEBATCH](C_INVOICEBATCH) | business | in | 0 |  |
| [C_INVOICEBATCHLINE](C_INVOICEBATCHLINE) | business | in | 0 |  |
| [C_INVOICELINE](C_INVOICELINE) | business | in | 24 |  |
| [C_INVOICEPAYSCHEDULE](C_INVOICEPAYSCHEDULE) | business | in | 2 |  |
| [C_INVOICESCHEDULE](C_INVOICESCHEDULE) | business | in | 1 |  |
| [C_INVOICETAX](C_INVOICETAX) | business | in | 8 |  |
| [C_JOB](C_JOB) | business | in | 4 |  |
| [C_JOBASSIGNMENT](C_JOBASSIGNMENT) | business | in | 0 |  |
| [C_JOBCATEGORY](C_JOBCATEGORY) | business | in | 4 |  |
| [C_JOBREMUNERATION](C_JOBREMUNERATION) | business | in | 0 |  |
| [C_LANDEDCOST](C_LANDEDCOST) | business | in | 0 |  |
| [C_LANDEDCOSTALLOCATION](C_LANDEDCOSTALLOCATION) | business | in | 0 |  |
| [C_LOCATION](C_LOCATION) | business | in | 34 |  |
| [C_NONBUSINESSDAY](C_NONBUSINESSDAY) | business | in | 1 |  |
| [C_ONLINETRXHISTORY](C_ONLINETRXHISTORY) | business | in | 0 |  |
| [C_OPPORTUNITY](C_OPPORTUNITY) | business | in | 0 |  |
| [C_ORDER](C_ORDER) | business | in | 8 | Sales & Purchase Order |
| [C_ORDERLANDEDCOST](C_ORDERLANDEDCOST) | business | in | 0 |  |
| [C_ORDERLANDEDCOSTALLOCATION](C_ORDERLANDEDCOSTALLOCATION) | business | in | 0 |  |
| [C_ORDERLINE](C_ORDERLINE) | business | in | 27 |  |
| [C_ORDERPAYSCHEDULE](C_ORDERPAYSCHEDULE) | business | in | 0 |  |
| [C_ORDERSOURCE](C_ORDERSOURCE) | business | in | 0 |  |
| [C_ORDERTAX](C_ORDERTAX) | business | in | 8 |  |
| [C_ORGASSIGNMENT](C_ORGASSIGNMENT) | business | in | 0 |  |
| [C_PAYMENT](C_PAYMENT) | business | in | 2 | The Payment Line |
| [C_PAYMENTALLOCATE](C_PAYMENTALLOCATE) | business | in | 0 |  |
| [C_PAYMENTBATCH](C_PAYMENTBATCH) | business | in | 0 | For Batch Processing (usually payments or direct debit) |
| [C_PAYMENTPROCESSOR](C_PAYMENTPROCESSOR) | business | in | 2 | Process Definition for Payments/Receipts (Check, CC, etc.) |
| [C_PAYMENTTERM](C_PAYMENTTERM) | business | in | 5 |  |
| [C_PAYMENTTERM_TRL](C_PAYMENTTERM_TRL) | translation | in | 5 |  |
| [C_PAYMENTTRANSACTION](C_PAYMENTTRANSACTION) | business | in | 0 |  |
| [C_PAYSCHEDULE](C_PAYSCHEDULE) | business | in | 2 |  |
| [C_PAYSELECTION](C_PAYSELECTION) | business | in | 1 | Default values for PaySelectionLine |
| [C_PAYSELECTIONCHECK](C_PAYSELECTIONCHECK) | business | in | 1 |  |
| [C_PAYSELECTIONLINE](C_PAYSELECTIONLINE) | business | in | 1 |  |
| [C_PERIOD](C_PERIOD) | business | in | 360 |  |
| [C_PERIODCONTROL](C_PERIODCONTROL) | business | in | 10464 |  |
| [C_PHASE](C_PHASE) | business | in | 13 |  |
| [C_POS](C_POS) | business | in | 1 |  |
| [C_POSKEY](C_POSKEY) | business | in | 163 |  |
| [C_POSKEYLAYOUT](C_POSKEYLAYOUT) | business | in | 5 |  |
| [C_POSPAYMENT](C_POSPAYMENT) | business | in | 0 |  |
| [C_POSTENDERTYPE](C_POSTENDERTYPE) | business | in | 0 |  |
| [C_PROJECT](C_PROJECT) | business | in | 2 |  |
| [C_PROJECTISSUE](C_PROJECTISSUE) | business | in | 0 |  |
| [C_PROJECTISSUEMA](C_PROJECTISSUEMA) | business | in | 0 |  |
| [C_PROJECTLINE](C_PROJECTLINE) | business | in | 1 |  |
| [C_PROJECTPHASE](C_PROJECTPHASE) | business | in | 0 |  |
| [C_PROJECTTASK](C_PROJECTTASK) | business | in | 0 |  |
| [C_PROJECTTYPE](C_PROJECTTYPE) | business | in | 4 |  |
| [C_PROJECT_ACCT](C_PROJECT_ACCT) | business | in | 4 |  |
| [C_RECURRING](C_RECURRING) | business | in | 1 |  |
| [C_RECURRINGGROUP](C_RECURRINGGROUP) | business | in | 0 |  |
| [C_RECURRING_RUN](C_RECURRING_RUN) | business | in | 0 |  |
| [C_REGION](C_REGION) | business | in | 399 |  |
| [C_REGION_TRL](C_REGION_TRL) | translation | in | 399 |  |
| [C_REMUNERATION](C_REMUNERATION) | business | in | 0 |  |
| [C_REVENUERECOGNITION](C_REVENUERECOGNITION) | business | in | 2 |  |
| [C_REVENUERECOGNITION_PLAN](C_REVENUERECOGNITION_PLAN) | business | in | 0 | Based on on Plan, the GL Journals are generated |
| [C_REVENUERECOGNITION_RUN](C_REVENUERECOGNITION_RUN) | business | in | 0 |  |
| [C_REVENUERECOG_SERVICE](C_REVENUERECOG_SERVICE) | business | in | 0 |  |
| [C_RFQ](C_RFQ) | business | in | 1 |  |
| [C_RFQLINE](C_RFQLINE) | business | in | 2 |  |
| [C_RFQLINEQTY](C_RFQLINEQTY) | business | in | 2 |  |
| [C_RFQRESPONSE](C_RFQRESPONSE) | business | in | 0 |  |
| [C_RFQRESPONSELINE](C_RFQRESPONSELINE) | business | in | 0 |  |
| [C_RFQRESPONSELINEQTY](C_RFQRESPONSELINEQTY) | business | in | 0 |  |
| [C_RFQ_TOPIC](C_RFQ_TOPIC) | business | in | 1 |  |
| [C_RFQ_TOPICSUBSCRIBER](C_RFQ_TOPICSUBSCRIBER) | business | in | 2 |  |
| [C_RFQ_TOPICSUBSCRIBERONLY](C_RFQ_TOPICSUBSCRIBERONLY) | business | in | 0 |  |
| [C_SALESREGION](C_SALESREGION) | business | in | 2 |  |
| [C_SALESREGION_TRL](C_SALESREGION_TRL) | translation | in | 2 |  |
| [C_SALESSTAGE](C_SALESSTAGE) | business | in | 0 |  |
| [C_SALESSTAGE_TRL](C_SALESSTAGE_TRL) | translation | in | 0 |  |
| [C_SERVICELEVEL](C_SERVICELEVEL) | business | in | 0 |  |
| [C_SERVICELEVELLINE](C_SERVICELEVELLINE) | business | in | 0 |  |
| [C_SUBACCT](C_SUBACCT) | business | in | 0 |  |
| [C_SUBSCRIPTION](C_SUBSCRIPTION) | business | in | 0 |  |
| [C_SUBSCRIPTIONTYPE](C_SUBSCRIPTIONTYPE) | business | in | 0 |  |
| [C_SUBSCRIPTION_DELIVERY](C_SUBSCRIPTION_DELIVERY) | business | in | 0 |  |
| [C_TASK](C_TASK) | business | in | 9 |  |
| [C_TAX](C_TAX) | business | in | 6 |  |
| [C_TAXBASE](C_TAXBASE) | business | in | 0 |  |
| [C_TAXCATEGORY](C_TAXCATEGORY) | business | in | 1 |  |
| [C_TAXCATEGORY_TRL](C_TAXCATEGORY_TRL) | translation | in | 1 |  |
| [C_TAXDECLARATION](C_TAXDECLARATION) | business | in | 0 |  |
| [C_TAXDECLARATIONACCT](C_TAXDECLARATIONACCT) | business | in | 0 |  |
| [C_TAXDECLARATIONLINE](C_TAXDECLARATIONLINE) | business | in | 0 |  |
| [C_TAXDEFINITION](C_TAXDEFINITION) | business | in | 0 |  |
| [C_TAXGROUP](C_TAXGROUP) | business | in | 0 |  |
| [C_TAXPOSTAL](C_TAXPOSTAL) | business | in | 0 |  |
| [C_TAXPROVIDER](C_TAXPROVIDER) | business | in | 0 |  |
| [C_TAXPROVIDERCFG](C_TAXPROVIDERCFG) | business | in | 0 |  |
| [C_TAXTYPE](C_TAXTYPE) | business | in | 0 |  |
| [C_TAX_ACCT](C_TAX_ACCT) | business | in | 12 |  |
| [C_TAX_TRL](C_TAX_TRL) | translation | in | 6 |  |
| [C_UOM](C_UOM) | business | in | 15 |  |
| [C_UOM_CONVERSION](C_UOM_CONVERSION) | business | in | 1 |  |
| [C_UOM_TRL](C_UOM_TRL) | translation | in | 15 |  |
| [C_USERREMUNERATION](C_USERREMUNERATION) | business | in | 0 |  |
| [C_VALIDCOMBINATION](C_VALIDCOMBINATION) | business | in | 157 |  |
| [C_WITHHOLDING](C_WITHHOLDING) | business | in | 0 | Withholding Certificate |
| [C_WITHHOLDING_ACCT](C_WITHHOLDING_ACCT) | business | in | 0 |  |
| [C_YEAR](C_YEAR) | business | in | 30 |  |
