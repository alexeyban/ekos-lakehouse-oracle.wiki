<!-- ekos-docs:managed -->
# Area PP

24 table(s), 24 in scope.

```mermaid
erDiagram
  PP_COST_COLLECTOR ||--o{ PP_COST_COLLECTOR : ""
  PP_COST_COLLECTOR ||--o{ PP_COST_COLLECTORMA : ""
  PP_ORDER ||--o{ PP_COST_COLLECTOR : ""
  PP_ORDER ||--o{ PP_MRP : ""
  PP_ORDER ||--o{ PP_ORDER_BOM : ""
  PP_ORDER ||--o{ PP_ORDER_BOMLINE : ""
  PP_ORDER ||--o{ PP_ORDER_COST : ""
  PP_ORDER ||--o{ PP_ORDER_NODE : ""
  PP_ORDER ||--o{ PP_ORDER_NODENEXT : ""
  PP_ORDER ||--o{ PP_ORDER_NODE_ASSET : ""
  PP_ORDER ||--o{ PP_ORDER_NODE_PRODUCT : ""
  PP_ORDER ||--o{ PP_ORDER_WORKFLOW : ""
  PP_ORDER_BOM ||--o{ PP_ORDER_BOMLINE : ""
  PP_ORDER_BOM ||--o{ PP_ORDER_BOM_TRL : ""
  PP_ORDER_BOMLINE ||--o{ PP_COST_COLLECTOR : ""
  PP_ORDER_BOMLINE ||--o{ PP_MRP : ""
  PP_ORDER_BOMLINE ||--o{ PP_ORDER_BOMLINE_TRL : ""
  PP_ORDER_NODE ||--o{ PP_COST_COLLECTOR : ""
  PP_ORDER_NODE ||--o{ PP_ORDER_NODENEXT : ""
  PP_ORDER_NODE ||--o{ PP_ORDER_NODE_ASSET : ""
  PP_ORDER_NODE ||--o{ PP_ORDER_NODE_PRODUCT : ""
  PP_ORDER_NODE ||--o{ PP_ORDER_NODE_TRL : ""
  PP_ORDER_NODE ||--o{ PP_ORDER_WORKFLOW : ""
  PP_ORDER_WORKFLOW ||--o{ PP_COST_COLLECTOR : ""
  PP_ORDER_WORKFLOW ||--o{ PP_ORDER_NODE : ""
  PP_ORDER_WORKFLOW ||--o{ PP_ORDER_NODE_ASSET : ""
  PP_ORDER_WORKFLOW ||--o{ PP_ORDER_NODE_PRODUCT : ""
  PP_ORDER_WORKFLOW ||--o{ PP_ORDER_WORKFLOW_TRL : ""
  PP_PRODUCT_BOM ||--o{ PP_ORDER : ""
  PP_PRODUCT_BOM ||--o{ PP_PRODUCT_BOMLINE : ""
  PP_PRODUCT_BOM ||--o{ PP_PRODUCT_BOM_TRL : ""
  PP_PRODUCT_BOM ||--o{ PP_PRODUCT_PLANNING : ""
  PP_PRODUCT_BOMLINE ||--o{ PP_PRODUCT_BOMLINE_TRL : ""
  PP_ORDER_BOMLINEMA {
  }
  PP_WF_NODE_ASSET {
  }
  PP_WF_NODE_PRODUCT {
  }
```

| table | class | scope | rows | description |
|---|---|---|---|---|
| [PP_COST_COLLECTOR](PP_COST_COLLECTOR) | business | in | 0 |  |
| [PP_COST_COLLECTORMA](PP_COST_COLLECTORMA) | business | in | 0 |  |
| [PP_MRP](PP_MRP) | business | in | 56 |  |
| [PP_ORDER](PP_ORDER) | business | in | 2 |  |
| [PP_ORDER_BOM](PP_ORDER_BOM) | business | in | 2 |  |
| [PP_ORDER_BOMLINE](PP_ORDER_BOMLINE) | business | in | 4 |  |
| [PP_ORDER_BOMLINEMA](PP_ORDER_BOMLINEMA) | unclassified | in |  |  |
| [PP_ORDER_BOMLINE_TRL](PP_ORDER_BOMLINE_TRL) | translation | in | 4 |  |
| [PP_ORDER_BOM_TRL](PP_ORDER_BOM_TRL) | translation | in | 2 |  |
| [PP_ORDER_COST](PP_ORDER_COST) | business | in | 0 |  |
| [PP_ORDER_NODE](PP_ORDER_NODE) | business | in | 2 |  |
| [PP_ORDER_NODENEXT](PP_ORDER_NODENEXT) | business | in | 0 |  |
| [PP_ORDER_NODE_ASSET](PP_ORDER_NODE_ASSET) | business | in | 0 |  |
| [PP_ORDER_NODE_PRODUCT](PP_ORDER_NODE_PRODUCT) | business | in | 0 |  |
| [PP_ORDER_NODE_TRL](PP_ORDER_NODE_TRL) | translation | in | 2 |  |
| [PP_ORDER_WORKFLOW](PP_ORDER_WORKFLOW) | business | in | 2 |  |
| [PP_ORDER_WORKFLOW_TRL](PP_ORDER_WORKFLOW_TRL) | translation | in | 2 |  |
| [PP_PRODUCT_BOM](PP_PRODUCT_BOM) | business | in | 7 |  |
| [PP_PRODUCT_BOMLINE](PP_PRODUCT_BOMLINE) | business | in | 21 |  |
| [PP_PRODUCT_BOMLINE_TRL](PP_PRODUCT_BOMLINE_TRL) | translation | in | 21 |  |
| [PP_PRODUCT_BOM_TRL](PP_PRODUCT_BOM_TRL) | translation | in | 7 |  |
| [PP_PRODUCT_PLANNING](PP_PRODUCT_PLANNING) | business | in | 219 |  |
| [PP_WF_NODE_ASSET](PP_WF_NODE_ASSET) | business | in | 0 |  |
| [PP_WF_NODE_PRODUCT](PP_WF_NODE_PRODUCT) | business | in | 0 |  |
