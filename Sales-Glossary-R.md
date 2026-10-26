<!-- ekos-docs:managed -->
# Glossary R

| term | description | columns | stated in |
|---|---|---|---|
| **RMA** | Return Material Authorization | [C_INVOICE.M_RMA_ID](Sales-C_INVOICE), [M_INOUT.M_RMA_ID](Sales-M_INOUT) | `org.adempiere.base/src/org/compiere/model/X_C_Invoice.java:1659` |
| **RMA Line** | Return Material Authorization Line | [C_INVOICELINE.M_RMALINE_ID](Sales-C_INVOICELINE), [M_INOUTLINE.M_RMALINE_ID](Sales-M_INOUTLINE) | `org.adempiere.base/src/org/compiere/model/X_C_InvoiceLine.java:1015` |
| **Rate** | Currency Conversion Rate | [C_INVOICE.CURRENCYRATE](Sales-C_INVOICE), [C_PAYMENT.CURRENCYRATE](Sales-C_PAYMENT), [C_TAX.RATE](Sales-C_TAX) | `org.adempiere.base/src/org/compiere/model/X_C_Invoice.java:976` |
| **Rate Inquiry** | Rate Inquiry | [C_ORDER.SHIPPINGRATEINQUIRY](Sales-C_ORDER) | `org.adempiere.base/src/org/compiere/model/X_C_Order.java:2372` |
| **Rating** | Classification or Importance | [C_BPARTNER.RATING](Sales-C_BPARTNER) | `org.adempiere.base/src/org/compiere/model/X_C_BPartner.java:1394` |
| **Receipt** | This is a sales transaction (receipt) | [C_PAYMENT.ISRECEIPT](Sales-C_PAYMENT) | `org.adempiere.base/src/org/compiere/model/X_C_Payment.java:1657` |
| **Reconciled** | Payment is reconciled with bank statement | [C_PAYMENT.ISRECONCILED](Sales-C_PAYMENT) | `org.adempiere.base/src/org/compiere/model/X_C_Payment.java:1680` |
| **Record ID** | Direct internal record ID | [AD_TABLEATTRIBUTE.RECORD_ID](Sales-AD_TABLEATTRIBUTE), [T_FACT_ACCT_HISTORY.RECORD_ID](Sales-T_FACT_ACCT_HISTORY) | `org.adempiere.base/src/org/compiere/model/X_AD_TableAttribute.java:240` |
| **Reference** | Payment reference | [C_PAYMENT.R_PNREF](Sales-C_PAYMENT) | `org.adempiere.base/src/org/compiere/model/X_C_Payment.java:2058` |
| **Reference (DC)** | Payment Reference Delayed Capture | [C_PAYMENT.R_PNREF_DC](Sales-C_PAYMENT) | `org.adempiere.base/src/org/compiere/model/X_C_Payment.java:2074` |
| **Reference No** | Your customer or vendor number at the Business Partner&#039;s site | [C_BPARTNER.REFERENCENO](Sales-C_BPARTNER) | `org.adempiere.base/src/org/compiere/model/X_C_BPartner.java:1410` |
| **Referenced Invoice** | Referenced Invoice | [C_INVOICE.REF_INVOICE_ID](Sales-C_INVOICE) | `org.adempiere.base/src/org/compiere/model/X_C_Invoice.java:1817` |
| **Referenced Invoice Line** | Referenced Invoice Line | [C_INVOICELINE.REF_INVOICELINE_ID](Sales-C_INVOICELINE) | `org.adempiere.base/src/org/compiere/model/X_C_InvoiceLine.java:1209` |
| **Referenced Order** | Reference to corresponding Sales/Purchase Order | [C_ORDER.REF_ORDER_ID](Sales-C_ORDER) | `org.adempiere.base/src/org/compiere/model/X_C_Order.java:2298` |
| **Referenced Order Line** | Reference to corresponding Sales/Purchase Order | [C_ORDERLINE.REF_ORDERLINE_ID](Sales-C_ORDERLINE) | `org.adempiere.base/src/org/compiere/model/X_C_OrderLine.java:1365` |
| **Referenced Payment** | Referenced Payment | [C_PAYMENT.REF_PAYMENT_ID](Sales-C_PAYMENT) | `org.adempiere.base/src/org/compiere/model/X_C_Payment.java:2144` |
| **Referenced Shipment** | Referenced Shipment | [M_INOUT.REF_INOUT_ID](Sales-M_INOUT) | `org.adempiere.base/src/org/compiere/model/X_M_InOut.java:1702` |
| **Referenced Shipment Line** | Referenced Shipment Line | [M_INOUTLINE.REF_INOUTLINE_ID](Sales-M_INOUTLINE) | `org.adempiere.base/src/org/compiere/model/X_M_InOutLine.java:867` |
| **Region** | Name of the Region | [C_COUNTRY.REGIONNAME](Sales-C_COUNTRY), [C_LOCATION.C_REGION_ID](Sales-C_LOCATION), [C_LOCATION.REGIONNAME](Sales-C_LOCATION), [C_REGION.C_REGION_ID](Sales-C_REGION), [C_TAX.C_REGION_ID](Sales-C_TAX) | `org.adempiere.base/src/org/compiere/model/X_C_Country.java:705` |
| **Related Invoice** | Related Invoice | [C_INVOICE.RELATEDINVOICE_ID](Sales-C_INVOICE) | `org.adempiere.base/src/org/compiere/model/X_C_Invoice.java:1845` |
| **Remit-To Address** | Business Partner payment address | [C_BPARTNER_LOCATION.ISREMITTO](Sales-C_BPARTNER_LOCATION) | `org.adempiere.base/src/org/compiere/model/X_C_BPartner_Location.java:402` |
| **Replenishment Class** | Custom class to calculate Quantity to Order | [M_WAREHOUSE.REPLENISHMENTCLASS](Sales-M_WAREHOUSE) | `org.adempiere.base/src/org/compiere/model/X_M_Warehouse.java:375` |
| **Replication Strategy** | Data Replication Strategy | [AD_CLIENT.AD_REPLICATIONSTRATEGY_ID](Sales-AD_CLIENT), [AD_ORG.AD_REPLICATIONSTRATEGY_ID](Sales-AD_ORG) | `org.adempiere.base/src/org/compiere/model/X_AD_Client.java:248` |
| **Request EMail** | EMail address to send automated mails from or receive mails for automated processing (fully qualified) | [AD_CLIENT.REQUESTEMAIL](Sales-AD_CLIENT) | `org.adempiere.base/src/org/compiere/model/X_AD_Client.java:584` |
| **Request Folder** | EMail folder to process incoming emails; if empty INBOX is used | [AD_CLIENT.REQUESTFOLDER](Sales-AD_CLIENT) | `org.adempiere.base/src/org/compiere/model/X_AD_Client.java:600` |
| **Request User** | User Name (ID) of the email owner | [AD_CLIENT.REQUESTUSER](Sales-AD_CLIENT) | `org.adempiere.base/src/org/compiere/model/X_AD_Client.java:616` |
| **Request User Password** | Password of the user name (ID) for mail processing | [AD_CLIENT.REQUESTUSERPW](Sales-AD_CLIENT) | `org.adempiere.base/src/org/compiere/model/X_AD_Client.java:632` |
| **Requires Tax Certificate** | This tax rate requires the Business Partner to be tax exempt | [C_TAX.REQUIRESTAXCERTIFICATE](Sales-C_TAX) | `org.adempiere.base/src/org/compiere/model/X_C_Tax.java:594` |
| **Reservation Locator** | Reservation Locator (just for reporting purposes) | [M_WAREHOUSE.M_RESERVELOCATOR_ID](Sales-M_WAREHOUSE) | `org.adempiere.base/src/org/compiere/model/X_M_Warehouse.java:263` |
| **Reserved Quantity** | Reserved Quantity | [C_ORDERLINE.QTYRESERVED](Sales-C_ORDERLINE) | `org.adempiere.base/src/org/compiere/model/X_C_OrderLine.java:1304` |
| **Resource** | Resource | [M_PRODUCT.S_RESOURCE_ID](Sales-M_PRODUCT) | `org.adempiere.base/src/org/compiere/model/X_M_Product.java:1416` |
| **Resource Assignment** | Resource Assignment | [C_INVOICELINE.S_RESOURCEASSIGNMENT_ID](Sales-C_INVOICELINE), [C_ORDERLINE.S_RESOURCEASSIGNMENT_ID](Sales-C_ORDERLINE) | `org.adempiere.base/src/org/compiere/model/X_C_InvoiceLine.java:1230` |
| **Response Message** | Response message | [C_PAYMENT.R_RESPMSG](Sales-C_PAYMENT) | `org.adempiere.base/src/org/compiere/model/X_C_Payment.java:2090` |
| **Result** | Result of the action taken | [C_LOCATION.RESULT](Sales-C_LOCATION), [C_PAYMENT.R_RESULT](Sales-C_PAYMENT) | `org.adempiere.base/src/org/compiere/model/X_C_Location.java:454` |
| **Return Location** | Return Location | [M_INOUT.RETURNLOCATION_ID](Sales-M_INOUT) | `org.adempiere.base/src/org/compiere/model/X_M_InOut.java:1758` |
| **Return Partner** | Return Partner | [M_INOUT.RETURNBPARTNER_ID](Sales-M_INOUT) | `org.adempiere.base/src/org/compiere/model/X_M_InOut.java:1730` |
| **Return User/Contact** | Return User/Contact | [M_INOUT.RETURNUSER_ID](Sales-M_INOUT) | `org.adempiere.base/src/org/compiere/model/X_M_InOut.java:1786` |
| **Revenue Recognition** | Method for recording revenue | [M_PRODUCT.C_REVENUERECOGNITION_ID](Sales-M_PRODUCT) | `org.adempiere.base/src/org/compiere/model/X_M_Product.java:281` |
| **Revenue Recognition Amt** | Revenue Recognition Amount | [C_INVOICELINE.RRAMT](Sales-C_INVOICELINE), [C_ORDERLINE.RRAMT](Sales-C_ORDERLINE) | `org.adempiere.base/src/org/compiere/model/X_C_InvoiceLine.java:1174` |
| **Revenue Recognition Start** | Revenue Recognition Start Date | [C_INVOICELINE.RRSTARTDATE](Sales-C_INVOICELINE), [C_ORDERLINE.RRSTARTDATE](Sales-C_ORDERLINE) | `org.adempiere.base/src/org/compiere/model/X_C_InvoiceLine.java:1193` |
| **Reversal ID** | ID of document reversal | [C_ALLOCATIONHDR.REVERSAL_ID](Sales-C_ALLOCATIONHDR), [C_INVOICE.REVERSAL_ID](Sales-C_INVOICE), [C_PAYMENT.REVERSAL_ID](Sales-C_PAYMENT), [M_INOUT.REVERSAL_ID](Sales-M_INOUT) | `org.adempiere.base/src/org/compiere/model/X_C_AllocationHdr.java:578` |
| **Reversal Line** | Use to keep the reversal line ID for reversing costing purpose | [M_INOUTLINE.REVERSALLINE_ID](Sales-M_INOUTLINE) | `org.adempiere.base/src/org/compiere/model/X_M_InOutLine.java:895` |
| **Reverse Address Lines** | Print Address in reverse Order | [C_COUNTRY.ISADDRESSLINESREVERSE](Sales-C_COUNTRY) | `org.adempiere.base/src/org/compiere/model/X_C_Country.java:491` |
| **Reverse Local Address Lines** | Print Local Address in reverse Order | [C_COUNTRY.ISADDRESSLINESLOCALREVERSE](Sales-C_COUNTRY) | `org.adempiere.base/src/org/compiere/model/X_C_Country.java:468` |
| **Role** | Responsibility Role | [AD_USERDEF_FORM.AD_ROLE_ID](Sales-AD_USERDEF_FORM) | `org.adempiere.base/src/org/compiere/model/X_AD_UserDef_Form.java:165` |
| **Round Off Factor** | Used to Round Off Payment Amount | [C_CURRENCY.ROUNDOFFFACTOR](Sales-C_CURRENCY) | `org.adempiere.base/src/org/compiere/model/X_C_Currency.java:351` |
| **Routing No** | Bank Routing Number | [C_PAYMENT.ROUTINGNO](Sales-C_PAYMENT) | `org.adempiere.base/src/org/compiere/model/X_C_Payment.java:2194` |
| **Rule** | Rule | [C_TAX.AD_RULE_ID](Sales-C_TAX) | `org.adempiere.base/src/org/compiere/model/X_C_Tax.java:169` |
