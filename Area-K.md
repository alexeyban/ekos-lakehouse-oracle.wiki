<!-- ekos-docs:managed -->
# Area K

13 table(s), 12 in scope.

```mermaid
erDiagram
  K_CATEGORY ||--o{ K_CATEGORYVALUE : ""
  K_CATEGORY ||--o{ K_ENTRYCATEGORY : ""
  K_CATEGORYVALUE ||--o{ K_ENTRYCATEGORY : ""
  K_ENTRY ||--o{ K_COMMENT : ""
  K_ENTRY ||--o{ K_ENTRYCATEGORY : ""
  K_ENTRY ||--o{ K_ENTRYRELATED : ""
  K_SOURCE ||--o{ K_ENTRY : ""
  K_TOPIC ||--o{ K_ENTRY : ""
  K_TYPE ||--o{ K_TOPIC : ""
  K_INDEX {
  }
  K_INDEXSTOP {
  }
  K_SYNONYM {
  }
```

| table | class | scope | rows | description |
|---|---|---|---|---|
| [K_CATEGORY](K_CATEGORY) | business | in | 1 |  |
| [K_CATEGORYVALUE](K_CATEGORYVALUE) | business | in | 0 |  |
| [K_COMMENT](K_COMMENT) | business | in | 0 |  |
| [K_ENTRY](K_ENTRY) | business | in | 0 |  |
| [K_ENTRYCATEGORY](K_ENTRYCATEGORY) | business | in | 0 |  |
| [K_ENTRYRELATED](K_ENTRYRELATED) | business | in | 0 |  |
| [K_INDEX](K_INDEX) | business | in | 0 |  |
| `K_INDEXLOG` | log | out | 0 |  |
| [K_INDEXSTOP](K_INDEXSTOP) | business | in | 0 |  |
| [K_SOURCE](K_SOURCE) | business | in | 1 |  |
| [K_SYNONYM](K_SYNONYM) | business | in | 0 |  |
| [K_TOPIC](K_TOPIC) | business | in | 1 |  |
| [K_TYPE](K_TYPE) | business | in | 2 |  |
