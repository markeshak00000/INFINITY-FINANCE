# INFINITY FINANCE

**Personal Finance & Smart Budget Management**  
Developed by ENG. Mark Eshak · INFINITY MEN2

## Overview

INFINITY FINANCE is a personal workspace for recording income, expenses and transfers, monitoring account balances, planning category budgets and tracking savings goals. It supports Arabic and English and adapts to phones, tablets and desktop screens.

## Run locally

1. Open `index.html` in a modern browser to explore the app.
2. For installability and offline app-shell caching, publish the folder over HTTPS (for example, GitHub Pages).
3. After the first visit, a supported browser may offer an install-to-home-screen option.

## Current features

- Financial dashboard with balances and monthly income/expenses.
- Cash, bank, e-wallet and savings accounts.
- Income, expense and account-to-account transfer entries.
- Balance validation for expenses and outgoing transfers.
- Searchable transaction history with type, account and date filters.
- Monthly category budgets and spending indicators.
- Savings goals with manually updated progress.
- Weekly, monthly and yearly recurring entries, run manually after review.
- Cash-flow and expense-category reports with custom date ranges.
- CSV export and JSON backup/restore.
- Custom categories, language, theme and display-currency settings.
- Installable PWA shell with basic static-file caching.

## Data and limitations

Data is stored in LocalStorage in the current browser on the current device. There is no backend, user authentication, cross-device sync or direct bank connection. Clearing browser data may remove the records; download backups regularly.

Initial records are sample data. Savings-goal contributions are manually tracked and do not move money between accounts. The app does not make real payments or bank transfers and does not provide financial or investment advice.

Offline support depends on browser Service Worker support and requires HTTPS or localhost. It caches the application shell after the first visit; it is not a cloud application.

## Project files

- `index.html` — app UI and application logic.
- `manifest.webmanifest` — install metadata.
- `sw.js` — static app-shell cache.
- `assets/` — application icons.
- `docs/` — release notes, QA checklist, deployment and portfolio details.

## GitHub Pages deployment

1. Create a new repository, e.g. `INFINITY-FINANCE`.
2. Upload the contents of this directory to the repository root, preserving `assets/`, `manifest.webmanifest` and `sw.js`.
3. In Settings → Pages, select deployment from the main branch and root folder `/`.
4. Open the Pages URL shown by GitHub after deployment completes.
5. Test the site on desktop and mobile, including backup/restore and installability.
