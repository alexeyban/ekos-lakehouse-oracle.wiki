<!-- ekos-docs:managed -->
# get1099bucket()

- defined in: `oracle://idempiere-db/ADEMPIERE/function/GET1099BUCKET`
- language: plsql · fidelity: statements · statements recovered: 2 · unrecovered: 0
- arguments: `p_cbpartner_id IN NUMBER, p_cut_date IN DATE, p_bucket IN NUMBER`
- returns: `NUMBER`
- also defined in `migration-historic/i1.0a-i1.0b/postgresql/201303181330_IDEMPIERE-764.sql` (plpgsql)
- also defined in `migration-historic/i2.0z/postgresql/201405301149_IDEMPIERE-1953.sql` (plpgsql)
- also defined in `db/oracle/functions/get1099bucket.sql` (plsql)
- also defined in `migration-historic/i1.0a-i1.0b/oracle/201303181330_IDEMPIERE-764.sql` (plsql)
- also defined in `db/postgresql/functions/get1099bucket.sql` (plpgsql)

**Reads:** `C_1099BOX`, [C_DOCTYPE](Sales-C_DOCTYPE), [C_INVOICE](Sales-C_INVOICE), [C_INVOICELINE](Sales-C_INVOICELINE)

## Statements

| line | statement | condition | reads | writes |
|---|---|---|---|---|
| 20 | `sql` |  | c_1099box, c_doctype, c_invoice, c_invoiceline |  |
| 39 | `return` |  |  |  |
