<!-- ekos-docs:managed -->
# NextIDByYear()

- defined in: `migration-historic/331b-340s/oracle/089_FR1883270.sql`
- language: plsql · fidelity: statements · statements recovered: 4 · unrecovered: 0
- arguments: `p_AD_Sequence_ID IN NUMBER, p_IncrementNo IN NUMBER, p_CalendarYear IN CHAR, o_NextID OUT NUMBER`
- also defined in `migration-historic/353a-354a/postgresql/379_FR1883270_NextIdByYear.sql` (plpgsql)
- also defined in `migration-historic/353a-354a/oracle/379_FR1883270_NextIdByYear.sql` (plsql)

**Reads:** [AD_SEQUENCE_NO](AD_SEQUENCE_NO)

**Writes:** [AD_SEQUENCE_NO](AD_SEQUENCE_NO)

## Statements

| line | statement | condition | reads | writes |
|---|---|---|---|---|
| 425 | `block` |  |  |  |
| 426 | · `sql` |  | ad_sequence_no |  |
| 433 | · `sql` |  |  | ad_sequence_no |
| 439 | · `perform` |  |  |  |
