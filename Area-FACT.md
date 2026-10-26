<!-- ekos-docs:managed -->
# Area FACT

3 table(s), 3 in scope.

```mermaid
erDiagram
  FACT_ACCT ||--o{ FACT_RECONCILIATION : ""
  FACT_ACCT_SUMMARY {
  }
```

| table | class | scope | rows | description |
|---|---|---|---|---|
| [FACT_ACCT](FACT_ACCT) | business | in | 0 |  |
| [FACT_ACCT_SUMMARY](FACT_ACCT_SUMMARY) | business | in | 0 |  |
| [FACT_RECONCILIATION](FACT_RECONCILIATION) | business | in | 0 |  |
