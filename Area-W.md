<!-- ekos-docs:managed -->
# Area W

11 table(s), 11 in scope.

```mermaid
erDiagram
  W_BASKET ||--o{ W_BASKETLINE : ""
  W_CLICKCOUNT ||--o{ W_ADVERTISEMENT : ""
  W_CLICKCOUNT ||--o{ W_CLICK : ""
  W_COUNTERCOUNT ||--o{ W_ADVERTISEMENT : ""
  W_COUNTERCOUNT ||--o{ W_COUNTER : ""
  W_MAILMSG ||--o{ W_MAILMSG_TRL : ""
  W_STORE ||--o{ W_MAILMSG : ""
  W_STORE ||--o{ W_STORE_TRL : ""
```

| table | class | scope | rows | description |
|---|---|---|---|---|
| [W_ADVERTISEMENT](W_ADVERTISEMENT) | business | in | 1 |  |
| [W_BASKET](W_BASKET) | business | in | 0 |  |
| [W_BASKETLINE](W_BASKETLINE) | business | in | 0 |  |
| [W_CLICK](W_CLICK) | business | in | 0 |  |
| [W_CLICKCOUNT](W_CLICKCOUNT) | business | in | 1 |  |
| [W_COUNTER](W_COUNTER) | business | in | 0 |  |
| [W_COUNTERCOUNT](W_COUNTERCOUNT) | business | in | 1 |  |
| [W_MAILMSG](W_MAILMSG) | business | in | 0 |  |
| [W_MAILMSG_TRL](W_MAILMSG_TRL) | translation | in | 0 |  |
| [W_STORE](W_STORE) | business | in | 1 |  |
| [W_STORE_TRL](W_STORE_TRL) | translation | in | 1 |  |
