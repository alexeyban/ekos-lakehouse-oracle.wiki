<!-- ekos-docs:managed -->
# Area PA

30 table(s), 30 in scope.

```mermaid
erDiagram
  PA_BENCHMARK ||--o{ PA_BENCHMARKDATA : ""
  PA_BENCHMARK ||--o{ PA_MEASURE : ""
  PA_COLORSCHEMA ||--o{ PA_GOAL : ""
  PA_DASHBOARDCONTENT ||--o{ PA_DASHBOARDCONTENT_ACCESS : ""
  PA_DASHBOARDCONTENT ||--o{ PA_DASHBOARDCONTENT_TRL : ""
  PA_DASHBOARDCONTENT ||--o{ PA_DASHBOARDPREFERENCE : ""
  PA_DOCUMENTSTATUS ||--o{ PA_DOCUMENTSTATUSACCESS : ""
  PA_DOCUMENTSTATUS ||--o{ PA_DOCUMENTSTATUS_TRL : ""
  PA_GOAL ||--o{ PA_DASHBOARDCONTENT : ""
  PA_GOAL ||--o{ PA_GOAL : ""
  PA_GOAL ||--o{ PA_GOALRESTRICTION : ""
  PA_HIERARCHY ||--o{ PA_MEASURE : ""
  PA_MEASURE ||--o{ PA_ACHIEVEMENT : ""
  PA_MEASURE ||--o{ PA_GOAL : ""
  PA_MEASURECALC ||--o{ PA_MEASURE : ""
  PA_MEASURECALC ||--o{ PA_RATIOELEMENT : ""
  PA_RATIO ||--o{ PA_MEASURE : ""
  PA_RATIO ||--o{ PA_RATIOELEMENT : ""
  PA_REPORTCOLUMN ||--o{ PA_REPORTCOLUMN : ""
  PA_REPORTCOLUMN ||--o{ PA_REPORTCOLUMN_TRL : ""
  PA_REPORTCOLUMNSET ||--o{ PA_REPORT : ""
  PA_REPORTCOLUMNSET ||--o{ PA_REPORTCOLUMN : ""
  PA_REPORTCUBE ||--o{ PA_REPORT : ""
  PA_REPORTLINE ||--o{ PA_REPORTLINE : ""
  PA_REPORTLINE ||--o{ PA_REPORTLINE_TRL : ""
  PA_REPORTLINE ||--o{ PA_REPORTSOURCE : ""
  PA_REPORTLINESET ||--o{ PA_REPORT : ""
  PA_REPORTLINESET ||--o{ PA_REPORTLINE : ""
  PA_SLA_CRITERIA ||--o{ PA_SLA_GOAL : ""
  PA_SLA_GOAL ||--o{ PA_SLA_MEASURE : ""
```

| table | class | scope | rows | description |
|---|---|---|---|---|
| [PA_ACHIEVEMENT](PA_ACHIEVEMENT) | business | in | 0 |  |
| [PA_BENCHMARK](PA_BENCHMARK) | business | in | 0 |  |
| [PA_BENCHMARKDATA](PA_BENCHMARKDATA) | business | in | 0 |  |
| [PA_COLORSCHEMA](PA_COLORSCHEMA) | business | in | 2 |  |
| [PA_DASHBOARDCONTENT](PA_DASHBOARDCONTENT) | business | in | 12 |  |
| [PA_DASHBOARDCONTENT_ACCESS](PA_DASHBOARDCONTENT_ACCESS) | business | in | 2 |  |
| [PA_DASHBOARDCONTENT_TRL](PA_DASHBOARDCONTENT_TRL) | translation | in | 12 |  |
| [PA_DASHBOARDPREFERENCE](PA_DASHBOARDPREFERENCE) | business | in | 0 |  |
| [PA_DOCUMENTSTATUS](PA_DOCUMENTSTATUS) | business | in | 6 |  |
| [PA_DOCUMENTSTATUSACCESS](PA_DOCUMENTSTATUSACCESS) | business | in | 0 |  |
| [PA_DOCUMENTSTATUS_TRL](PA_DOCUMENTSTATUS_TRL) | translation | in | 6 |  |
| [PA_GOAL](PA_GOAL) | business | in | 4 |  |
| [PA_GOALRESTRICTION](PA_GOALRESTRICTION) | business | in | 0 |  |
| [PA_HIERARCHY](PA_HIERARCHY) | business | in | 0 |  |
| [PA_MEASURE](PA_MEASURE) | business | in | 4 |  |
| [PA_MEASURECALC](PA_MEASURECALC) | business | in | 6 |  |
| [PA_RATIO](PA_RATIO) | business | in | 1 |  |
| [PA_RATIOELEMENT](PA_RATIOELEMENT) | business | in | 3 |  |
| [PA_REPORT](PA_REPORT) | business | in | 3 |  |
| [PA_REPORTCOLUMN](PA_REPORTCOLUMN) | business | in | 17 |  |
| [PA_REPORTCOLUMNSET](PA_REPORTCOLUMNSET) | business | in | 3 |  |
| [PA_REPORTCOLUMN_TRL](PA_REPORTCOLUMN_TRL) | translation | in | 17 |  |
| [PA_REPORTCUBE](PA_REPORTCUBE) | business | in | 0 |  |
| [PA_REPORTLINE](PA_REPORTLINE) | business | in | 113 |  |
| [PA_REPORTLINESET](PA_REPORTLINESET) | business | in | 3 |  |
| [PA_REPORTLINE_TRL](PA_REPORTLINE_TRL) | translation | in | 113 |  |
| [PA_REPORTSOURCE](PA_REPORTSOURCE) | business | in | 93 |  |
| [PA_SLA_CRITERIA](PA_SLA_CRITERIA) | business | in | 2 |  |
| [PA_SLA_GOAL](PA_SLA_GOAL) | business | in | 1 |  |
| [PA_SLA_MEASURE](PA_SLA_MEASURE) | business | in | 1 |  |
