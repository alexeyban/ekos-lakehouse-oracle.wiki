<!-- ekos-docs:managed -->
# Glossary Q

| term | description | columns | stated in |
|---|---|---|---|
| **Quantity** | The Quantity Entered is based on the selected UoM | [C_INVOICELINE.QTYENTERED](Sales-C_INVOICELINE), [C_ORDERLINE.QTYENTERED](Sales-C_ORDERLINE), [M_INOUTLINE.QTYENTERED](Sales-M_INOUTLINE), [T_FACT_ACCT_HISTORY.QTY](Sales-T_FACT_ACCT_HISTORY) | `org.adempiere.base/src/org/compiere/model/X_C_InvoiceLine.java:1136` |
| **Quantity Invoiced** | Invoiced Quantity | [C_INVOICELINE.QTYINVOICED](Sales-C_INVOICELINE), [C_ORDERLINE.QTYINVOICED](Sales-C_ORDERLINE) | `org.adempiere.base/src/org/compiere/model/X_C_InvoiceLine.java:1155` |
| **Quotation** | Quotation used for generating this order | [C_ORDER.QUOTATIONORDER_ID](Sales-C_ORDER) | `org.adempiere.base/src/org/compiere/model/X_C_Order.java:2269` |
