<!-- ekos-docs:managed -->
# Area MFA

4 table(s), 4 in scope.

```mermaid
erDiagram
  MFA_METHOD ||--o{ MFA_REGISTRATION : ""
  MFA_METHOD ||--o{ MFA_RULE : ""
  MFA_REGISTEREDDEVICE {
  }
```

| table | class | scope | rows | description |
|---|---|---|---|---|
| [MFA_METHOD](MFA_METHOD) | business | in | 2 |  |
| [MFA_REGISTEREDDEVICE](MFA_REGISTEREDDEVICE) | business | in | 0 |  |
| [MFA_REGISTRATION](MFA_REGISTRATION) | business | in | 0 |  |
| [MFA_RULE](MFA_RULE) | business | in | 2 |  |
