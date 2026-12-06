# Log

## Plan
Rebuild my Java Finance Tracker as a web app I can actually use on my phone and laptop. It needs to track income and expenses, show where my money goes each month, and warn me when I'm close to a budget. It should be one HTML file on GitHub Pages, so there's no server and data stays in my browser.

## Changes
- **Dec 6, 2026:** Built the first version with Claude. It has the add-transaction form, the monthly summary, the spending donut chart, per-category budgets, search and filter, CSV export and import, and demo data.
- **Dec 6, 2026:** Tested it in a headless browser. Found a bug where "Amazon - headphones" was categorized as Bills because it matched "phone". Fixed the keyword rules so they match whole words, and moved Shopping before Bills. Re-tested 12 sample descriptions and all were correct.
- **Dec 6, 2026:** Restyled it as a paper ledger: ruled lines, a red margin, serif headings, typewriter numbers, and muted ink colors for the chart. Re-ran the tests with no errors.
