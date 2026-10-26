<!-- ekos-docs:managed -->
# Area PP

24 table(s), 1 in scope.

```mermaid
erDiagram
  PP_ORDER_BOMLINEMA {
  }
```

| table | class | scope | rows | description |
|---|---|---|---|---|
| `PP_COST_COLLECTOR` | business | out | 0 |  |
| `PP_COST_COLLECTORMA` | business | out | 0 |  |
| `PP_MRP` | business | out | 56 |  |
| `PP_ORDER` | business | out | 2 |  |
| `PP_ORDER_BOM` | business | out | 2 |  |
| `PP_ORDER_BOMLINE` | business | out | 4 |  |
| [PP_ORDER_BOMLINEMA](Sales-PP_ORDER_BOMLINEMA) | unclassified | in |  |  |
| `PP_ORDER_BOMLINE_TRL` | translation | out | 4 |  |
| `PP_ORDER_BOM_TRL` | translation | out | 2 |  |
| `PP_ORDER_COST` | business | out | 0 |  |
| `PP_ORDER_NODE` | business | out | 2 |  |
| `PP_ORDER_NODENEXT` | business | out | 0 |  |
| `PP_ORDER_NODE_ASSET` | business | out | 0 |  |
| `PP_ORDER_NODE_PRODUCT` | business | out | 0 |  |
| `PP_ORDER_NODE_TRL` | translation | out | 2 |  |
| `PP_ORDER_WORKFLOW` | business | out | 2 |  |
| `PP_ORDER_WORKFLOW_TRL` | translation | out | 2 |  |
| `PP_PRODUCT_BOM` | business | out | 7 |  |
| `PP_PRODUCT_BOMLINE` | business | out | 21 |  |
| `PP_PRODUCT_BOMLINE_TRL` | translation | out | 21 |  |
| `PP_PRODUCT_BOM_TRL` | translation | out | 7 |  |
| `PP_PRODUCT_PLANNING` | business | out | 219 |  |
| `PP_WF_NODE_ASSET` | business | out | 0 |  |
| `PP_WF_NODE_PRODUCT` | business | out | 0 |  |
