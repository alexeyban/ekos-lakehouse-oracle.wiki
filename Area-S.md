<!-- ekos-docs:managed -->
# Area S

10 table(s), 10 in scope.

```mermaid
erDiagram
  S_RESOURCE ||--o{ S_RESOURCEASSIGNMENT : ""
  S_RESOURCE ||--o{ S_RESOURCEUNAVAILABLE : ""
  S_RESOURCEASSIGNMENT ||--o{ S_TIMEEXPENSELINE : ""
  S_RESOURCETYPE ||--o{ S_RESOURCE : ""
  S_TIMEEXPENSE ||--o{ S_TIMEEXPENSELINE : ""
  S_TIMETYPE ||--o{ S_TIMEEXPENSELINE : ""
  S_TRAINING ||--o{ S_TRAINING_CLASS : ""
  S_EXPENSETYPE {
  }
```

| table | class | scope | rows | description |
|---|---|---|---|---|
| [S_EXPENSETYPE](S_EXPENSETYPE) | business | in | 1 |  |
| [S_RESOURCE](S_RESOURCE) | business | in | 11 |  |
| [S_RESOURCEASSIGNMENT](S_RESOURCEASSIGNMENT) | business | in | 2 |  |
| [S_RESOURCETYPE](S_RESOURCETYPE) | business | in | 3 |  |
| [S_RESOURCEUNAVAILABLE](S_RESOURCEUNAVAILABLE) | business | in | 2 |  |
| [S_TIMEEXPENSE](S_TIMEEXPENSE) | business | in | 1 |  |
| [S_TIMEEXPENSELINE](S_TIMEEXPENSELINE) | business | in | 4 |  |
| [S_TIMETYPE](S_TIMETYPE) | business | in | 0 |  |
| [S_TRAINING](S_TRAINING) | business | in | 1 |  |
| [S_TRAINING_CLASS](S_TRAINING_CLASS) | business | in | 0 |  |
