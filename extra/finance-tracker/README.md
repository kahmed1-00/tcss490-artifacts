# Finance Tracker

A personal budget tracker that runs in the browser. It's a web rebuild of the Finance Tracker I first wrote in Java.

**Live site:** https://kahmed1-00.github.io/tcss490-artifacts/extra/finance-tracker/

## Features
- Add income and expenses with a date, amount and category
- Auto-categorizes from the description (for example "Chipotle" goes to Food and "Shell" goes to Transport). You can still change the category yourself.
- Monthly summary: income, expenses, net, and savings rate
- Donut chart of spending by category
- Budget per category, with a progress bar that turns yellow at 80% and red when you go over
- Search and filter by category
- Month-by-month navigation
- CSV export and import
- Data is saved in your browser (localStorage), and there's no account or server

## Run it
Open `index.html` in any browser. It's one file with no build step and no dependencies.

## Built with
HTML, CSS and vanilla JavaScript (the chart is drawn on a canvas, no chart library). I built it with Claude as part of TCSS 490 at UW Tacoma (Autumn 2026). It's an extra artifact.
