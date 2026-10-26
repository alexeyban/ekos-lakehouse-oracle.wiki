<!-- ekos-docs:managed -->
# Area EXP

5 table(s), 5 in scope.

```mermaid
erDiagram
  EXP_FORMAT ||--o{ EXP_FORMATLINE : ""
  EXP_PROCESSOR ||--o{ EXP_PROCESSORPARAMETER : ""
  EXP_PROCESSOR_TYPE ||--o{ EXP_PROCESSOR : ""
```

| table | class | scope | rows | description |
|---|---|---|---|---|
| [EXP_FORMAT](EXP_FORMAT) | business | in | 10 |  |
| [EXP_FORMATLINE](EXP_FORMATLINE) | business | in | 43 |  |
| [EXP_PROCESSOR](EXP_PROCESSOR) | business | in | 2 |  |
| [EXP_PROCESSORPARAMETER](EXP_PROCESSORPARAMETER) | business | in | 7 |  |
| [EXP_PROCESSOR_TYPE](EXP_PROCESSOR_TYPE) | business | in | 2 |  |
