<!-- ekos-docs:managed -->
# Glossary L

| term | description | columns | stated in |
|---|---|---|---|
| **LDAP User Name** | User Name used for authorization via LDAP (directory) services | [AD_USER.LDAPUSER](Sales-AD_USER) | `org.adempiere.base/src/org/compiere/model/X_AD_User.java:1063` |
| **Language** | Language for this entity | [AD_CLIENT.AD_LANGUAGE](Sales-AD_CLIENT), [AD_USERDEF_FORM.AD_LANGUAGE](Sales-AD_USERDEF_FORM), [C_BPARTNER.AD_LANGUAGE](Sales-C_BPARTNER), [C_COUNTRY.AD_LANGUAGE](Sales-C_COUNTRY) | `org.adempiere.base/src/org/compiere/model/X_AD_Client.java:196` |
| **Last Contact** | Date this individual was last contacted | [AD_USER.LASTCONTACT](Sales-AD_USER) | `org.adempiere.base/src/org/compiere/model/X_AD_User.java:1079` |
| **Last Result** | Result of last contact | [AD_USER.LASTRESULT](Sales-AD_USER) | `org.adempiere.base/src/org/compiere/model/X_AD_User.java:1095` |
| **Lead Source** | The source of this lead/opportunity | [AD_USER.LEADSOURCE](Sales-AD_USER) | `org.adempiere.base/src/org/compiere/model/X_AD_User.java:1131` |
| **Lead Source Description** | Additional information on the source of this lead/opportunity | [AD_USER.LEADSOURCEDESCRIPTION](Sales-AD_USER) | `org.adempiere.base/src/org/compiere/model/X_AD_User.java:1148` |
| **Lead Status** | The status of this lead/opportunity in the sales cycle | [AD_USER.LEADSTATUS](Sales-AD_USER) | `org.adempiere.base/src/org/compiere/model/X_AD_User.java:1176` |
| **Lead Status Description** | Additional information on the status of this lead/opportunity | [AD_USER.LEADSTATUSDESCRIPTION](Sales-AD_USER) | `org.adempiere.base/src/org/compiere/model/X_AD_User.java:1193` |
| **Limit Price** | Lowest price for a product | [C_INVOICELINE.PRICELIMIT](Sales-C_INVOICELINE), [C_ORDERLINE.PRICELIMIT](Sales-C_ORDERLINE), [M_PRODUCTPRICE.PRICELIMIT](Sales-M_PRODUCTPRICE) | `org.adempiere.base/src/org/compiere/model/X_C_InvoiceLine.java:1075` |
| **Line Amount** | Line Extended Amount (Quantity * Actual Price) without Freight and Charges | [C_INVOICELINE.LINENETAMT](Sales-C_INVOICELINE), [C_ORDERLINE.LINENETAMT](Sales-C_ORDERLINE) | `org.adempiere.base/src/org/compiere/model/X_C_InvoiceLine.java:883` |
| **Line ID** | Transaction line ID (internal) | [T_FACT_ACCT_HISTORY.LINE_ID](Sales-T_FACT_ACCT_HISTORY) | `org.adempiere.base/src/org/compiere/model/X_T_Fact_Acct_History.java:1027` |
| **Line No** | Unique line for this document | [C_INVOICELINE.LINE](Sales-C_INVOICELINE), [C_ORDERLINE.LINE](Sales-C_ORDERLINE), [M_INOUTLINE.LINE](Sales-M_INOUTLINE) | `org.adempiere.base/src/org/compiere/model/X_C_InvoiceLine.java:864` |
| **Line Total** | Total line amount incl. Tax | [C_INVOICELINE.LINETOTALAMT](Sales-C_INVOICELINE) | `org.adempiere.base/src/org/compiere/model/X_C_InvoiceLine.java:902` |
| **Linked Order** | This field links a sales order to the purchase order that is generated from it. | [C_ORDER.LINK_ORDER_ID](Sales-C_ORDER) | `org.adempiere.base/src/org/compiere/model/X_C_Order.java:1899` |
| **Linked Order Line** | This field links a sales order line to the purchase order line that is generated from it. | [C_ORDERLINE.LINK_ORDERLINE_ID](Sales-C_ORDERLINE) | `org.adempiere.base/src/org/compiere/model/X_C_OrderLine.java:925` |
| **Linked Organization** | The Business Partner is another Organization for explicit Inter-Org transactions | [C_BPARTNER.AD_ORGBP_ID](Sales-C_BPARTNER) | `org.adempiere.base/src/org/compiere/model/X_C_BPartner.java:201` |
| **List Price** | List Price | [C_INVOICELINE.PRICELIST](Sales-C_INVOICELINE), [C_ORDERLINE.PRICELIST](Sales-C_ORDERLINE), [M_PRODUCTPRICE.PRICELIST](Sales-M_PRODUCTPRICE) | `org.adempiere.base/src/org/compiere/model/X_C_InvoiceLine.java:1094` |
| **Local Address Format** | Format for printing this Address locally | [C_COUNTRY.DISPLAYSEQUENCELOCAL](Sales-C_COUNTRY) | `org.adempiere.base/src/org/compiere/model/X_C_Country.java:310` |
| **Location From** | Location that inventory was moved from | [T_FACT_ACCT_HISTORY.C_LOCFROM_ID](Sales-T_FACT_ACCT_HISTORY) | `org.adempiere.base/src/org/compiere/model/X_T_Fact_Acct_History.java:538` |
| **Location To** | Location that inventory was moved to | [T_FACT_ACCT_HISTORY.C_LOCTO_ID](Sales-T_FACT_ACCT_HISTORY) | `org.adempiere.base/src/org/compiere/model/X_T_Fact_Acct_History.java:567` |
| **Locator** | Warehouse Locator | [M_INOUTLINE.M_LOCATOR_ID](Sales-M_INOUTLINE), [M_PRODUCT.M_LOCATOR_ID](Sales-M_PRODUCT), [T_FACT_ACCT_HISTORY.M_LOCATOR_ID](Sales-T_FACT_ACCT_HISTORY) | `org.adempiere.base/src/org/compiere/model/X_M_InOutLine.java:708` |
| **Locked** | Locked | [AD_USER.ISLOCKED](Sales-AD_USER) | `org.adempiere.base/src/org/compiere/model/X_AD_User.java:883` |
| **Login Prefix** | Login Prefix | [AD_CLIENT.LOGINPREFIX](Sales-AD_CLIENT) | `org.adempiere.base/src/org/compiere/model/X_AD_Client.java:506` |
| **Logo** | Logo | [C_BPARTNER.LOGO_ID](Sales-C_BPARTNER) | `org.adempiere.base/src/org/compiere/model/X_C_BPartner.java:1052` |
| **Lost Sales Qty** | Quantity of potential sales | [C_ORDERLINE.QTYLOSTSALES](Sales-C_ORDERLINE) | `org.adempiere.base/src/org/compiere/model/X_C_OrderLine.java:1266` |
| **Low Level** | The Low Level is used to calculate the material plan and determines if a net requirement should be exploited | [M_PRODUCT.LOWLEVEL](Sales-M_PRODUCT) | `org.adempiere.base/src/org/compiere/model/X_M_Product.java:1037` |
