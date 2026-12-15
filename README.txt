FINMATE — YOUR FRIENDLY FINANCE MATE

Files
- index.html: app structure
- style.css: responsive pastel UI
- script.js: app logic and local data handling
- finmate-logo.png: FinMate logo

How to run
1. Extract this ZIP.
2. Open the Finmate_Refresh_v3 folder in Visual Studio Code.
3. Open index.html with Live Server (recommended) or a local web server.
4. New users complete the onboarding once and choose a Base Currency.

Features
- Dashboard, transactions, custom categories, multiple wallets, savings goals, reports and CSV export.
- Multi-currency wallets; each wallet can use its own currency.
- Base Currency selected during first-time onboarding and changeable in My Profile settings.
- Currency Center with daily reference-rate refresh, manual refresh, conversion calculator, recent rate history and scenario-based estimated rates.
- Exchange rates retrieved from the public Frankfurter API (https://frankfurter.dev/). No API key is required. Rates are reference rates and may differ from bank/card exchange rates.
- Cached exchange rates are saved locally for offline fallback.
- Transaction records store their currency and an exchange-rate snapshot when a rate is available.
- JSON backup and restore for profile, wallets, transactions, categories, goals, budget and cached rates.
- Existing data is stored in browser Local Storage on the current device. Backup files should be kept privately.

Important notes
- Daily refresh is attempted when the app is opened if the saved rate date is not today; users can also refresh manually.
- Frankfurter publishes reference rates once or a few times per day depending on source. This is not a live trading feed.
- The app is a front-end learning project. Local Storage does not sync data between devices or provide cloud backup.
- Cross-currency wallet transfers require an available cached exchange rate.
