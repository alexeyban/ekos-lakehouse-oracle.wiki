<!-- ekos-docs:managed -->
# Area A

42 table(s), 42 in scope.

```mermaid
erDiagram
  A_ASSET ||--o{ A_ASSET : ""
  A_ASSET ||--o{ A_ASSET_ACCT : ""
  A_ASSET ||--o{ A_ASSET_ADDITION : ""
  A_ASSET ||--o{ A_ASSET_CHANGE : ""
  A_ASSET ||--o{ A_ASSET_DELIVERY : ""
  A_ASSET ||--o{ A_ASSET_DISPOSED : ""
  A_ASSET ||--o{ A_ASSET_INFO_FIN : ""
  A_ASSET ||--o{ A_ASSET_INFO_LIC : ""
  A_ASSET ||--o{ A_ASSET_PRODUCT : ""
  A_ASSET ||--o{ A_ASSET_RETIREMENT : ""
  A_ASSET ||--o{ A_ASSET_REVAL : ""
  A_ASSET ||--o{ A_ASSET_SPLIT : ""
  A_ASSET ||--o{ A_ASSET_TRANSFER : ""
  A_ASSET ||--o{ A_DEPRECIATION_EXP : ""
  A_ASSET ||--o{ A_DEPRECIATION_WORKFILE : ""
  A_ASSET ||--o{ A_REGISTRATION : ""
  A_ASSET_ADDITION ||--o{ A_ASSET_CHANGE : ""
  A_ASSET_ADDITION ||--o{ A_DEPRECIATION_EXP : ""
  A_ASSET_CHANGE ||--o{ A_ASSET_CHANGE_AMT : ""
  A_ASSET_CLASS ||--o{ A_ASSET : ""
  A_ASSET_CLASS ||--o{ A_ASSET_GROUP : ""
  A_ASSET_DISPOSED ||--o{ A_DEPRECIATION_EXP : ""
  A_ASSET_GROUP ||--o{ A_ASSET : ""
  A_ASSET_GROUP ||--o{ A_ASSET_GROUP_ACCT : ""
  A_ASSET_GROUP ||--o{ A_ASSET_GROUP_TRL : ""
  A_ASSET_RETIREMENT ||--o{ A_ASSET_CHANGE : ""
  A_ASSET_SPREAD ||--o{ A_ASSET_ACCT : ""
  A_ASSET_TYPE ||--o{ A_ASSET : ""
  A_ASSET_TYPE ||--o{ A_ASSET_GROUP : ""
  A_DEPRECIATION ||--o{ A_ASSET_ACCT : ""
  A_DEPRECIATION ||--o{ A_ASSET_GROUP_ACCT : ""
  A_DEPRECIATION_CONVENTION ||--o{ A_ASSET_ACCT : ""
  A_DEPRECIATION_CONVENTION ||--o{ A_ASSET_GROUP_ACCT : ""
  A_DEPRECIATION_METHOD ||--o{ A_ASSET_ACCT : ""
  A_DEPRECIATION_METHOD ||--o{ A_ASSET_GROUP_ACCT : ""
  A_DEPRECIATION_TABLE_HEADER ||--o{ A_ASSET_ACCT : ""
  A_DEPRECIATION_TABLE_HEADER ||--o{ A_ASSET_CHANGE : ""
  A_DEPRECIATION_TABLE_HEADER ||--o{ A_ASSET_GROUP_ACCT : ""
  A_FUNDINGMODE ||--o{ A_DEPRECIATION_WORKFILE : ""
  A_REGISTRATION ||--o{ A_REGISTRATIONVALUE : ""
  A_REGISTRATIONATTRIBUTE ||--o{ A_REGISTRATIONVALUE : ""
```

The diagram shows the 30 most connected tables; 12 more are listed below.

| table | class | scope | rows | description |
|---|---|---|---|---|
| [A_ASSET](A_ASSET) | business | in | 0 |  |
| [A_ASSET_ACCT](A_ASSET_ACCT) | business | in | 0 |  |
| [A_ASSET_ADDITION](A_ASSET_ADDITION) | business | in | 0 |  |
| [A_ASSET_CHANGE](A_ASSET_CHANGE) | business | in | 0 |  |
| [A_ASSET_CHANGE_AMT](A_ASSET_CHANGE_AMT) | business | in | 0 |  |
| [A_ASSET_CLASS](A_ASSET_CLASS) | business | in | 0 |  |
| [A_ASSET_DELIVERY](A_ASSET_DELIVERY) | business | in | 0 |  |
| [A_ASSET_DISPOSED](A_ASSET_DISPOSED) | business | in | 0 |  |
| [A_ASSET_GROUP](A_ASSET_GROUP) | business | in | 9 |  |
| [A_ASSET_GROUP_ACCT](A_ASSET_GROUP_ACCT) | business | in | 6 |  |
| [A_ASSET_GROUP_TRL](A_ASSET_GROUP_TRL) | translation | in | 9 |  |
| [A_ASSET_INFO_FIN](A_ASSET_INFO_FIN) | business | in | 0 |  |
| [A_ASSET_INFO_INS](A_ASSET_INFO_INS) | business | in | 0 |  |
| [A_ASSET_INFO_LIC](A_ASSET_INFO_LIC) | business | in | 0 |  |
| [A_ASSET_INFO_OTH](A_ASSET_INFO_OTH) | business | in | 0 |  |
| [A_ASSET_INFO_TAX](A_ASSET_INFO_TAX) | business | in | 0 |  |
| [A_ASSET_PRODUCT](A_ASSET_PRODUCT) | business | in | 0 |  |
| [A_ASSET_RETIREMENT](A_ASSET_RETIREMENT) | business | in | 0 |  |
| [A_ASSET_REVAL](A_ASSET_REVAL) | business | in | 0 |  |
| [A_ASSET_REVAL_ENTRY](A_ASSET_REVAL_ENTRY) | business | in | 0 |  |
| [A_ASSET_REVAL_INDEX](A_ASSET_REVAL_INDEX) | business | in | 0 |  |
| [A_ASSET_SPLIT](A_ASSET_SPLIT) | business | in | 0 |  |
| [A_ASSET_SPREAD](A_ASSET_SPREAD) | business | in | 2 |  |
| [A_ASSET_TRANSFER](A_ASSET_TRANSFER) | business | in | 0 |  |
| [A_ASSET_TYPE](A_ASSET_TYPE) | business | in | 0 |  |
| [A_ASSET_USE](A_ASSET_USE) | business | in | 0 |  |
| [A_DEPRECIATION](A_DEPRECIATION) | business | in | 11 |  |
| [A_DEPRECIATION_BUILD](A_DEPRECIATION_BUILD) | business | in | 0 |  |
| [A_DEPRECIATION_CONVENTION](A_DEPRECIATION_CONVENTION) | business | in | 6 |  |
| [A_DEPRECIATION_ENTRY](A_DEPRECIATION_ENTRY) | business | in | 0 |  |
| [A_DEPRECIATION_EXP](A_DEPRECIATION_EXP) | business | in | 0 |  |
| [A_DEPRECIATION_FORECAST](A_DEPRECIATION_FORECAST) | business | in | 0 |  |
| [A_DEPRECIATION_METHOD](A_DEPRECIATION_METHOD) | business | in | 3 |  |
| [A_DEPRECIATION_TABLE_DETAIL](A_DEPRECIATION_TABLE_DETAIL) | business | in | 2579 |  |
| [A_DEPRECIATION_TABLE_HEADER](A_DEPRECIATION_TABLE_HEADER) | business | in | 122 |  |
| [A_DEPRECIATION_WORKFILE](A_DEPRECIATION_WORKFILE) | business | in | 0 |  |
| [A_FUNDINGMODE](A_FUNDINGMODE) | business | in | 0 |  |
| [A_FUNDINGMODE_ACCT](A_FUNDINGMODE_ACCT) | business | in | 0 |  |
| [A_REGISTRATION](A_REGISTRATION) | business | in | 0 |  |
| [A_REGISTRATIONATTRIBUTE](A_REGISTRATIONATTRIBUTE) | business | in | 0 |  |
| [A_REGISTRATIONPRODUCT](A_REGISTRATIONPRODUCT) | business | in | 0 |  |
| [A_REGISTRATIONVALUE](A_REGISTRATIONVALUE) | business | in | 0 |  |
