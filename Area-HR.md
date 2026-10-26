<!-- ekos-docs:managed -->
# Area HR

18 table(s), 18 in scope.

```mermaid
erDiagram
  HR_CONCEPT ||--o{ HR_ATTRIBUTE : ""
  HR_CONCEPT ||--o{ HR_CONCEPT_ACCT : ""
  HR_CONCEPT ||--o{ HR_MOVEMENT : ""
  HR_CONCEPT ||--o{ HR_PAYROLLCONCEPT : ""
  HR_CONCEPT_CATEGORY ||--o{ HR_CONCEPT : ""
  HR_CONCEPT_CATEGORY ||--o{ HR_MOVEMENT : ""
  HR_CONTRACT ||--o{ HR_PAYROLL : ""
  HR_DEPARTMENT ||--o{ HR_ATTRIBUTE : ""
  HR_DEPARTMENT ||--o{ HR_CONCEPT : ""
  HR_DEPARTMENT ||--o{ HR_EMPLOYEE : ""
  HR_DEPARTMENT ||--o{ HR_JOB : ""
  HR_DEPARTMENT ||--o{ HR_LIST : ""
  HR_DEPARTMENT ||--o{ HR_MOVEMENT : ""
  HR_DEPARTMENT ||--o{ HR_PROCESS : ""
  HR_EMPLOYEE ||--o{ HR_ATTRIBUTE : ""
  HR_EMPLOYEE ||--o{ HR_LIST : ""
  HR_EMPLOYEE ||--o{ HR_PROCESS : ""
  HR_JOB ||--o{ HR_ATTRIBUTE : ""
  HR_JOB ||--o{ HR_CONCEPT : ""
  HR_JOB ||--o{ HR_EMPLOYEE : ""
  HR_JOB ||--o{ HR_JOB : ""
  HR_JOB ||--o{ HR_MOVEMENT : ""
  HR_JOB ||--o{ HR_PROCESS : ""
  HR_LIST ||--o{ HR_LISTVERSION : ""
  HR_LISTTYPE ||--o{ HR_LIST : ""
  HR_LISTVERSION ||--o{ HR_LISTLINE : ""
  HR_PAYROLL ||--o{ HR_ATTRIBUTE : ""
  HR_PAYROLL ||--o{ HR_CONCEPT : ""
  HR_PAYROLL ||--o{ HR_EMPLOYEE : ""
  HR_PAYROLL ||--o{ HR_LIST : ""
  HR_PAYROLL ||--o{ HR_PAYROLLCONCEPT : ""
  HR_PAYROLL ||--o{ HR_PERIOD : ""
  HR_PAYROLL ||--o{ HR_PROCESS : ""
  HR_PAYROLL ||--o{ HR_YEAR : ""
  HR_PERIOD ||--o{ HR_PROCESS : ""
  HR_PROCESS ||--o{ HR_MOVEMENT : ""
  HR_PROCESS ||--o{ HR_PROCESS : ""
  HR_YEAR ||--o{ HR_PERIOD : ""
```

| table | class | scope | rows | description |
|---|---|---|---|---|
| [HR_ATTRIBUTE](HR_ATTRIBUTE) | business | in | 0 |  |
| [HR_CONCEPT](HR_CONCEPT) | business | in | 0 |  |
| [HR_CONCEPT_ACCT](HR_CONCEPT_ACCT) | business | in | 0 |  |
| [HR_CONCEPT_CATEGORY](HR_CONCEPT_CATEGORY) | business | in | 0 |  |
| [HR_CONTRACT](HR_CONTRACT) | business | in | 0 |  |
| [HR_DEPARTMENT](HR_DEPARTMENT) | business | in | 0 |  |
| [HR_EMPLOYEE](HR_EMPLOYEE) | business | in | 0 |  |
| [HR_JOB](HR_JOB) | business | in | 0 |  |
| [HR_LIST](HR_LIST) | business | in | 0 |  |
| [HR_LISTLINE](HR_LISTLINE) | business | in | 0 |  |
| [HR_LISTTYPE](HR_LISTTYPE) | business | in | 0 |  |
| [HR_LISTVERSION](HR_LISTVERSION) | business | in | 0 |  |
| [HR_MOVEMENT](HR_MOVEMENT) | business | in | 0 |  |
| [HR_PAYROLL](HR_PAYROLL) | business | in | 0 |  |
| [HR_PAYROLLCONCEPT](HR_PAYROLLCONCEPT) | business | in | 0 |  |
| [HR_PERIOD](HR_PERIOD) | business | in | 0 |  |
| [HR_PROCESS](HR_PROCESS) | business | in | 0 |  |
| [HR_YEAR](HR_YEAR) | business | in | 0 |  |
