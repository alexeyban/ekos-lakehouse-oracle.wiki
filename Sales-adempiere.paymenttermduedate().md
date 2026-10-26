<!-- ekos-docs:managed -->
# adempiere.paymenttermduedate()

- defined in: `migration-historic/353a-354a/postgresql/442_BF2710889_PaymentTermDueDate.sql`
- language: plpgsql · fidelity: statements · statements recovered: 10 · unrecovered: 0
- arguments: `in paymentterm_id numeric, in docdate timestamptz`
- returns: `timestamptz`

**Reads:** [C_PAYMENTTERM](Sales-C_PAYMENTTERM)

## Statements

| line | statement | condition | reads | writes |
|---|---|---|---|---|
| 27 | `loop` |  | c_paymentterm |  |
| 33 | · `if` | `(p.IsDueFixed = 'Y')` |  |  |
| 34 | · · `assign` |  |  |  |
| 35 | · · `assign` |  |  |  |
| 36 | · · `assign` |  |  |  |
| 37 | · · `assign` |  |  |  |
| 38 | · · `if` | `(NoDays > p.FixMonthCutoff)` |  |  |
| 39 | · · · `assign` |  |  |  |
| 42 | · · `assign` |  |  |  |
| 45 | `return` |  |  |  |
