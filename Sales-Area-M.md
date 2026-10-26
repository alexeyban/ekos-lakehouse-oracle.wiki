<!-- ekos-docs:managed -->
# Area M

124 table(s), 8 in scope.

```mermaid
erDiagram
  M_INOUT ||--o{ M_INOUT : ""
  M_INOUT ||--o{ M_INOUTLINE : ""
  M_INOUTLINE ||--o{ M_INOUTLINE : ""
  M_PRICELIST ||--o{ M_PRICELIST : ""
  M_PRICELIST ||--o{ M_PRICELIST_VERSION : ""
  M_PRICELIST_VERSION ||--o{ M_PRICELIST_VERSION : ""
  M_PRICELIST_VERSION ||--o{ M_PRODUCTPRICE : ""
  M_PRODUCT ||--o{ M_INOUTLINE : ""
  M_PRODUCT ||--o{ M_PRODUCTPRICE : ""
  M_PRODUCT_CATEGORY ||--o{ M_PRODUCT : ""
  M_PRODUCT_CATEGORY ||--o{ M_PRODUCT_CATEGORY : ""
  M_WAREHOUSE ||--o{ M_INOUT : ""
  M_WAREHOUSE ||--o{ M_WAREHOUSE : ""
```

| table | class | scope | rows | description |
|---|---|---|---|---|
| `M_ATTRIBUTE` | business | out | 4 |  |
| `M_ATTRIBUTEINSTANCE` | business | out | 5 |  |
| `M_ATTRIBUTEINSTANCELINE` | business | out | 0 |  |
| `M_ATTRIBUTESEARCH` | business | out | 1 |  |
| `M_ATTRIBUTESET` | business | out | 4 |  |
| `M_ATTRIBUTESETEXCLUDE` | business | out | 0 |  |
| `M_ATTRIBUTESETINSTANCE` | business | out | 4 |  |
| `M_ATTRIBUTEUSE` | business | out | 5 |  |
| `M_ATTRIBUTEVALUE` | business | out | 9 |  |
| `M_BOM` | business | out | 1 |  |
| `M_BOMALTERNATIVE` | business | out | 1 |  |
| `M_BOMPRODUCT` | business | out | 0 |  |
| `M_BP_PRICE` | business | out | 0 |  |
| `M_CHANGENOTICE` | business | out | 1 | Change Notice |
| `M_CHANGEREQUEST` | business | out | 0 | Change Request |
| `M_COMMODITYSHIPMENT` | business | out | 0 |  |
| `M_COST` | business | out | 267 |  |
| `M_COSTDETAIL` | business | out | 0 |  |
| `M_COSTELEMENT` | business | out | 9 |  |
| `M_COSTHISTORY` | business | out | 0 |  |
| `M_COSTQUEUE` | business | out | 0 |  |
| `M_COSTTYPE` | business | out | 1 |  |
| `M_DEMAND` | business | out | 0 |  |
| `M_DEMANDDETAIL` | business | out | 0 |  |
| `M_DEMANDLINE` | business | out | 0 |  |
| `M_DISCOUNTSCHEMA` | business | out | 3 | Trade Discount |
| `M_DISCOUNTSCHEMABREAK` | business | out | 1 |  |
| `M_DISCOUNTSCHEMALINE` | business | out | 11 |  |
| `M_DISTRIBUTIONLIST` | business | out | 1 |  |
| `M_DISTRIBUTIONLISTLINE` | business | out | 3 |  |
| `M_DISTRIBUTIONRUN` | business | out | 1 |  |
| `M_DISTRIBUTIONRUNLINE` | business | out | 1 |  |
| `M_EDI` | business | out | 0 |  |
| `M_EDI_INFO` | business | out | 0 |  |
| `M_FORECAST` | business | out | 4 |  |
| `M_FORECASTLINE` | business | out | 50 |  |
| `M_FREIGHT` | business | out | 3 |  |
| `M_FREIGHTCATEGORY` | business | out | 2 |  |
| [M_INOUT](Sales-M_INOUT) | business | in | 9 | Shipment & Customer Returns, Receipts & Vendor Returns |
| `M_INOUTCONFIRM` | business | out | 1 |  |
| [M_INOUTLINE](Sales-M_INOUTLINE) | business | in | 27 |  |
| `M_INOUTLINECONFIRM` | business | out | 1 |  |
| `M_INOUTLINEMA` | business | out | 0 |  |
| `M_INVENTORY` | business | out | 3 | Physical Incentory |
| `M_INVENTORYLINE` | business | out | 1 |  |
| `M_INVENTORYLINEMA` | business | out | 0 |  |
| `M_LOCATOR` | business | out | 11 |  |
| `M_LOCATORTYPE` | business | out | 0 |  |
| `M_LOT` | business | out | 0 |  |
| `M_LOTCTL` | business | out | 1 |  |
| `M_LOTCTLEXCLUDE` | business | out | 0 |  |
| `M_MATCHINV` | business | out | 18 |  |
| `M_MATCHPO` | business | out | 37 |  |
| `M_MOVEMENT` | business | out | 1 | Internal Inventory Movements |
| `M_MOVEMENTCONFIRM` | business | out | 0 |  |
| `M_MOVEMENTLINE` | business | out | 1 |  |
| `M_MOVEMENTLINECONFIRM` | business | out | 0 |  |
| `M_MOVEMENTLINEMA` | business | out | 0 |  |
| `M_OPERATIONRESOURCE` | business | out | 0 |  |
| `M_PACKAGE` | business | out | 1 |  |
| `M_PACKAGELINE` | business | out | 1 |  |
| `M_PACKAGEMPS` | business | out | 0 |  |
| `M_PARTTYPE` | business | out | 0 |  |
| `M_PERPETUALINV` | business | out | 0 |  |
| [M_PRICELIST](Sales-M_PRICELIST) | business | in | 4 |  |
| `M_PRICELIST_TRL` | translation | out | 4 |  |
| [M_PRICELIST_VERSION](Sales-M_PRICELIST_VERSION) | business | in | 6 |  |
| `M_PRICELIST_VERSION_TRL` | translation | out | 6 |  |
| [M_PRODUCT](Sales-M_PRODUCT) | business | in | 55 |  |
| `M_PRODUCTDOWNLOAD` | business | out | 1 |  |
| `M_PRODUCTION` | business | out | 0 | Receipts & Vendor Returns |
| `M_PRODUCTIONLINE` | business | out | 0 | The actual quantities (BOM = planned) |
| `M_PRODUCTIONLINEMA` | business | out | 0 |  |
| `M_PRODUCTIONPLAN` | business | out | 0 |  |
| `M_PRODUCTOPERATION` | business | out | 0 |  |
| [M_PRODUCTPRICE](Sales-M_PRODUCTPRICE) | business | in | 114 |  |
| `M_PRODUCTPRICEVENDORBREAK` | business | out | 0 |  |
| `M_PRODUCT_ACCT` | business | out | 110 |  |
| `M_PRODUCT_BOM_OLD` | business | out | 21 |  |
| [M_PRODUCT_CATEGORY](Sales-M_PRODUCT_CATEGORY) | business | in | 14 |  |
| `M_PRODUCT_CATEGORY_ACCT` | business | out | 28 |  |
| `M_PRODUCT_CATEGORY_TRL` | translation | out | 14 |  |
| `M_PRODUCT_PO` | business | out | 29 |  |
| `M_PRODUCT_QUALITYTEST` | business | out | 0 |  |
| `M_PRODUCT_TRL` | translation | out | 55 |  |
| `M_PROMOTION` | business | out | 0 |  |
| `M_PROMOTIONDISTRIBUTION` | business | out | 0 |  |
| `M_PROMOTIONGROUP` | business | out | 0 |  |
| `M_PROMOTIONGROUPLINE` | business | out | 0 |  |
| `M_PROMOTIONLINE` | business | out | 0 |  |
| `M_PROMOTIONPRECONDITION` | business | out | 0 |  |
| `M_PROMOTIONREWARD` | business | out | 0 |  |
| `M_QUALITYTEST` | business | out | 0 |  |
| `M_QUALITYTESTRESULT` | business | out | 0 |  |
| `M_RELATEDPRODUCT` | business | out | 1 |  |
| `M_REPLENISH` | business | out | 19 |  |
| `M_REQUISITION` | business | out | 1 |  |
| `M_REQUISITIONLINE` | business | out | 1 |  |
| `M_RMA` | business | out | 1 |  |
| `M_RMALINE` | business | out | 1 |  |
| `M_RMATAX` | business | out | 0 |  |
| `M_RMATYPE` | business | out | 1 |  |
| `M_SERNOCTL` | business | out | 1 |  |
| `M_SERNOCTLEXCLUDE` | business | out | 0 |  |
| `M_SHIPPER` | business | out | 3 |  |
| `M_SHIPPERCFG` | business | out | 1 |  |
| `M_SHIPPERLABELS` | business | out | 0 |  |
| `M_SHIPPERLABELSCFG` | business | out | 0 |  |
| `M_SHIPPERPACKAGING` | business | out | 0 |  |
| `M_SHIPPERPACKAGINGCFG` | business | out | 0 |  |
| `M_SHIPPERPICKUPTYPES` | business | out | 0 |  |
| `M_SHIPPERPICKUPTYPESCFG` | business | out | 0 |  |
| `M_SHIPPINGPROCESSOR` | business | out | 1 |  |
| `M_SHIPPINGPROCESSORCFG` | business | out | 1 |  |
| `M_SHIPPINGTRANSACTION` | business | out | 0 |  |
| `M_SHIPPINGTRANSACTIONLINE` | business | out | 0 |  |
| `M_STORAGEONHAND` | business | out | 20 |  |
| `M_STORAGERESERVATION` | business | out | 2 |  |
| `M_STORAGERESERVATIONLOG` | log | out | 0 |  |
| `M_SUBSTITUTE` | business | out | 0 |  |
| `M_TRANSACTION` | business | out | 28 |  |
| `M_TRANSACTIONALLOCATION` | business | out | 0 |  |
| [M_WAREHOUSE](Sales-M_WAREHOUSE) | business | in | 11 |  |
| `M_WAREHOUSE_ACCT` | business | out | 22 |  |
