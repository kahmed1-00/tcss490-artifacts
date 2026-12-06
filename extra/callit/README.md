# CallIt: a play-money prediction market

A prediction market you can play in the browser. You trade YES and NO shares on questions like "Will the Seahawks make the playoffs?", and the price shows the crowd's odds. **Play money only. Credits have no cash value.**

**Live:** https://kahmed1-00.github.io/tcss490-artifacts/extra/callit/

## Features
- **Real market-maker pricing:** prices come from an LMSR (Logarithmic Market Scoring Rule) automated market maker, the same idea many real prediction markets started with. Buying YES pushes the YES price up, and prices always add up to $1.
- **Buy and sell:** you see your share count, average price, potential payout, and the price after your trade before you confirm.
- **Bot traders:** six bots trade every few seconds toward a hidden "true" probability, so prices move on their own.
- **Price history chart** and a live activity feed for each market
- **Create your own markets** with a starting probability
- **Resolve markets:** winning shares pay $1, losing shares pay $0
- **Portfolio:** positions, cost basis, current value and P&L
- **Leaderboard** against the bots
- Everything is saved in your browser (localStorage)

## How the pricing works
LMSR keeps a share count for each side, `qy` and `qn`, and a liquidity value `b`:

- cost(qy, qn) = b · ln(e^(qy/b) + e^(qn/b))
- price of YES = e^(qy/b) / (e^(qy/b) + e^(qn/b))

Buying costs the difference in that cost function before and after the trade. A bigger `b` means prices move less per dollar. I use b = 400, so $100 moves a 65% market to about 73%.

## Run it
Open `index.html`. It's one file with no dependencies.

## Built with
HTML, CSS, vanilla JavaScript, and a hand-drawn canvas chart. I built it with Claude as an extra artifact for TCSS 490 at UW Tacoma (Autumn 2026).
