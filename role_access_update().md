<!-- ekos-docs:managed -->
# role_access_update()

- defined in: `migration/processes_post_migration/postgresql/04_role_access_update.sql`
- language: plpgsql · fidelity: statements · statements recovered: 28 · unrecovered: 0
- returns: `void`

**Reads:** [AD_ROLE](AD_ROLE)

**Writes:** [AD_DOCUMENT_ACTION_ACCESS](AD_DOCUMENT_ACTION_ACCESS), [AD_FORM_ACCESS](AD_FORM_ACCESS), [AD_INFOWINDOW_ACCESS](AD_INFOWINDOW_ACCESS), [AD_PROCESS_ACCESS](AD_PROCESS_ACCESS), [AD_WINDOW_ACCESS](AD_WINDOW_ACCESS), [AD_WORKFLOW_ACCESS](AD_WORKFLOW_ACCESS)

## Statements

| line | statement | condition | reads | writes |
|---|---|---|---|---|
| 8 | `loop` |  | ad_role |  |
| 13 | · `if` | `r.userlevel = 'S  ' / r.userlevel = ' C ' / r.userlevel = ' CO'` |  |  |
| 15 | · · `assign` |  |  |  |
| 16 | · · `assign` |  |  |  |
| 19 | · · `assign` |  |  |  |
| 20 | · · `assign` |  |  |  |
| 23 | · · `assign` |  |  |  |
| 24 | · · `assign` |  |  |  |
| 26 | · · `assign` |  |  |  |
| 27 | · · `assign` |  |  |  |
| 31 | · `assign` |  |  |  |
| 39 | · `dynamic_execute` |  |  |  |
| 41 | · `assign` |  |  |  |
| 49 | · `dynamic_execute` |  |  |  |
| 51 | · `assign` |  |  |  |
| 59 | · `dynamic_execute` |  |  |  |
| 61 | · `assign` |  |  |  |
| 69 | · `dynamic_execute` |  |  |  |
| 71 | · `assign` |  |  |  |
| 81 | · `dynamic_execute` |  |  |  |
| 83 | · `assign` |  |  |  |
| 92 | · `dynamic_execute` |  |  |  |
| 94 | · `sql` |  |  | ad_window_access |
| 95 | · `sql` |  |  | ad_process_access |
| 96 | · `sql` |  |  | ad_form_access |
| 97 | · `sql` |  |  | ad_workflow_access |
| 98 | · `sql` |  |  | ad_document_action_access |
| 99 | · `sql` |  |  | ad_infowindow_access |
