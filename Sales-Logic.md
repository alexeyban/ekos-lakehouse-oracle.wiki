<!-- ekos-docs:managed -->
# Logic

92 routine(s); a name defined in the database and in files is shown once, the database's first.

| routine | language | origin | fidelity | reads | writes |
|---|---|---|---|---|---|
| [acctBalance](Sales-acctBalance()) | plsql | live | statements | c_elementvalue |  |
| [addDays](Sales-addDays()) | plsql | live | statements |  |  |
| [add_missing_translations](Sales-add_missing_translations()) | plpgsql | file | statements | ad_column, ad_table |  |
| [add_months](Sales-add_months()) | plpgsql | file | statements |  |  |
| [adempiere.adddays](Sales-adempiere.adddays()) | plpgsql | file | statements |  |  |
| [adempiere.altercolumn](Sales-adempiere.altercolumn()) | plpgsql | file | statements | information_schema.role_table_grants, pg_attribute, pg_class, pg_depend, pg_namespace, pg_rewrite, pg_type |  |
| [adempiere.paymenttermduedate](Sales-adempiere.paymenttermduedate()) | plpgsql | file | statements | c_paymentterm |  |
| [adempiere.subtractdays](Sales-adempiere.subtractdays()) | plpgsql | file | statements |  |  |
| [AD_Column_Sync](Sales-AD_Column_Sync()) | plsql | live | partial | ad_column, ad_table, user_tab_columns, user_tables | ad_pinstance |
| [AD_Sequence_Doc](Sales-AD_Sequence_Doc()) | plsql | live | statements |  | ad_sequence |
| [AD_Sequence_DocType](Sales-AD_Sequence_DocType()) | plsql | live | statements | c_doctype | ad_sequence |
| [AD_Sequence_Next](Sales-AD_Sequence_Next()) | plsql | live | statements |  | ad_sequence |
| [AD_Synchronize](Sales-AD_Synchronize()) | plsql | file | statements | ad_client, ad_column, ad_element, ad_element_trl, ad_field, ad_form, ad_form_trl, ad_language, ad_menu, ad_printformat, ad_printformatitem, ad_process, ad_process_para, ad_process_trl, ad_tab, ad_table, ad_task, ad_task_trl, ad_wf_node, ad_window, ad_window_trl, ad_workflow, ad_workflow_trl | ad_column, ad_column_trl, ad_element, ad_element_trl, ad_field, ad_field_trl, ad_menu, ad_menu_trl, ad_pinstance, ad_printformatitem, ad_printformatitem_trl, ad_process_para, ad_process_para_trl, ad_table, ad_table_trl, ad_wf_node, ad_wf_node_trl |
| [altercolumn](Sales-altercolumn()) | plpgsql | file | statements | pg_attribute, pg_class, pg_depend, pg_rewrite, pg_type |  |
| [asu_get1099bucket](Sales-asu_get1099bucket()) | plpgsql | file | statements | asu_1099box, c_doctype, c_invoice, c_invoiceline |  |
| [BOMPRICELIMIT](Sales-BOMPRICELIMIT()) | plsql | live | statements | m_productprice |  |
| [BOMPRICELIST](Sales-BOMPRICELIST()) | plsql | live | statements | m_productprice |  |
| [BOMPRICESTD](Sales-BOMPRICESTD()) | plsql | live | statements | m_productprice |  |
| [BOMQTYAVAILABLE](Sales-BOMQTYAVAILABLE()) | plsql | live | statements |  |  |
| [bomQtyAvailableASI](Sales-bomQtyAvailableASI()) | plpgsql | file | statements |  |  |
| [BOMQTYONHAND](Sales-BOMQTYONHAND()) | plsql | live | statements | c_uom, m_locator, m_product, m_storageonhand |  |
| [BomqtyonhandASI](Sales-BomqtyonhandASI()) | plpgsql | file | statements | c_uom, m_locator, m_product, m_storage, pp_product_bom, pp_product_bomline |  |
| [BOMQTYONHANDFORRESERVATION](Sales-BOMQTYONHANDFORRESERVATION()) | plsql | live | statements | c_uom, m_locator, m_locatortype, m_product, m_storageonhand |  |
| [BOMQTYORDERED](Sales-BOMQTYORDERED()) | plsql | live | statements | c_uom, m_locator, m_product, m_storagereservation |  |
| [BomqtyorderedASI](Sales-BomqtyorderedASI()) | plsql | file | statements | c_uom, m_locator, m_product, m_storage |  |
| [BOMQTYRESERVED](Sales-BOMQTYRESERVED()) | plsql | live | statements | c_uom, m_locator, m_product, m_storagereservation |  |
| [BomqtyreservedASI](Sales-BomqtyreservedASI()) | plsql | file | statements | c_uom, m_locator, m_product, m_storage |  |
| [bpartnerRemitLocation](Sales-bpartnerRemitLocation()) | plsql | live | statements | c_bpartner_location |  |
| [charAt](Sales-charAt()) | plsql | live | statements |  |  |
| [Cleanup](Sales-Cleanup()) | plsql | file | statements |  | ad_find, ad_pinstance |
| [currencyBase](Sales-currencyBase()) | plsql | live | statements | ad_clientinfo, c_acctschema |  |
| [currencyConvert](Sales-currencyConvert()) | plsql | live | statements |  |  |
| [currencyConvertInvoice](Sales-currencyConvertInvoice()) | plsql | live | statements | ad_clientinfo, c_acctschema, c_invoice |  |
| [currencyConvertPayment](Sales-currencyConvertPayment()) | plsql | live | statements | ad_clientinfo, c_acctschema, c_payment_v |  |
| [currencyRate](Sales-currencyRate()) | plsql | live | statements | c_conversiontype, c_currency |  |
| [currencyRound](Sales-currencyRound()) | plsql | live | statements | c_currency |  |
| [C_AcctSchema_Default_Copy](Sales-C_AcctSchema_Default_Copy()) | plsql | live | statements | c_bankaccount, c_bankaccount_acct, c_bp_employee_acct, c_bp_group, c_bp_group_acct, c_bpartner, c_cashbook, c_cashbook_acct, c_charge, c_charge_acct, c_project, c_project_acct, c_tax, c_tax_acct, c_withholding, c_withholding_acct, m_product_category, m_product_category_acct, m_warehouse, m_warehouse_acct | ad_pinstance, c_bankaccount_acct, c_bp_employee_acct, c_bp_group_acct, c_cashbook_acct, c_charge_acct, c_project_acct, c_tax_acct, c_withholding_acct, m_product_category_acct, m_warehouse_acct |
| [C_BP_Group_Acct_Copy](Sales-C_BP_Group_Acct_Copy()) | plsql | live | statements | c_bp_customer_acct, c_bp_vendor_acct, c_bpartner | ad_pinstance, c_bp_customer_acct, c_bp_vendor_acct |
| [C_ORDER_DRILLDOWN](Sales-C_ORDER_DRILLDOWN()) | plsql | live | statements |  | ad_pinstance, t_spool |
| [daysBetween](Sales-daysBetween()) | plsql | live | statements |  |  |
| [DBA_AfterImport](Sales-DBA_AfterImport()) | plsql | live | statements | user_tables |  |
| [DBA_Cleanup](Sales-DBA_Cleanup()) | plsql | live | statements | ad_table, user_tab_cols, user_tables |  |
| [DBA_ConstraintCmd](Sales-DBA_ConstraintCmd()) | plsql | live | statements | user_cons_columns, user_constraints |  |
| [DBA_DisplayType](Sales-DBA_DisplayType()) | plsql | live | statements |  |  |
| [DBA_Recompile](Sales-DBA_Recompile()) | plsql | live | statements | user_objects | ad_pinstance |
| [delete_ad_archive_binary](Sales-delete_ad_archive_binary()) | plpgsql | file | statements |  |  |
| [delete_ad_attachment_binary](Sales-delete_ad_attachment_binary()) | plpgsql | file | statements |  |  |
| [delete_ad_image_binary](Sales-delete_ad_image_binary()) | plpgsql | file | statements |  |  |
| [documentNo](Sales-documentNo()) | plsql | live | statements | c_order, dd_order, m_forecast, m_requisition, pp_mrp, pp_order |  |
| [Fact_Acct_Balance_Update](Sales-Fact_Acct_Balance_Update()) | plsql | live | statements | fact_acct | fact_acct_balance |
| [firstOf](Sales-firstOf()) | plsql | live | statements |  |  |
| [forbid_multiple_rows_in_dbreplicasyncverifier](Sales-forbid_multiple_rows_in_dbreplicasyncverifier()) | plpgsql | file | statements | dbreplicasyncverifier |  |
| [generate_insert_as](Sales-generate_insert_as()) | plsql | file | statements | all_objects, all_tab_columns |  |
| [generate_uuid](Sales-generate_uuid()) | plsql | live | statements |  |  |
| [get1099bucket](Sales-get1099bucket()) | plsql | live | statements | c_1099box, c_doctype, c_invoice, c_invoiceline |  |
| [getdate](Sales-getdate()) | plsql | live | statements |  |  |
| [get_Sysconfig](Sales-get_Sysconfig()) | plsql | live | statements | ad_sysconfig |  |
| [instr](Sales-instr()) | plpgsql | file | statements |  |  |
| [invoiceDiscount](Sales-invoiceDiscount()) | plsql | live | statements | ad_clientinfo, c_invoice, c_invoicepayschedule |  |
| [invoiceOpen](Sales-invoiceOpen()) | plsql | live | statements | c_currency, c_invoice_v, c_invoicepayschedule, dual |  |
| [InvoiceopenToDate](Sales-InvoiceopenToDate()) | plsql | live | statements | c_currency, c_invoice_v, c_invoicepayschedule, dual |  |
| [invoicePaid](Sales-invoicePaid()) | plsql | live | statements | c_currency, dual |  |
| [InvoicepaidToDate](Sales-InvoicepaidToDate()) | plsql | live | statements | c_currency, dual |  |
| [invoiceWriteOff](Sales-invoiceWriteOff()) | plsql | live | statements | c_invoice |  |
| [isIntersectCSV](Sales-isIntersectCSV()) | plsql | live | statements |  |  |
| [IsMemberOfAcctSchema](Sales-IsMemberOfAcctSchema()) | plsql | live | statements | ad_org, ad_tree, ad_treenode, c_acctschema |  |
| [migr_fix_payment_cashline](Sales-migr_fix_payment_cashline()) | plpgsql | file | statements | c_cash, c_cashline, c_payment | c_cashline |
| [M_PriceList_Create](Sales-M_PriceList_Create()) | plsql | file | statements | c_currency, m_pricelist, m_pricelist_version, m_product, m_product_po, m_productprice, t_selection | ad_pinstance, ad_pinstance_log, m_product_po, m_productprice, t_selection |
| [M_Product_BOM_Check](Sales-M_Product_BOM_Check()) | plsql | file | partial | m_product, m_product_bom, t_selection, t_selection2 | ad_pinstance, m_product, t_selection, t_selection2 |
| [M_Product_Category_Acct_Copy](Sales-M_Product_Category_Acct_Copy()) | plsql | live | statements | m_product, m_product_acct | ad_pinstance, m_product_acct |
| [M_Product_Delete](Sales-M_Product_Delete()) | plsql | live | statements | m_product |  |
| [nextBusinessDay](Sales-nextBusinessDay()) | plsql | live | statements | ad_client, ad_language, c_country, dual |  |
| [nextID](Sales-nextID()) | plsql | live | statements | ad_sequence | ad_sequence |
| [NextIDByYear](Sales-NextIDByYear()) | plsql | file | statements | ad_sequence_no | ad_sequence_no |
| [nextidfunc](Sales-nextidfunc()) | plsql | live | statements |  |  |
| [nvl](Sales-nvl()) | plpgsql | file | statements |  |  |
| [paymentAllocated](Sales-paymentAllocated()) | plsql | live | statements | c_currency, c_payment, dual |  |
| [paymentAvailable](Sales-paymentAvailable()) | plsql | live | statements | c_currency, c_payment, c_payment_v, dual |  |
| [paymentTermDiscount](Sales-paymentTermDiscount()) | plsql | live | statements | ad_clientinfo, c_acctschema, c_currency, c_paymentterm, dual |  |
| [paymentTermDueDate](Sales-paymentTermDueDate()) | plsql | live | statements |  |  |
| [paymentTermDueDays](Sales-paymentTermDueDays()) | plsql | live | statements |  |  |
| [prodqtyordered](Sales-prodqtyordered()) | plsql | live | statements | c_uom, m_locator, m_product, m_productionline |  |
| [prodqtyreserved](Sales-prodqtyreserved()) | plsql | live | statements | c_uom, m_locator, m_product, m_productionline |  |
| [productAttribute](Sales-productAttribute()) | plsql | live | statements | m_attributeset, m_attributesetinstance |  |
| [register_migration_script](Sales-register_migration_script()) | plsql | live | statements | ad_migrationscript, ad_system | ad_migrationscript, ad_system |
| [role_access_update](Sales-role_access_update()) | plpgsql | file | statements | ad_role | ad_document_action_access, ad_form_access, ad_infowindow_access, ad_process_access, ad_window_access, ad_workflow_access |
| [round](Sales-round()) | plpgsql | file | statements |  |  |
| [subtractdays](Sales-subtractdays()) | plpgsql | file | statements |  |  |
| [torecordid](Sales-torecordid()) | plsql | live | statements | ad_column, ad_table |  |
| [toTableOfVarchar2](Sales-toTableOfVarchar2()) | plsql | live | statements |  |  |
| [trunc](Sales-trunc()) | plpgsql | file | statements |  |  |
| [update_sequences](Sales-update_sequences()) | plpgsql | file | statements | ad_column, ad_table |  |
