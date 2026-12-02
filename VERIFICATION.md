# Verification — 2 December 2026

Verified in headless Microsoft Edge using Playwright with a fresh isolated browser profile and a local file URL.

Passed checks:

1. Seed dashboard renders all nine chart rows.
2. Create a case with required fields and persist it across reload.
3. Reject closing a case without a resolution reason.
4. Save closure and internal notes.
5. Search and combined filters, including an empty result.
6. Employee view includes only assigned cases; profile switching resets filters.
7. Whole-database backup and restore controls are hidden for employees and functions check the supervisor role.
8. Reject structurally invalid JSON backup before replacing data.
9. Restore valid backup, repair reference numbering, and require profile reselection.
10. Preserve an inactive employee as the current assignee in case details.
11. No horizontal page overflow at a 390px mobile viewport for dashboard and workflow.
12. Six workflow steps render; desktop and mobile previews visually reviewed.
13. No browser JavaScript errors during the tested workflows.

Charts use current visible case data. Each count has a readable text equivalent. The workload chart describes open case counts, not employee performance.

These are application smoke checks, not an audit of a production service. Local role selection is a UI simulation. No AI model, retrieval system, or production authentication is present, and no AI evaluation results are claimed.

14. Simulated storage quota failure rolls back the in-memory mutation and shows an error without reporting success.
15. Workflow PDF rendered and visually inspected: one A4 landscape page, with all six steps and architecture visible.
