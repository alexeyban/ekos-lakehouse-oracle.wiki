<!-- ekos-docs:managed -->
# migr_fix_payment_cashline()

- defined in: `migration-historic/340s-351a/postgresql/166_BF_1866214_cont064.sql`
- language: plpgsql · fidelity: statements · statements recovered: 3 · unrecovered: 0
- returns: `void`

**Reads:** [C_CASH](C_CASH), [C_CASHLINE](C_CASHLINE), [C_PAYMENT](C_PAYMENT)

**Writes:** [C_CASHLINE](C_CASHLINE)

## Statements

| line | statement | condition | reads | writes |
|---|---|---|---|---|
| 11 | `loop` |  | c_cash, c_cashline |  |
| 17 | · `loop` |  | c_payment |  |
| 27 | · · `sql` |  |  | c_cashline |
