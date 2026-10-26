<!-- ekos-docs:managed -->
# Area B

10 table(s), 10 in scope.

```mermaid
erDiagram
  B_BUYER ||--o{ B_BID : ""
  B_BUYER ||--o{ B_BUYERFUNDS : ""
  B_BUYERFUNDS ||--o{ B_BID : ""
  B_SELLER ||--o{ B_OFFER : ""
  B_SELLER ||--o{ B_SELLERFUNDS : ""
  B_SELLERFUNDS ||--o{ B_OFFER : ""
  B_TOPIC ||--o{ B_BID : ""
  B_TOPIC ||--o{ B_BIDCOMMENT : ""
  B_TOPIC ||--o{ B_OFFER : ""
  B_TOPICCATEGORY ||--o{ B_TOPIC : ""
  B_TOPICTYPE ||--o{ B_TOPIC : ""
  B_TOPICTYPE ||--o{ B_TOPICCATEGORY : ""
```

| table | class | scope | rows | description |
|---|---|---|---|---|
| [B_BID](B_BID) | business | in | 0 |  |
| [B_BIDCOMMENT](B_BIDCOMMENT) | business | in | 0 |  |
| [B_BUYER](B_BUYER) | business | in | 0 |  |
| [B_BUYERFUNDS](B_BUYERFUNDS) | business | in | 0 |  |
| [B_OFFER](B_OFFER) | business | in | 0 |  |
| [B_SELLER](B_SELLER) | business | in | 0 |  |
| [B_SELLERFUNDS](B_SELLERFUNDS) | business | in | 0 |  |
| [B_TOPIC](B_TOPIC) | business | in | 0 |  |
| [B_TOPICCATEGORY](B_TOPICCATEGORY) | business | in | 0 |  |
| [B_TOPICTYPE](B_TOPICTYPE) | business | in | 0 |  |
