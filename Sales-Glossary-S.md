<!-- ekos-docs:managed -->
# Glossary S

| term | description | columns | stated in |
|---|---|---|---|
| **SHA256 Checksum** | SHA256 Checksum | [AD_ATTACHMENTFILE.SHA256CHECKSUM](Sales-AD_ATTACHMENTFILE) | `org.adempiere.base/src/org/compiere/model/X_AD_AttachmentFile.java:196` |
| **SKU** | Stock Keeping Unit | [M_PRODUCT.SKU](Sales-M_PRODUCT) | `org.adempiere.base/src/org/compiere/model/X_M_Product.java:1364` |
| **SMTP Authentication** | Your mail server requires Authentication | [AD_CLIENT.ISSMTPAUTHORIZATION](Sales-AD_CLIENT) | `org.adempiere.base/src/org/compiere/model/X_AD_Client.java:438` |
| **SMTP Port** | SMTP Port Number | [AD_CLIENT.SMTPPORT](Sales-AD_CLIENT) | `org.adempiere.base/src/org/compiere/model/X_AD_Client.java:664` |
| **SMTP SSL/TLS** | Use SSL/TLS for SMTP | [AD_CLIENT.ISSECURESMTP](Sales-AD_CLIENT) | `org.adempiere.base/src/org/compiere/model/X_AD_Client.java:415` |
| **SO Sub Type** | Sales Order Sub Type | [C_DOCTYPE.DOCSUBTYPESO](Sales-C_DOCTYPE) | `org.adempiere.base/src/org/compiere/model/X_C_DocType.java:608` |
| **SO Tax exempt** | Business partner is exempt from tax on sales | [C_BPARTNER.ISTAXEXEMPT](Sales-C_BPARTNER), [C_TAX.ISTAXEXEMPT](Sales-C_TAX) | `org.adempiere.base/src/org/compiere/model/X_C_BPartner.java:1006` |
| **SO/PO Type** | Sales Tax applies to sales situations, Purchase Tax to purchase situations | [C_TAX.SOPOTYPE](Sales-C_TAX) | `org.adempiere.base/src/org/compiere/model/X_C_Tax.java:625` |
| **Sales Lead** | This contact is a sales lead | [AD_USER.ISSALESLEAD](Sales-AD_USER) | `org.adempiere.base/src/org/compiere/model/X_AD_User.java:972` |
| **Sales Opportunity** | Sales Opportunity | [C_ORDER.C_OPPORTUNITY_ID](Sales-C_ORDER) | `org.adempiere.base/src/org/compiere/model/X_C_Order.java:905` |
| **Sales Order Line** | Sales Order Line | [C_INVOICELINE.C_ORDERLINE_ID](Sales-C_INVOICELINE), [C_ORDERLINE.C_ORDERLINE_ID](Sales-C_ORDERLINE), [M_INOUTLINE.C_ORDERLINE_ID](Sales-M_INOUTLINE) | `org.adempiere.base/src/org/compiere/model/X_C_InvoiceLine.java:613` |
| **Sales Price list** | This is a Sales Price List | [M_PRICELIST.ISSOPRICELIST](Sales-M_PRICELIST) | `org.adempiere.base/src/org/compiere/model/X_M_PriceList.java:282` |
| **Sales Region** | Sales coverage region | [C_BPARTNER_LOCATION.C_SALESREGION_ID](Sales-C_BPARTNER_LOCATION), [T_FACT_ACCT_HISTORY.C_SALESREGION_ID](Sales-T_FACT_ACCT_HISTORY) | `org.adempiere.base/src/org/compiere/model/X_C_BPartner_Location.java:265` |
| **Sales Representative** | Sales Representative or Company Agent | [AD_USER.SALESREP_ID](Sales-AD_USER), [C_BPARTNER.ISSALESREP](Sales-C_BPARTNER), [C_BPARTNER.SALESREP_ID](Sales-C_BPARTNER), [C_INVOICE.SALESREP_ID](Sales-C_INVOICE), [C_ORDER.SALESREP_ID](Sales-C_ORDER), [M_INOUT.SALESREP_ID](Sales-M_INOUT), [M_PRODUCT.SALESREP_ID](Sales-M_PRODUCT) | `org.adempiere.base/src/org/compiere/model/X_AD_User.java:1390` |
| **Sales Tax** | This is a sales tax (i.e. not a value added tax) | [C_TAX.ISSALESTAX](Sales-C_TAX) | `org.adempiere.base/src/org/compiere/model/X_C_Tax.java:453` |
| **Sales Transaction** | This is a Sales Transaction | [C_DOCTYPE.ISSOTRX](Sales-C_DOCTYPE), [C_INVOICE.ISSOTRX](Sales-C_INVOICE), [C_ORDER.ISSOTRX](Sales-C_ORDER), [M_INOUT.ISSOTRX](Sales-M_INOUT) | `org.adempiere.base/src/org/compiere/model/X_C_DocType.java:1099` |
| **Sales Volume in 1.000** | Total Volume of Sales in Thousands of Currency | [C_BPARTNER.SALESVOLUME](Sales-C_BPARTNER) | `org.adempiere.base/src/org/compiere/model/X_C_BPartner.java:1538` |
| **Salt** | Random data added to improve password hash effectiveness | [AD_USER.SALT](Sales-AD_USER) | `org.adempiere.base/src/org/compiere/model/X_AD_User.java:1412` |
| **Salt Algorithm** | Secure random algorithm use to generate password salt | [AD_USER.SALTALGORITHM](Sales-AD_USER) | `org.adempiere.base/src/org/compiere/model/X_AD_User.java:1428` |
| **Same Currency** | Same Currency | [C_CHARGE.ISSAMECURRENCY](Sales-C_CHARGE) | `org.adempiere.base/src/org/compiere/model/X_C_Charge.java:326` |
| **Same Tax** | Use the same tax as the main transaction | [C_CHARGE.ISSAMETAX](Sales-C_CHARGE) | `org.adempiere.base/src/org/compiere/model/X_C_Charge.java:348` |
| **Scrapped Quantity** | The Quantity scrapped due to QA issues | [M_INOUTLINE.SCRAPPEDQTY](Sales-M_INOUTLINE) | `org.adempiere.base/src/org/compiere/model/X_M_InOutLine.java:917` |
| **Search Key** | Search key for the record in the format required - must be unique | [AD_CLIENT.VALUE](Sales-AD_CLIENT), [AD_ORG.VALUE](Sales-AD_ORG), [AD_TABLEATTRIBUTE.VALUE](Sales-AD_TABLEATTRIBUTE), [AD_USER.VALUE](Sales-AD_USER), [C_BPARTNER.VALUE](Sales-C_BPARTNER), [C_BP_GROUP.VALUE](Sales-C_BP_GROUP), [C_COSTCENTER.VALUE](Sales-C_COSTCENTER), [C_DEPARTMENT.VALUE](Sales-C_DEPARTMENT), [C_PAYMENTTERM.VALUE](Sales-C_PAYMENTTERM), [M_PRODUCT.VALUE](Sales-M_PRODUCT), and 2 more | `org.adempiere.base/src/org/compiere/model/X_AD_Client.java:683` |
| **Security Question** | Security Question | [AD_USER.SECURITYQUESTION](Sales-AD_USER) | `org.adempiere.base/src/org/compiere/model/X_AD_User.java:1444` |
| **Selected** | Selected | [C_ORDER.ISSELECTED](Sales-C_ORDER) | `org.adempiere.base/src/org/compiere/model/X_C_Order.java:1801` |
| **Self-Service** | This is a Self-Service entry or this entry can be changed via Self-Service | [C_INVOICE.ISSELFSERVICE](Sales-C_INVOICE), [C_ORDER.ISSELFSERVICE](Sales-C_ORDER), [C_PAYMENT.ISSELFSERVICE](Sales-C_PAYMENT), [M_PRODUCT.ISSELFSERVICE](Sales-M_PRODUCT), [M_PRODUCT_CATEGORY.ISSELFSERVICE](Sales-M_PRODUCT_CATEGORY) | `org.adempiere.base/src/org/compiere/model/X_C_Invoice.java:1554` |
| **Send EMail** | Enable sending Document EMail | [C_BPARTNER.SENDEMAIL](Sales-C_BPARTNER), [C_INVOICE.SENDEMAIL](Sales-C_INVOICE), [C_ORDER.SENDEMAIL](Sales-C_ORDER), [M_INOUT.SENDEMAIL](Sales-M_INOUT) | `org.adempiere.base/src/org/compiere/model/X_C_BPartner.java:1557` |
| **Sequence** | Method of ordering records; lowest number comes first | [AD_ATTACHMENTFILE.SEQNO](Sales-AD_ATTACHMENTFILE) | `org.adempiere.base/src/org/compiere/model/X_AD_AttachmentFile.java:211` |
| **Share** | Share of Customer&#039;s business as a percentage | [C_BPARTNER.SHAREOFCUSTOMER](Sales-C_BPARTNER) | `org.adempiere.base/src/org/compiere/model/X_C_BPartner.java:1580` |
| **Shelf Depth** | Shelf depth required | [M_PRODUCT.SHELFDEPTH](Sales-M_PRODUCT) | `org.adempiere.base/src/org/compiere/model/X_M_Product.java:1467` |
| **Shelf Height** | Shelf height required | [M_PRODUCT.SHELFHEIGHT](Sales-M_PRODUCT) | `org.adempiere.base/src/org/compiere/model/X_M_Product.java:1486` |
| **Shelf Width** | Shelf width required | [M_PRODUCT.SHELFWIDTH](Sales-M_PRODUCT) | `org.adempiere.base/src/org/compiere/model/X_M_Product.java:1505` |
| **Ship Address** | Business Partner Shipment Address | [AD_USER.ISSHIPTO](Sales-AD_USER), [C_BPARTNER_LOCATION.ISSHIPTO](Sales-C_BPARTNER_LOCATION) | `org.adempiere.base/src/org/compiere/model/X_AD_User.java:995` |
| **Ship Date** | Shipment Date/Time | [M_INOUT.SHIPDATE](Sales-M_INOUT) | `org.adempiere.base/src/org/compiere/model/X_M_InOut.java:1888` |
| **Ship/Receipt Confirmation** | Require Ship or Receipt Confirmation before processing | [C_DOCTYPE.ISSHIPCONFIRM](Sales-C_DOCTYPE) | `org.adempiere.base/src/org/compiere/model/X_C_DocType.java:1122` |
| **Shipment/Receipt** | Material Shipment Document | [M_INOUT.M_INOUT_ID](Sales-M_INOUT), [M_INOUTLINE.M_INOUT_ID](Sales-M_INOUTLINE) | `org.adempiere.base/src/org/compiere/model/X_M_InOut.java:1352` |
| **Shipment/Receipt Line** | Line on Shipment or Receipt document | [C_INVOICELINE.M_INOUTLINE_ID](Sales-C_INVOICELINE), [M_INOUTLINE.M_INOUTLINE_ID](Sales-M_INOUTLINE) | `org.adempiere.base/src/org/compiere/model/X_C_InvoiceLine.java:957` |
| **Shipper** | Method or manner of product delivery | [C_ORDER.M_SHIPPER_ID](Sales-C_ORDER), [C_ORDERLINE.M_SHIPPER_ID](Sales-C_ORDERLINE), [M_INOUT.M_SHIPPER_ID](Sales-M_INOUT) | `org.adempiere.base/src/org/compiere/model/X_C_Order.java:1986` |
| **Shipper Account Number** | Shipper Account Number | [M_INOUT.SHIPPERACCOUNT](Sales-M_INOUT) | `org.adempiere.base/src/org/compiere/model/X_M_InOut.java:1904` |
| **Social Security No** | Payment Identification - Social Security No | [C_PAYMENT.A_IDENT_SSN](Sales-C_PAYMENT) | `org.adempiere.base/src/org/compiere/model/X_C_Payment.java:340` |
| **Sold** | Organization sells this product | [M_PRODUCT.ISSOLD](Sales-M_PRODUCT) | `org.adempiere.base/src/org/compiere/model/X_M_Product.java:922` |
| **Source Credit** | Source Credit Amount | [T_FACT_ACCT_HISTORY.AMTSOURCECR](Sales-T_FACT_ACCT_HISTORY) | `org.adempiere.base/src/org/compiere/model/X_T_Fact_Acct_History.java:234` |
| **Source Debit** | Source Debit Amount | [T_FACT_ACCT_HISTORY.AMTSOURCEDR](Sales-T_FACT_ACCT_HISTORY) | `org.adempiere.base/src/org/compiere/model/X_T_Fact_Acct_History.java:253` |
| **Source Warehouse** | Optional Warehouse to replenish from | [M_WAREHOUSE.M_WAREHOUSESOURCE_ID](Sales-M_WAREHOUSE) | `org.adempiere.base/src/org/compiere/model/X_M_Warehouse.java:292` |
| **Special Form** | Special Form | [AD_USERDEF_FORM.AD_FORM_ID](Sales-AD_USERDEF_FORM) | `org.adempiere.base/src/org/compiere/model/X_AD_UserDef_Form.java:117` |
| **Split when Difference** | Split document when there is a difference | [C_DOCTYPE.ISSPLITWHENDIFFERENCE](Sales-C_DOCTYPE) | `org.adempiere.base/src/org/compiere/model/X_C_DocType.java:1145` |
| **Standard Precision** | Rule for rounding  calculated amounts | [C_CURRENCY.STDPRECISION](Sales-C_CURRENCY), [C_UOM.STDPRECISION](Sales-C_UOM) | `org.adempiere.base/src/org/compiere/model/X_C_Currency.java:370` |
| **Standard Price** | Standard Price | [M_PRODUCTPRICE.PRICESTD](Sales-M_PRODUCTPRICE) | `org.adempiere.base/src/org/compiere/model/X_M_ProductPrice.java:257` |
| **Stocked** | Organization stocks this product | [M_PRODUCT.ISSTOCKED](Sales-M_PRODUCT) | `org.adempiere.base/src/org/compiere/model/X_M_Product.java:945` |
| **Sub Account** | Sub account for Element Value | [T_FACT_ACCT_HISTORY.C_SUBACCT_ID](Sales-T_FACT_ACCT_HISTORY) | `org.adempiere.base/src/org/compiere/model/X_T_Fact_Acct_History.java:741` |
| **Subscription Type** | Type of subscription | [M_PRODUCT.C_SUBSCRIPTIONTYPE_ID](Sales-M_PRODUCT) | `org.adempiere.base/src/org/compiere/model/X_M_Product.java:310` |
| **Summary Level** | This is a summary entity | [AD_ORG.ISSUMMARY](Sales-AD_ORG), [C_BPARTNER.ISSUMMARY](Sales-C_BPARTNER), [C_TAX.ISSUMMARY](Sales-C_TAX), [M_PRODUCT.ISSUMMARY](Sales-M_PRODUCT) | `org.adempiere.base/src/org/compiere/model/X_AD_Org.java:175` |
| **Supervisor** | Supervisor for this user/organization - used for escalation and approval | [AD_USER.SUPERVISOR_ID](Sales-AD_USER) | `org.adempiere.base/src/org/compiere/model/X_AD_User.java:1466` |
| **Support User** | Support User | [AD_USER.ISSUPPORTUSER](Sales-AD_USER) | `org.adempiere.base/src/org/compiere/model/X_AD_User.java:1018` |
| **Swift code** | Swift Code or BIC | [C_PAYMENT.SWIFTCODE](Sales-C_PAYMENT) | `org.adempiere.base/src/org/compiere/model/X_C_Payment.java:2210` |
| **Swipe** | Track 1 and 2 of the Credit Card | [C_PAYMENT.SWIPE](Sales-C_PAYMENT) | `org.adempiere.base/src/org/compiere/model/X_C_Payment.java:2226` |
| **Symbol** | Symbol of the currency (opt used for printing only) | [C_CURRENCY.CURSYMBOL](Sales-C_CURRENCY), [C_UOM.UOMSYMBOL](Sales-C_UOM) | `org.adempiere.base/src/org/compiere/model/X_C_Currency.java:214` |
