<!-- ekos-docs:managed -->
# Area ASP

13 table(s), 13 in scope.

```mermaid
erDiagram
  ASP_LEVEL ||--o{ ASP_CLIENTLEVEL : ""
  ASP_LEVEL ||--o{ ASP_FORM : ""
  ASP_LEVEL ||--o{ ASP_PROCESS : ""
  ASP_LEVEL ||--o{ ASP_REF_LIST : ""
  ASP_LEVEL ||--o{ ASP_TASK : ""
  ASP_LEVEL ||--o{ ASP_WINDOW : ""
  ASP_LEVEL ||--o{ ASP_WORKFLOW : ""
  ASP_MODULE ||--o{ ASP_CLIENTLEVEL : ""
  ASP_MODULE ||--o{ ASP_LEVEL : ""
  ASP_PROCESS ||--o{ ASP_PROCESS_PARA : ""
  ASP_TAB ||--o{ ASP_FIELD : ""
  ASP_WINDOW ||--o{ ASP_TAB : ""
  ASP_CLIENTEXCEPTION {
  }
```

| table | class | scope | rows | description |
|---|---|---|---|---|
| [ASP_CLIENTEXCEPTION](ASP_CLIENTEXCEPTION) | business | in | 0 |  |
| [ASP_CLIENTLEVEL](ASP_CLIENTLEVEL) | business | in | 0 |  |
| [ASP_FIELD](ASP_FIELD) | business | in | 0 |  |
| [ASP_FORM](ASP_FORM) | business | in | 0 |  |
| [ASP_LEVEL](ASP_LEVEL) | business | in | 0 |  |
| [ASP_MODULE](ASP_MODULE) | business | in | 0 |  |
| [ASP_PROCESS](ASP_PROCESS) | business | in | 0 |  |
| [ASP_PROCESS_PARA](ASP_PROCESS_PARA) | business | in | 0 |  |
| [ASP_REF_LIST](ASP_REF_LIST) | business | in | 0 |  |
| [ASP_TAB](ASP_TAB) | business | in | 0 |  |
| [ASP_TASK](ASP_TASK) | business | in | 0 |  |
| [ASP_WINDOW](ASP_WINDOW) | business | in | 0 |  |
| [ASP_WORKFLOW](ASP_WORKFLOW) | business | in | 0 |  |
