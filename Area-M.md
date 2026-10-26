<!-- ekos-docs:managed -->
# Area M

124 table(s), 123 in scope.

```mermaid
erDiagram
  M_ATTRIBUTESET ||--o{ M_ATTRIBUTESETINSTANCE : ""
  M_ATTRIBUTESET ||--o{ M_PRODUCT : ""
  M_ATTRIBUTESETINSTANCE ||--o{ M_BOMPRODUCT : ""
  M_ATTRIBUTESETINSTANCE ||--o{ M_COSTDETAIL : ""
  M_ATTRIBUTESETINSTANCE ||--o{ M_COSTHISTORY : ""
  M_ATTRIBUTESETINSTANCE ||--o{ M_INOUTLINE : ""
  M_ATTRIBUTESETINSTANCE ||--o{ M_INVENTORYLINE : ""
  M_ATTRIBUTESETINSTANCE ||--o{ M_MATCHINV : ""
  M_ATTRIBUTESETINSTANCE ||--o{ M_MATCHPO : ""
  M_ATTRIBUTESETINSTANCE ||--o{ M_MOVEMENTLINE : ""
  M_ATTRIBUTESETINSTANCE ||--o{ M_PRODUCT : ""
  M_ATTRIBUTESETINSTANCE ||--o{ M_PRODUCTIONLINE : ""
  M_ATTRIBUTESETINSTANCE ||--o{ M_TRANSACTION : ""
  M_ATTRIBUTESETINSTANCE ||--o{ M_TRANSACTIONALLOCATION : ""
  M_COSTDETAIL ||--o{ M_COSTHISTORY : ""
  M_INOUT ||--o{ M_INOUT : ""
  M_INOUT ||--o{ M_INOUTLINE : ""
  M_INOUT ||--o{ M_PACKAGE : ""
  M_INOUT ||--o{ M_RMA : ""
  M_INOUT ||--o{ M_SHIPPINGTRANSACTION : ""
  M_INOUTLINE ||--o{ M_COSTDETAIL : ""
  M_INOUTLINE ||--o{ M_INOUTLINE : ""
  M_INOUTLINE ||--o{ M_MATCHINV : ""
  M_INOUTLINE ||--o{ M_MATCHPO : ""
  M_INOUTLINE ||--o{ M_PRODUCTION : ""
  M_INOUTLINE ||--o{ M_RMALINE : ""
  M_INOUTLINE ||--o{ M_TRANSACTION : ""
  M_INOUTLINE ||--o{ M_TRANSACTIONALLOCATION : ""
  M_INVENTORY ||--o{ M_INVENTORY : ""
  M_INVENTORY ||--o{ M_INVENTORYLINE : ""
  M_INVENTORYLINE ||--o{ M_COSTDETAIL : ""
  M_INVENTORYLINE ||--o{ M_INVENTORYLINE : ""
  M_INVENTORYLINE ||--o{ M_TRANSACTION : ""
  M_INVENTORYLINE ||--o{ M_TRANSACTIONALLOCATION : ""
  M_LOCATOR ||--o{ M_INOUTLINE : ""
  M_LOCATOR ||--o{ M_INVENTORYLINE : ""
  M_LOCATOR ||--o{ M_MOVEMENTLINE : ""
  M_LOCATOR ||--o{ M_PRODUCT : ""
  M_LOCATOR ||--o{ M_PRODUCTION : ""
  M_LOCATOR ||--o{ M_PRODUCTIONLINE : ""
  M_LOCATOR ||--o{ M_TRANSACTION : ""
  M_LOCATOR ||--o{ M_WAREHOUSE : ""
  M_MATCHINV ||--o{ M_COSTDETAIL : ""
  M_MATCHINV ||--o{ M_MATCHINV : ""
  M_MATCHPO ||--o{ M_MATCHPO : ""
  M_MOVEMENT ||--o{ M_MOVEMENT : ""
  M_MOVEMENT ||--o{ M_MOVEMENTLINE : ""
  M_MOVEMENTLINE ||--o{ M_COSTDETAIL : ""
  M_MOVEMENTLINE ||--o{ M_MOVEMENTLINE : ""
  M_MOVEMENTLINE ||--o{ M_TRANSACTION : ""
  M_PACKAGE ||--o{ M_SHIPPINGTRANSACTION : ""
  M_PRICELIST ||--o{ M_PRICELIST : ""
  M_PRICELIST ||--o{ M_PRICELIST_VERSION : ""
  M_PRICELIST_VERSION ||--o{ M_PRICELIST_VERSION : ""
  M_PRODUCT ||--o{ M_BOMPRODUCT : ""
  M_PRODUCT ||--o{ M_COSTDETAIL : ""
  M_PRODUCT ||--o{ M_COSTHISTORY : ""
  M_PRODUCT ||--o{ M_INOUTLINE : ""
  M_PRODUCT ||--o{ M_INVENTORYLINE : ""
  M_PRODUCT ||--o{ M_MATCHINV : ""
  M_PRODUCT ||--o{ M_MATCHPO : ""
  M_PRODUCT ||--o{ M_MOVEMENTLINE : ""
  M_PRODUCT ||--o{ M_PRODUCTION : ""
  M_PRODUCT ||--o{ M_PRODUCTIONLINE : ""
  M_PRODUCT ||--o{ M_RMALINE : ""
  M_PRODUCT ||--o{ M_TRANSACTION : ""
  M_PRODUCT ||--o{ M_TRANSACTIONALLOCATION : ""
  M_PRODUCTION ||--o{ M_PRODUCTION : ""
  M_PRODUCTION ||--o{ M_PRODUCTIONLINE : ""
  M_PRODUCTIONLINE ||--o{ M_COSTDETAIL : ""
  M_PRODUCTIONLINE ||--o{ M_TRANSACTION : ""
  M_PRODUCTIONLINE ||--o{ M_TRANSACTIONALLOCATION : ""
  M_PRODUCT_CATEGORY ||--o{ M_PRODUCT : ""
  M_PRODUCT_CATEGORY ||--o{ M_PRODUCT_CATEGORY : ""
  M_RMA ||--o{ M_INOUT : ""
  M_RMA ||--o{ M_RMA : ""
  M_RMA ||--o{ M_RMALINE : ""
  M_RMALINE ||--o{ M_INOUTLINE : ""
  M_RMALINE ||--o{ M_RMALINE : ""
  M_SHIPPER ||--o{ M_INOUT : ""
  M_SHIPPER ||--o{ M_MOVEMENT : ""
  M_SHIPPER ||--o{ M_PACKAGE : ""
  M_SHIPPER ||--o{ M_SHIPPINGTRANSACTION : ""
  M_SHIPPERCFG ||--o{ M_SHIPPER : ""
  M_TRANSACTION ||--o{ M_TRANSACTIONALLOCATION : ""
  M_WAREHOUSE ||--o{ M_INOUT : ""
  M_WAREHOUSE ||--o{ M_INVENTORY : ""
  M_WAREHOUSE ||--o{ M_LOCATOR : ""
  M_WAREHOUSE ||--o{ M_MOVEMENT : ""
  M_WAREHOUSE ||--o{ M_SHIPPINGTRANSACTION : ""
  M_WAREHOUSE ||--o{ M_WAREHOUSE : ""
  M_ATTRIBUTE {
  }
```

The diagram shows the 30 most connected tables; 93 more are listed below.

| table | class | scope | rows | description |
|---|---|---|---|---|
| [M_ATTRIBUTE](M_ATTRIBUTE) | business | in | 4 |  |
| [M_ATTRIBUTEINSTANCE](M_ATTRIBUTEINSTANCE) | business | in | 5 |  |
| [M_ATTRIBUTEINSTANCELINE](M_ATTRIBUTEINSTANCELINE) | business | in | 0 |  |
| [M_ATTRIBUTESEARCH](M_ATTRIBUTESEARCH) | business | in | 1 |  |
| [M_ATTRIBUTESET](M_ATTRIBUTESET) | business | in | 4 |  |
| [M_ATTRIBUTESETEXCLUDE](M_ATTRIBUTESETEXCLUDE) | business | in | 0 |  |
| [M_ATTRIBUTESETINSTANCE](M_ATTRIBUTESETINSTANCE) | business | in | 4 |  |
| [M_ATTRIBUTEUSE](M_ATTRIBUTEUSE) | business | in | 5 |  |
| [M_ATTRIBUTEVALUE](M_ATTRIBUTEVALUE) | business | in | 9 |  |
| [M_BOM](M_BOM) | business | in | 1 |  |
| [M_BOMALTERNATIVE](M_BOMALTERNATIVE) | business | in | 1 |  |
| [M_BOMPRODUCT](M_BOMPRODUCT) | business | in | 0 |  |
| [M_BP_PRICE](M_BP_PRICE) | business | in | 0 |  |
| [M_CHANGENOTICE](M_CHANGENOTICE) | business | in | 1 | Change Notice |
| [M_CHANGEREQUEST](M_CHANGEREQUEST) | business | in | 0 | Change Request |
| [M_COMMODITYSHIPMENT](M_COMMODITYSHIPMENT) | business | in | 0 |  |
| [M_COST](M_COST) | business | in | 267 |  |
| [M_COSTDETAIL](M_COSTDETAIL) | business | in | 0 |  |
| [M_COSTELEMENT](M_COSTELEMENT) | business | in | 9 |  |
| [M_COSTHISTORY](M_COSTHISTORY) | business | in | 0 |  |
| [M_COSTQUEUE](M_COSTQUEUE) | business | in | 0 |  |
| [M_COSTTYPE](M_COSTTYPE) | business | in | 1 |  |
| [M_DEMAND](M_DEMAND) | business | in | 0 |  |
| [M_DEMANDDETAIL](M_DEMANDDETAIL) | business | in | 0 |  |
| [M_DEMANDLINE](M_DEMANDLINE) | business | in | 0 |  |
| [M_DISCOUNTSCHEMA](M_DISCOUNTSCHEMA) | business | in | 3 | Trade Discount |
| [M_DISCOUNTSCHEMABREAK](M_DISCOUNTSCHEMABREAK) | business | in | 1 |  |
| [M_DISCOUNTSCHEMALINE](M_DISCOUNTSCHEMALINE) | business | in | 11 |  |
| [M_DISTRIBUTIONLIST](M_DISTRIBUTIONLIST) | business | in | 1 |  |
| [M_DISTRIBUTIONLISTLINE](M_DISTRIBUTIONLISTLINE) | business | in | 3 |  |
| [M_DISTRIBUTIONRUN](M_DISTRIBUTIONRUN) | business | in | 1 |  |
| [M_DISTRIBUTIONRUNLINE](M_DISTRIBUTIONRUNLINE) | business | in | 1 |  |
| [M_EDI](M_EDI) | business | in | 0 |  |
| [M_EDI_INFO](M_EDI_INFO) | business | in | 0 |  |
| [M_FORECAST](M_FORECAST) | business | in | 4 |  |
| [M_FORECASTLINE](M_FORECASTLINE) | business | in | 50 |  |
| [M_FREIGHT](M_FREIGHT) | business | in | 3 |  |
| [M_FREIGHTCATEGORY](M_FREIGHTCATEGORY) | business | in | 2 |  |
| [M_INOUT](M_INOUT) | business | in | 9 | Shipment & Customer Returns, Receipts & Vendor Returns |
| [M_INOUTCONFIRM](M_INOUTCONFIRM) | business | in | 1 |  |
| [M_INOUTLINE](M_INOUTLINE) | business | in | 27 |  |
| [M_INOUTLINECONFIRM](M_INOUTLINECONFIRM) | business | in | 1 |  |
| [M_INOUTLINEMA](M_INOUTLINEMA) | business | in | 0 |  |
| [M_INVENTORY](M_INVENTORY) | business | in | 3 | Physical Incentory |
| [M_INVENTORYLINE](M_INVENTORYLINE) | business | in | 1 |  |
| [M_INVENTORYLINEMA](M_INVENTORYLINEMA) | business | in | 0 |  |
| [M_LOCATOR](M_LOCATOR) | business | in | 11 |  |
| [M_LOCATORTYPE](M_LOCATORTYPE) | business | in | 0 |  |
| [M_LOT](M_LOT) | business | in | 0 |  |
| [M_LOTCTL](M_LOTCTL) | business | in | 1 |  |
| [M_LOTCTLEXCLUDE](M_LOTCTLEXCLUDE) | business | in | 0 |  |
| [M_MATCHINV](M_MATCHINV) | business | in | 18 |  |
| [M_MATCHPO](M_MATCHPO) | business | in | 37 |  |
| [M_MOVEMENT](M_MOVEMENT) | business | in | 1 | Internal Inventory Movements |
| [M_MOVEMENTCONFIRM](M_MOVEMENTCONFIRM) | business | in | 0 |  |
| [M_MOVEMENTLINE](M_MOVEMENTLINE) | business | in | 1 |  |
| [M_MOVEMENTLINECONFIRM](M_MOVEMENTLINECONFIRM) | business | in | 0 |  |
| [M_MOVEMENTLINEMA](M_MOVEMENTLINEMA) | business | in | 0 |  |
| [M_OPERATIONRESOURCE](M_OPERATIONRESOURCE) | business | in | 0 |  |
| [M_PACKAGE](M_PACKAGE) | business | in | 1 |  |
| [M_PACKAGELINE](M_PACKAGELINE) | business | in | 1 |  |
| [M_PACKAGEMPS](M_PACKAGEMPS) | business | in | 0 |  |
| [M_PARTTYPE](M_PARTTYPE) | business | in | 0 |  |
| [M_PERPETUALINV](M_PERPETUALINV) | business | in | 0 |  |
| [M_PRICELIST](M_PRICELIST) | business | in | 4 |  |
| [M_PRICELIST_TRL](M_PRICELIST_TRL) | translation | in | 4 |  |
| [M_PRICELIST_VERSION](M_PRICELIST_VERSION) | business | in | 6 |  |
| [M_PRICELIST_VERSION_TRL](M_PRICELIST_VERSION_TRL) | translation | in | 6 |  |
| [M_PRODUCT](M_PRODUCT) | business | in | 55 |  |
| [M_PRODUCTDOWNLOAD](M_PRODUCTDOWNLOAD) | business | in | 1 |  |
| [M_PRODUCTION](M_PRODUCTION) | business | in | 0 | Receipts & Vendor Returns |
| [M_PRODUCTIONLINE](M_PRODUCTIONLINE) | business | in | 0 | The actual quantities (BOM = planned) |
| [M_PRODUCTIONLINEMA](M_PRODUCTIONLINEMA) | business | in | 0 |  |
| [M_PRODUCTIONPLAN](M_PRODUCTIONPLAN) | business | in | 0 |  |
| [M_PRODUCTOPERATION](M_PRODUCTOPERATION) | business | in | 0 |  |
| [M_PRODUCTPRICE](M_PRODUCTPRICE) | business | in | 114 |  |
| [M_PRODUCTPRICEVENDORBREAK](M_PRODUCTPRICEVENDORBREAK) | business | in | 0 |  |
| [M_PRODUCT_ACCT](M_PRODUCT_ACCT) | business | in | 110 |  |
| [M_PRODUCT_BOM_OLD](M_PRODUCT_BOM_OLD) | business | in | 21 |  |
| [M_PRODUCT_CATEGORY](M_PRODUCT_CATEGORY) | business | in | 14 |  |
| [M_PRODUCT_CATEGORY_ACCT](M_PRODUCT_CATEGORY_ACCT) | business | in | 28 |  |
| [M_PRODUCT_CATEGORY_TRL](M_PRODUCT_CATEGORY_TRL) | translation | in | 14 |  |
| [M_PRODUCT_PO](M_PRODUCT_PO) | business | in | 29 |  |
| [M_PRODUCT_QUALITYTEST](M_PRODUCT_QUALITYTEST) | business | in | 0 |  |
| [M_PRODUCT_TRL](M_PRODUCT_TRL) | translation | in | 55 |  |
| [M_PROMOTION](M_PROMOTION) | business | in | 0 |  |
| [M_PROMOTIONDISTRIBUTION](M_PROMOTIONDISTRIBUTION) | business | in | 0 |  |
| [M_PROMOTIONGROUP](M_PROMOTIONGROUP) | business | in | 0 |  |
| [M_PROMOTIONGROUPLINE](M_PROMOTIONGROUPLINE) | business | in | 0 |  |
| [M_PROMOTIONLINE](M_PROMOTIONLINE) | business | in | 0 |  |
| [M_PROMOTIONPRECONDITION](M_PROMOTIONPRECONDITION) | business | in | 0 |  |
| [M_PROMOTIONREWARD](M_PROMOTIONREWARD) | business | in | 0 |  |
| [M_QUALITYTEST](M_QUALITYTEST) | business | in | 0 |  |
| [M_QUALITYTESTRESULT](M_QUALITYTESTRESULT) | business | in | 0 |  |
| [M_RELATEDPRODUCT](M_RELATEDPRODUCT) | business | in | 1 |  |
| [M_REPLENISH](M_REPLENISH) | business | in | 19 |  |
| [M_REQUISITION](M_REQUISITION) | business | in | 1 |  |
| [M_REQUISITIONLINE](M_REQUISITIONLINE) | business | in | 1 |  |
| [M_RMA](M_RMA) | business | in | 1 |  |
| [M_RMALINE](M_RMALINE) | business | in | 1 |  |
| [M_RMATAX](M_RMATAX) | business | in | 0 |  |
| [M_RMATYPE](M_RMATYPE) | business | in | 1 |  |
| [M_SERNOCTL](M_SERNOCTL) | business | in | 1 |  |
| [M_SERNOCTLEXCLUDE](M_SERNOCTLEXCLUDE) | business | in | 0 |  |
| [M_SHIPPER](M_SHIPPER) | business | in | 3 |  |
| [M_SHIPPERCFG](M_SHIPPERCFG) | business | in | 1 |  |
| [M_SHIPPERLABELS](M_SHIPPERLABELS) | business | in | 0 |  |
| [M_SHIPPERLABELSCFG](M_SHIPPERLABELSCFG) | business | in | 0 |  |
| [M_SHIPPERPACKAGING](M_SHIPPERPACKAGING) | business | in | 0 |  |
| [M_SHIPPERPACKAGINGCFG](M_SHIPPERPACKAGINGCFG) | business | in | 0 |  |
| [M_SHIPPERPICKUPTYPES](M_SHIPPERPICKUPTYPES) | business | in | 0 |  |
| [M_SHIPPERPICKUPTYPESCFG](M_SHIPPERPICKUPTYPESCFG) | business | in | 0 |  |
| [M_SHIPPINGPROCESSOR](M_SHIPPINGPROCESSOR) | business | in | 1 |  |
| [M_SHIPPINGPROCESSORCFG](M_SHIPPINGPROCESSORCFG) | business | in | 1 |  |
| [M_SHIPPINGTRANSACTION](M_SHIPPINGTRANSACTION) | business | in | 0 |  |
| [M_SHIPPINGTRANSACTIONLINE](M_SHIPPINGTRANSACTIONLINE) | business | in | 0 |  |
| [M_STORAGEONHAND](M_STORAGEONHAND) | business | in | 20 |  |
| [M_STORAGERESERVATION](M_STORAGERESERVATION) | business | in | 2 |  |
| `M_STORAGERESERVATIONLOG` | log | out | 0 |  |
| [M_SUBSTITUTE](M_SUBSTITUTE) | business | in | 0 |  |
| [M_TRANSACTION](M_TRANSACTION) | business | in | 28 |  |
| [M_TRANSACTIONALLOCATION](M_TRANSACTIONALLOCATION) | business | in | 0 |  |
| [M_WAREHOUSE](M_WAREHOUSE) | business | in | 11 |  |
| [M_WAREHOUSE_ACCT](M_WAREHOUSE_ACCT) | business | in | 22 |  |
