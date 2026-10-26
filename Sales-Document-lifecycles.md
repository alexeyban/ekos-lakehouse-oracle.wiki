<!-- ekos-docs:managed -->
# Document lifecycles

5 document type(s) whose business class implements iDempiere's `DocAction` interface, with the line where each action's method starts — the place to read what that action does for this document. Which statuses an action sets is not recovered yet.

| table | class | Prepare | Approve | Reject | Complete | Void | Close | Reverse – correct | Reverse – accrual | Re-activate | Invalidate | Unlock |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| [C_ALLOCATIONHDR](Sales-C_ALLOCATIONHDR) | `org.compiere.model.MAllocationHdr` | ✓ 411 | ✓ 493 | ✓ 505 | ✓ 517 | ✓ 566 | ✓ 646 | ✓ 669 | ✓ 693 | ✓ 717 | ✓ 399 | ✓ 387 |
| [C_INVOICE](Sales-C_INVOICE) | `org.compiere.model.MInvoice` | ✓ 1698 | ✓ 1923 | ✓ 1935 | ✓ 1947 | ✓ 2462 | ✓ 2558 | ✓ 2581 | ✓ 2821 | ✓ 2848 | ✓ 1686 | ✓ 1674 |
| [C_ORDER](Sales-C_ORDER) | `org.compiere.model.MOrder` | ✓ 1537 | ✓ 2107 | ✓ 2119 | ✓ 2131 | ✓ 2703 | ✓ 2904 | ✓ 3027 | ✓ 3047 | ✓ 3067 | ✓ 1525 | ✓ 1513 |
| [C_PAYMENT](Sales-C_PAYMENT) | `org.compiere.model.MPayment` | ✓ 1923 | ✓ 2032 | ✓ 2044 | ✓ 2056 | ✓ 2593 | ✓ 2675 | ✓ 2697 | ✓ 2883 | ✓ 2919 | ✓ 1911 | ✓ 1899 |
| [M_INOUT](Sales-M_INOUT) | `org.compiere.model.MInOut` | ✓ 1421 | ✓ 1590 | ✓ 1602 | ✓ 1614 | ✓ 2586 | ✓ 2672 | ✓ 2695 | ✓ 2922 | ✓ 2951 | ✓ 1409 | ✓ 1397 |

The number is the method's line in the class's source file.
