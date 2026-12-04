# Feature reference

## Existing workspace

- Dashboard with account balance, monthly income, monthly expenses, savings rate and charts.
- Transaction entry for income, expenses and transfers.
- Account management.
- Category budgets.
- Savings goals and contributions.
- Reports with custom date range, CSV export and browser printing.
- Recurring transaction rules with a manual “run due” action.
- Arabic and English interface, RTL/LTR direction, light/dark theme.
- JSON backup and restore.

## 2.2.0 additions

- Updated original developer portrait and INFINITY MEN2 logo supplied by the owner.
- Dedicated finance hero artwork.
- Quick command palette (`Ctrl+K` or `/`) for navigation, transaction search and common actions.
- Keyboard shortcuts (`Ctrl+N`, `Ctrl+Shift+B`, `Ctrl+Shift+P`, `Esc`).
- Privacy display mode for selected amounts.
- Monthly insight cards: net cash flow, highest expense category, average daily spending and budget utilization.
- Local data integrity review.
- More defensive local data normalization and JSON restore validation.
- CSV export includes the destination account for transfers and guards text cells against spreadsheet formula injection.
- Basic cross-tab storage synchronization.
- Improved print, focus and reduced-motion styles.

## Validation performed

- JavaScript syntax check: passed for both script blocks.
- HTML structure check: passed.
- CSS parse: passed with no parser errors.
- Embedded image validation: passed.
- External asset reference check: no external JS/image/CSS dependency found.
- Data normalization unit checks: passed.
- ZIP integrity test: performed during packaging.

A full end-to-end browser interaction test remains outstanding.
