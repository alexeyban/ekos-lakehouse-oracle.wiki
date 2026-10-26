<!-- ekos-docs:managed -->
# Glossary G

| term | description | columns | stated in |
|---|---|---|---|
| **GL Category** | General Ledger Category | [C_DOCTYPE.GL_CATEGORY_ID](Sales-C_DOCTYPE), [T_FACT_ACCT_HISTORY.GL_CATEGORY_ID](Sales-T_FACT_ACCT_HISTORY) | `org.adempiere.base/src/org/compiere/model/X_C_DocType.java:667` |
| **Generate Invoice** | Automatically Generate Invoice after (Sales/Purchase) Order completed | [C_DOCTYPE.ISAUTOGENERATEINVOICE](Sales-C_DOCTYPE) | `org.adempiere.base/src/org/compiere/model/X_C_DocType.java:781` |
| **Generate Shipment** | Automatically Generate Shipment after (Sales/Purchase) Order completed | [C_DOCTYPE.ISAUTOGENERATEINOUT](Sales-C_DOCTYPE) | `org.adempiere.base/src/org/compiere/model/X_C_DocType.java:758` |
| **Generate To** | Generate To | [C_INVOICE.GENERATETO](Sales-C_INVOICE), [M_INOUT.GENERATETO](Sales-M_INOUT) | `org.adempiere.base/src/org/compiere/model/X_C_Invoice.java:1286` |
| **Grace Days** | Days after due date to send first dunning letter | [C_PAYMENTTERM.GRACEDAYS](Sales-C_PAYMENTTERM) | `org.adempiere.base/src/org/compiere/model/X_C_PaymentTerm.java:386` |
| **Grand Total** | Total amount of document | [C_INVOICE.GRANDTOTAL](Sales-C_INVOICE), [C_ORDER.GRANDTOTAL](Sales-C_ORDER) | `org.adempiere.base/src/org/compiere/model/X_C_Invoice.java:1302` |
| **Greeting** | Greeting to print on correspondence | [AD_USER.C_GREETING_ID](Sales-AD_USER), [C_BPARTNER.C_GREETING_ID](Sales-C_BPARTNER) | `org.adempiere.base/src/org/compiere/model/X_AD_User.java:498` |
| **Group1** | Group1 | [M_PRODUCT.GROUP1](Sales-M_PRODUCT) | `org.adempiere.base/src/org/compiere/model/X_M_Product.java:525` |
| **Group2** | Group2 | [M_PRODUCT.GROUP2](Sales-M_PRODUCT) | `org.adempiere.base/src/org/compiere/model/X_M_Product.java:540` |
| **Guarantee Days** | Number of days the product is guaranteed or available | [M_PRODUCT.GUARANTEEDAYS](Sales-M_PRODUCT) | `org.adempiere.base/src/org/compiere/model/X_M_Product.java:555` |
