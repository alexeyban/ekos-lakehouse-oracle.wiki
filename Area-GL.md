<!-- ekos-docs:managed -->
# Area GL

14 table(s), 14 in scope.

```mermaid
erDiagram
  GL_BUDGET ||--o{ GL_BUDGETCONTROL : ""
  GL_BUDGET ||--o{ GL_JOURNAL : ""
  GL_CATEGORY ||--o{ GL_CATEGORY_TRL : ""
  GL_CATEGORY ||--o{ GL_JOURNAL : ""
  GL_CATEGORY ||--o{ GL_JOURNALBATCH : ""
  GL_CATEGORY ||--o{ GL_JOURNALGENERATOR : ""
  GL_CATEGORY ||--o{ GL_JOURNALGENERATORSOURCE : ""
  GL_DISTRIBUTION ||--o{ GL_DISTRIBUTIONLINE : ""
  GL_FUND ||--o{ GL_FUNDRESTRICTION : ""
  GL_JOURNAL ||--o{ GL_JOURNAL : ""
  GL_JOURNAL ||--o{ GL_JOURNALLINE : ""
  GL_JOURNALBATCH ||--o{ GL_JOURNAL : ""
  GL_JOURNALBATCH ||--o{ GL_JOURNALBATCH : ""
  GL_JOURNALGENERATOR ||--o{ GL_JOURNALGENERATORLINE : ""
  GL_JOURNALGENERATORLINE ||--o{ GL_JOURNALGENERATORSOURCE : ""
```

| table | class | scope | rows | description |
|---|---|---|---|---|
| [GL_BUDGET](GL_BUDGET) | business | in | 1 |  |
| [GL_BUDGETCONTROL](GL_BUDGETCONTROL) | business | in | 0 |  |
| [GL_CATEGORY](GL_CATEGORY) | business | in | 10 |  |
| [GL_CATEGORY_TRL](GL_CATEGORY_TRL) | translation | in | 10 |  |
| [GL_DISTRIBUTION](GL_DISTRIBUTION) | business | in | 1 |  |
| [GL_DISTRIBUTIONLINE](GL_DISTRIBUTIONLINE) | business | in | 2 |  |
| [GL_FUND](GL_FUND) | business | in | 0 |  |
| [GL_FUNDRESTRICTION](GL_FUNDRESTRICTION) | business | in | 0 |  |
| [GL_JOURNAL](GL_JOURNAL) | business | in | 2 |  |
| [GL_JOURNALBATCH](GL_JOURNALBATCH) | business | in | 1 |  |
| [GL_JOURNALGENERATOR](GL_JOURNALGENERATOR) | business | in | 2 |  |
| [GL_JOURNALGENERATORLINE](GL_JOURNALGENERATORLINE) | business | in | 6 |  |
| [GL_JOURNALGENERATORSOURCE](GL_JOURNALGENERATORSOURCE) | business | in | 8 |  |
| [GL_JOURNALLINE](GL_JOURNALLINE) | business | in | 4 |  |
