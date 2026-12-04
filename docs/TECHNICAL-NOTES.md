# Technical notes

- The application is a static, single-page web app built with HTML, CSS and vanilla JavaScript.
- User data is stored in browser LocalStorage under `infinity-finance-data-v1`.
- UI preferences are stored separately under `infinity-finance-prefs-v1`.
- Transfers are represented as one transaction with source and destination accounts; balance calculations debit one and credit the other.
- Recurring entries are definitions only until the user manually runs due entries from the Transactions page.
- Savings-goal contributions update the goal tracker only; they do not create account movements.
- Currency selection changes formatting only. It does not perform FX conversion.
- CSV export includes transaction fields; JSON backup includes app data and a timestamp.
- The Service Worker caches the static app shell. It does not make cloud data available offline.
