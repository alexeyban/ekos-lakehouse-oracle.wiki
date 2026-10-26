<!-- ekos-docs:managed -->
# forbid_multiple_rows_in_dbreplicasyncverifier()

- defined in: `migration/iD11/postgresql/202406072107_IDEMPIERE-6166.sql`
- language: plpgsql · fidelity: statements · statements recovered: 3 · unrecovered: 0
- returns: `TRIGGER`
- also defined in `db/postgresql/functions/dbreplicasyncverifier.sql` (plpgsql)

**Reads:** [DBREPLICASYNCVERIFIER](DBREPLICASYNCVERIFIER)

## Statements

| line | statement | condition | reads | writes |
|---|---|---|---|---|
| 17 | `if` | `(SELECT COUNT(*) FROM dbreplicasyncverifier) > 0` | dbreplicasyncverifier |  |
| 18 | · `raise` |  |  |  |
| 20 | `return` |  |  |  |
