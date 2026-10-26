<!-- ekos-docs:managed -->
# Area R

28 table(s), 27 in scope.

```mermaid
erDiagram
  R_CATEGORY ||--o{ R_CATEGORYUPDATES : ""
  R_CATEGORY ||--o{ R_REQUEST : ""
  R_CATEGORY ||--o{ R_REQUESTACTION : ""
  R_GROUP ||--o{ R_GROUPUPDATES : ""
  R_GROUP ||--o{ R_REQUEST : ""
  R_GROUP ||--o{ R_REQUESTACTION : ""
  R_INTERESTAREA ||--o{ R_CONTACTINTEREST : ""
  R_ISSUEPROJECT ||--o{ R_ISSUESOURCE : ""
  R_ISSUERECOMMENDATION ||--o{ R_ISSUEKNOWN : ""
  R_ISSUESTATUS ||--o{ R_ISSUEKNOWN : ""
  R_ISSUESYSTEM ||--o{ R_ISSUESOURCE : ""
  R_ISSUEUSER ||--o{ R_ISSUESOURCE : ""
  R_MAILTEXT ||--o{ R_MAILTEXT_TRL : ""
  R_MAILTEXT ||--o{ R_REQUEST : ""
  R_REQUEST ||--o{ R_ISSUEKNOWN : ""
  R_REQUEST ||--o{ R_REQUEST : ""
  R_REQUEST ||--o{ R_REQUESTACTION : ""
  R_REQUEST ||--o{ R_REQUESTUPDATE : ""
  R_REQUEST ||--o{ R_REQUESTUPDATES : ""
  R_REQUESTPROCESSOR ||--o{ R_REQUESTPROCESSOR_ROUTE : ""
  R_REQUESTTYPE ||--o{ R_REQUEST : ""
  R_REQUESTTYPE ||--o{ R_REQUESTACTION : ""
  R_REQUESTTYPE ||--o{ R_REQUESTPROCESSOR : ""
  R_REQUESTTYPE ||--o{ R_REQUESTPROCESSOR_ROUTE : ""
  R_REQUESTTYPE ||--o{ R_REQUESTTYPEUPDATES : ""
  R_RESOLUTION ||--o{ R_REQUEST : ""
  R_RESOLUTION ||--o{ R_REQUESTACTION : ""
  R_STANDARDRESPONSE ||--o{ R_REQUEST : ""
  R_STATUS ||--o{ R_REQUEST : ""
  R_STATUS ||--o{ R_REQUESTACTION : ""
  R_STATUS ||--o{ R_STATUS : ""
  R_STATUSCATEGORY ||--o{ R_REQUESTTYPE : ""
  R_STATUSCATEGORY ||--o{ R_STATUS : ""
```

| table | class | scope | rows | description |
|---|---|---|---|---|
| [R_CATEGORY](R_CATEGORY) | business | in | 3 |  |
| [R_CATEGORYUPDATES](R_CATEGORYUPDATES) | business | in | 1 |  |
| [R_CONTACTINTEREST](R_CONTACTINTEREST) | business | in | 1 |  |
| [R_GROUP](R_GROUP) | business | in | 2 |  |
| [R_GROUPUPDATES](R_GROUPUPDATES) | business | in | 1 |  |
| [R_INTERESTAREA](R_INTERESTAREA) | business | in | 2 |  |
| [R_ISSUEKNOWN](R_ISSUEKNOWN) | business | in | 0 |  |
| [R_ISSUEPROJECT](R_ISSUEPROJECT) | business | in | 0 |  |
| [R_ISSUERECOMMENDATION](R_ISSUERECOMMENDATION) | business | in | 0 |  |
| [R_ISSUESOURCE](R_ISSUESOURCE) | business | in | 0 |  |
| [R_ISSUESTATUS](R_ISSUESTATUS) | business | in | 0 |  |
| [R_ISSUESYSTEM](R_ISSUESYSTEM) | business | in | 0 |  |
| [R_ISSUEUSER](R_ISSUEUSER) | business | in | 0 |  |
| [R_MAILTEXT](R_MAILTEXT) | business | in | 3 |  |
| [R_MAILTEXT_TRL](R_MAILTEXT_TRL) | translation | in | 3 |  |
| [R_REQUEST](R_REQUEST) | business | in | 1 |  |
| [R_REQUESTACTION](R_REQUESTACTION) | business | in | 2 |  |
| [R_REQUESTPROCESSOR](R_REQUESTPROCESSOR) | business | in | 1 |  |
| `R_REQUESTPROCESSORLOG` | log | out | 0 |  |
| [R_REQUESTPROCESSOR_ROUTE](R_REQUESTPROCESSOR_ROUTE) | business | in | 1 |  |
| [R_REQUESTTYPE](R_REQUESTTYPE) | business | in | 3 |  |
| [R_REQUESTTYPEUPDATES](R_REQUESTTYPEUPDATES) | business | in | 1 |  |
| [R_REQUESTUPDATE](R_REQUESTUPDATE) | business | in | 1 |  |
| [R_REQUESTUPDATES](R_REQUESTUPDATES) | business | in | 0 |  |
| [R_RESOLUTION](R_RESOLUTION) | business | in | 3 |  |
| [R_STANDARDRESPONSE](R_STANDARDRESPONSE) | business | in | 1 |  |
| [R_STATUS](R_STATUS) | business | in | 4 |  |
| [R_STATUSCATEGORY](R_STATUSCATEGORY) | business | in | 1 |  |
