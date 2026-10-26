<!-- ekos-docs:managed -->
# Area CM

38 table(s), 37 in scope.

```mermaid
erDiagram
  CM_ACCESSPROFILE ||--o{ CM_ACCESSCONTAINER : ""
  CM_ACCESSPROFILE ||--o{ CM_ACCESSLISTBPGROUP : ""
  CM_ACCESSPROFILE ||--o{ CM_ACCESSLISTROLE : ""
  CM_ACCESSPROFILE ||--o{ CM_ACCESSMEDIA : ""
  CM_ACCESSPROFILE ||--o{ CM_ACCESSNEWSCHANNEL : ""
  CM_ACCESSPROFILE ||--o{ CM_ACCESSSTAGE : ""
  CM_AD_CAT ||--o{ CM_AD : ""
  CM_AD_CAT ||--o{ CM_TEMPLATE_AD_CAT : ""
  CM_CHAT ||--o{ CM_CHATENTRY : ""
  CM_CHAT ||--o{ CM_CHATUPDATE : ""
  CM_CHATENTRY ||--o{ CM_CHATENTRY : ""
  CM_CHATTYPE ||--o{ CM_CHAT : ""
  CM_CHATTYPE ||--o{ CM_CHATTYPEUPDATE : ""
  CM_CONTAINER ||--o{ CM_ACCESSCONTAINER : ""
  CM_CONTAINER ||--o{ CM_CONTAINER : ""
  CM_CONTAINER ||--o{ CM_CONTAINERTTABLE : ""
  CM_CONTAINER ||--o{ CM_CONTAINER_ELEMENT : ""
  CM_CONTAINER ||--o{ CM_WEBPROJECT_DOMAIN : ""
  CM_CSTAGE ||--o{ CM_ACCESSSTAGE : ""
  CM_CSTAGE ||--o{ CM_CSTAGE : ""
  CM_CSTAGE ||--o{ CM_CSTAGETTABLE : ""
  CM_CSTAGE ||--o{ CM_CSTAGE_ELEMENT : ""
  CM_MEDIA ||--o{ CM_ACCESSMEDIA : ""
  CM_MEDIA ||--o{ CM_AD : ""
  CM_MEDIA ||--o{ CM_MEDIADEPLOY : ""
  CM_MEDIA_SERVER ||--o{ CM_MEDIADEPLOY : ""
  CM_NEWSCHANNEL ||--o{ CM_ACCESSNEWSCHANNEL : ""
  CM_TEMPLATE ||--o{ CM_CONTAINER : ""
  CM_TEMPLATE ||--o{ CM_CSTAGE : ""
  CM_TEMPLATE ||--o{ CM_TEMPLATETABLE : ""
  CM_TEMPLATE ||--o{ CM_TEMPLATE_AD_CAT : ""
  CM_TEMPLATETABLE ||--o{ CM_CONTAINERTTABLE : ""
  CM_TEMPLATETABLE ||--o{ CM_CSTAGETTABLE : ""
  CM_WEBPROJECT ||--o{ CM_AD_CAT : ""
  CM_WEBPROJECT ||--o{ CM_BROADCASTSERVER : ""
  CM_WEBPROJECT ||--o{ CM_CONTAINER : ""
  CM_WEBPROJECT ||--o{ CM_CSTAGE : ""
  CM_WEBPROJECT ||--o{ CM_MEDIA : ""
  CM_WEBPROJECT ||--o{ CM_MEDIA_SERVER : ""
  CM_WEBPROJECT ||--o{ CM_NEWSCHANNEL : ""
  CM_WEBPROJECT ||--o{ CM_TEMPLATE : ""
  CM_WEBPROJECT ||--o{ CM_WEBPROJECT_DOMAIN : ""
```

The diagram shows the 30 most connected tables; 7 more are listed below.

| table | class | scope | rows | description |
|---|---|---|---|---|
| [CM_ACCESSCONTAINER](CM_ACCESSCONTAINER) | business | in | 0 |  |
| [CM_ACCESSLISTBPGROUP](CM_ACCESSLISTBPGROUP) | business | in | 0 |  |
| [CM_ACCESSLISTROLE](CM_ACCESSLISTROLE) | business | in | 0 |  |
| [CM_ACCESSMEDIA](CM_ACCESSMEDIA) | business | in | 0 |  |
| [CM_ACCESSNEWSCHANNEL](CM_ACCESSNEWSCHANNEL) | business | in | 0 |  |
| [CM_ACCESSPROFILE](CM_ACCESSPROFILE) | business | in | 0 |  |
| [CM_ACCESSSTAGE](CM_ACCESSSTAGE) | business | in | 0 |  |
| [CM_AD](CM_AD) | business | in | 0 |  |
| [CM_AD_CAT](CM_AD_CAT) | business | in | 0 |  |
| [CM_BROADCASTSERVER](CM_BROADCASTSERVER) | business | in | 0 |  |
| [CM_CHAT](CM_CHAT) | business | in | 0 |  |
| [CM_CHATENTRY](CM_CHATENTRY) | business | in | 0 |  |
| [CM_CHATTYPE](CM_CHATTYPE) | business | in | 0 |  |
| [CM_CHATTYPEUPDATE](CM_CHATTYPEUPDATE) | business | in | 0 |  |
| [CM_CHATUPDATE](CM_CHATUPDATE) | business | in | 0 |  |
| [CM_CONTAINER](CM_CONTAINER) | business | in | 5 |  |
| [CM_CONTAINERTTABLE](CM_CONTAINERTTABLE) | business | in | 0 |  |
| [CM_CONTAINER_ELEMENT](CM_CONTAINER_ELEMENT) | business | in | 6 |  |
| [CM_CONTAINER_ELEMENT_TRL](CM_CONTAINER_ELEMENT_TRL) | translation | in | 6 |  |
| [CM_CONTAINER_TRL](CM_CONTAINER_TRL) | translation | in | 5 |  |
| [CM_CONTAINER_URL](CM_CONTAINER_URL) | business | in | 0 |  |
| [CM_CSTAGE](CM_CSTAGE) | business | in | 5 |  |
| [CM_CSTAGETTABLE](CM_CSTAGETTABLE) | business | in | 0 |  |
| [CM_CSTAGE_ELEMENT](CM_CSTAGE_ELEMENT) | business | in | 7 |  |
| [CM_CSTAGE_ELEMENT_TRL](CM_CSTAGE_ELEMENT_TRL) | translation | in | 7 |  |
| [CM_CSTAGE_TRL](CM_CSTAGE_TRL) | translation | in | 5 |  |
| [CM_MEDIA](CM_MEDIA) | business | in | 3 |  |
| [CM_MEDIADEPLOY](CM_MEDIADEPLOY) | business | in | 0 |  |
| [CM_MEDIA_SERVER](CM_MEDIA_SERVER) | business | in | 1 |  |
| [CM_NEWSCHANNEL](CM_NEWSCHANNEL) | business | in | 0 |  |
| [CM_NEWSITEM](CM_NEWSITEM) | business | in | 0 |  |
| [CM_TEMPLATE](CM_TEMPLATE) | business | in | 4 |  |
| [CM_TEMPLATETABLE](CM_TEMPLATETABLE) | business | in | 0 |  |
| [CM_TEMPLATE_AD_CAT](CM_TEMPLATE_AD_CAT) | business | in | 0 |  |
| `CM_WEBACCESSLOG` | log | out | 0 |  |
| [CM_WEBPROJECT](CM_WEBPROJECT) | business | in | 1 |  |
| [CM_WEBPROJECT_DOMAIN](CM_WEBPROJECT_DOMAIN) | business | in | 1 |  |
| [CM_WIKITOKEN](CM_WIKITOKEN) | business | in | 0 |  |
