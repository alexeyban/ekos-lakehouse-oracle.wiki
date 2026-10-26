<!-- ekos-docs:managed -->
# Glossary I

| term | description | columns | stated in |
|---|---|---|---|
| **IBAN** | International Bank Account Number | [C_PAYMENT.IBAN](Sales-C_PAYMENT) | `org.adempiere.base/src/org/compiere/model/X_C_Payment.java:1480` |
| **ISDN** | ISDN or modem line | [C_BPARTNER_LOCATION.ISDN](Sales-C_BPARTNER_LOCATION) | `org.adempiere.base/src/org/compiere/model/X_C_BPartner_Location.java:318` |
| **ISO Alpha-3 Code** | ISO Alpha-3 country code - a three-letter code that represents a country name, which is usually more closely related to the country name | [C_COUNTRY.ISOCOUNTRYCODEALPHA3](Sales-C_COUNTRY) | `org.adempiere.base/src/org/compiere/model/X_C_Country.java:452` |
| **ISO Country Code** | Upper-case two-letter alphanumeric ISO Country code according to ISO 3166-1 | [C_COUNTRY.COUNTRYCODE](Sales-C_COUNTRY) | `org.adempiere.base/src/org/compiere/model/X_C_Country.java:262` |
| **ISO Currency Code** | Three letter ISO 4217 Code of the Currency | [C_CURRENCY.ISO_CODE](Sales-C_CURRENCY) | `org.adempiere.base/src/org/compiere/model/X_C_Currency.java:281` |
| **Image** | Image or Icon | [AD_USER.AD_IMAGE_ID](Sales-AD_USER) | `org.adempiere.base/src/org/compiere/model/X_AD_User.java:224` |
| **Image URL** | URL of  image | [AD_USERDEF_FORM.IMAGEURL](Sales-AD_USERDEF_FORM), [M_PRODUCT.IMAGEURL](Sales-M_PRODUCT) | `org.adempiere.base/src/org/compiere/model/X_AD_UserDef_Form.java:284` |
| **In Dispute** | Document is in dispute | [C_INVOICE.ISINDISPUTE](Sales-C_INVOICE), [M_INOUT.ISINDISPUTE](Sales-M_INOUT) | `org.adempiere.base/src/org/compiere/model/X_C_Invoice.java:1416` |
| **In Transit** | Movement is in transit | [C_DOCTYPE.ISINTRANSIT](Sales-C_DOCTYPE), [M_INOUT.ISINTRANSIT](Sales-M_INOUT), [M_WAREHOUSE.ISINTRANSIT](Sales-M_WAREHOUSE) | `org.adempiere.base/src/org/compiere/model/X_C_DocType.java:941` |
| **Indexed** | Index the document for the internal search engine | [C_DOCTYPE.ISINDEXED](Sales-C_DOCTYPE) | `org.adempiere.base/src/org/compiere/model/X_C_DocType.java:964` |
| **Info** | Response info | [C_PAYMENT.R_INFO](Sales-C_PAYMENT) | `org.adempiere.base/src/org/compiere/model/X_C_Payment.java:2042` |
| **Insurance** | Insurance | [M_INOUT.INSURANCE](Sales-M_INOUT) | `org.adempiere.base/src/org/compiere/model/X_M_InOut.java:1176` |
| **Inv Sub Type** | Inventory Sub Type | [C_DOCTYPE.DOCSUBTYPEINV](Sales-C_DOCTYPE) | `org.adempiere.base/src/org/compiere/model/X_C_DocType.java:573` |
| **Invoice** | Invoice Identifier | [C_ALLOCATIONLINE.C_INVOICE_ID](Sales-C_ALLOCATIONLINE), [C_INVOICE.C_INVOICE_ID](Sales-C_INVOICE), [C_INVOICELINE.C_INVOICE_ID](Sales-C_INVOICELINE), [C_INVOICETAX.C_INVOICE_ID](Sales-C_INVOICETAX), [C_PAYMENT.C_INVOICE_ID](Sales-C_PAYMENT), [M_INOUT.C_INVOICE_ID](Sales-M_INOUT) | `org.adempiere.base/src/org/compiere/model/X_C_AllocationLine.java:334` |
| **Invoice Address** | Business Partner Invoice/Bill Address | [AD_USER.ISBILLTO](Sales-AD_USER), [C_BPARTNER_LOCATION.ISBILLTO](Sales-C_BPARTNER_LOCATION) | `org.adempiere.base/src/org/compiere/model/X_AD_User.java:792` |
| **Invoice Contact** | Business Partner Contact for invoicing | [C_ORDER.BILL_USER_ID](Sales-C_ORDER) | `org.adempiere.base/src/org/compiere/model/X_C_Order.java:502` |
| **Invoice Line** | Invoice Detail Line | [C_INVOICELINE.C_INVOICELINE_ID](Sales-C_INVOICELINE) | `org.adempiere.base/src/org/compiere/model/X_C_InvoiceLine.java:532` |
| **Invoice Location** | Business Partner Location for invoicing | [C_ORDER.BILL_LOCATION_ID](Sales-C_ORDER) | `org.adempiere.base/src/org/compiere/model/X_C_Order.java:473` |
| **Invoice Partner** | Business Partner to be invoiced | [C_ORDER.BILL_BPARTNER_ID](Sales-C_ORDER) | `org.adempiere.base/src/org/compiere/model/X_C_Order.java:444` |
| **Invoice Print Format** | Print Format for printing Invoices | [C_BPARTNER.INVOICE_PRINTFORMAT_ID](Sales-C_BPARTNER) | `org.adempiere.base/src/org/compiere/model/X_C_BPartner.java:756` |
| **Invoice Rule** | Frequency and method of invoicing | [C_BPARTNER.INVOICERULE](Sales-C_BPARTNER), [C_ORDER.INVOICERULE](Sales-C_ORDER) | `org.adempiere.base/src/org/compiere/model/X_C_BPartner.java:732` |
| **Invoice Schedule** | Schedule for generating Invoices | [C_BPARTNER.C_INVOICESCHEDULE_ID](Sales-C_BPARTNER) | `org.adempiere.base/src/org/compiere/model/X_C_BPartner.java:414` |
| **Invoiced** | Is this invoiced? | [C_ORDER.ISINVOICED](Sales-C_ORDER), [M_INOUTLINE.ISINVOICED](Sales-M_INOUTLINE) | `org.adempiere.base/src/org/compiere/model/X_C_Order.java:1687` |
| **Is Fixed Asset Invoice** | Is Fixed Asset Invoice | [C_INVOICE.ISFIXEDASSETINVOICE](Sales-C_INVOICE), [C_INVOICELINE.ISFIXEDASSETINVOICE](Sales-C_INVOICELINE) | `org.adempiere.base/src/org/compiere/model/X_C_Invoice.java:1394` |
| **Is In Payroll** | Defined if any User Contact will be used for Calculate Payroll | [AD_USER.ISINPAYROLL](Sales-AD_USER) | `org.adempiere.base/src/org/compiere/model/X_AD_User.java:860` |
| **Is Manufacturer** | Indicate role of this Business partner as Manufacturer | [C_BPARTNER.ISMANUFACTURER](Sales-C_BPARTNER) | `org.adempiere.base/src/org/compiere/model/X_C_BPartner.java:869` |
| **Is Present For Product** | Is Present For Product | [M_PRICELIST.ISPRESENTFORPRODUCT](Sales-M_PRICELIST) | `org.adempiere.base/src/org/compiere/model/X_M_PriceList.java:408` |
| **Is Use ASP** | Is Use ASP | [AD_CLIENT.ISUSEASP](Sales-AD_CLIENT) | `org.adempiere.base/src/org/compiere/model/X_AD_Client.java:461` |
