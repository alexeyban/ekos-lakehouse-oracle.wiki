<!-- ekos-docs:managed -->
# Area DD

4 table(s), 4 in scope.

```mermaid
erDiagram
  DD_NETWORKDISTRIBUTION ||--o{ DD_NETWORKDISTRIBUTIONLINE : ""
  DD_ORDER ||--o{ DD_ORDERLINE : ""
```

| table | class | scope | rows | description |
|---|---|---|---|---|
| [DD_NETWORKDISTRIBUTION](DD_NETWORKDISTRIBUTION) | business | in | 2 |  |
| [DD_NETWORKDISTRIBUTIONLINE](DD_NETWORKDISTRIBUTIONLINE) | business | in | 10 |  |
| [DD_ORDER](DD_ORDER) | business | in | 0 |  |
| [DD_ORDERLINE](DD_ORDERLINE) | business | in | 0 |  |
