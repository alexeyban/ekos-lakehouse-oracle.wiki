<!-- ekos-docs:managed -->
# Area IMP

4 table(s), 3 in scope.

```mermaid
erDiagram
  IMP_PROCESSOR ||--o{ IMP_PROCESSORPARAMETER : ""
  IMP_PROCESSOR_TYPE ||--o{ IMP_PROCESSOR : ""
```

| table | class | scope | rows | description |
|---|---|---|---|---|
| [IMP_PROCESSOR](IMP_PROCESSOR) | business | in | 2 |  |
| `IMP_PROCESSORLOG` | log | out | 0 |  |
| [IMP_PROCESSORPARAMETER](IMP_PROCESSORPARAMETER) | business | in | 6 |  |
| [IMP_PROCESSOR_TYPE](IMP_PROCESSOR_TYPE) | business | in | 2 |  |
