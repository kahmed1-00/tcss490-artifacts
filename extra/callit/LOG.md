# Log

## Plan
Build a play-money prediction market inspired by how real ones work, but with no real money, no accounts, and an original name and design. It needs real market-maker math (LMSR), trading in both directions, a price chart, user-created markets, resolution and payouts, a portfolio, and bot traders so the markets feel alive with one player.

## Changes
- **Dec 6, 2026:** Built the first version with Claude. It has the LMSR pricing, buy and sell, 8 starting markets, bot traders, the chart, activity feed, create, resolve, portfolio, leaderboard, and localStorage saving.
- **Dec 6, 2026:** Tested it in a headless browser: buy, sell all, overspending (blocked), resolve with payout, create a market, portfolio, leaderboard, and reload. No console errors.
- **Dec 6, 2026:** Fixed three problems the tests found:
  - Liquidity was too low (b = 120), so a $100 trade moved a market from 53% to 80%. Raised it to b = 400, and now $100 moves 65% to 73%.
  - "Sell All" rounded down and left 0.01 of a share behind. It now sells the exact amount.
  - The P&L showed "-$0.00" from floating-point rounding. Fixed the money formatting.
- **Dec 6, 2026:** Restyled it away from the generic dark dashboard look into a printed odds sheet: cream paper, serif headlines, ink rules, typewriter numbers, and an ink-black price chart. Re-ran all the tests with no errors.
