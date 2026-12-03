# Exchange Bot Arena

A stock-exchange simulator in your browser. Design a trading bot, set it loose against 10 rival bots in a live market with a real order book, and test whether your strategy has a real edge or just got lucky.

### ▶ [Play it here](https://geodcksn.github.io/exchange-bot-arena/)

Runs in any browser, on laptop or phone. Nothing to install.

## What's inside

- **A working exchange.**
  - A limit order book with price–time priority matching.
  - Bid–ask spreads, and exchange fees (taker fee, maker rebate).
- **10 rival bots,** each modelled on a real type of market participant:
  - a market maker;
  - an informed hedge fund (the only one that knows the stock's true value);
  - a high-frequency penny jumper;
  - a pension fund working large orders;
  - a news trader;
  - a trend follower;
  - a mean-reversion trader;
  - a stop-loss crowd;
  - a spoofer;
  - retail noise traders.
- **Your bot.**
  - 14 strategies in four families: market making, trend and order flow, mean reversion, long-term.
  - Each strategy has sliders, and can be combined with risk rules (stop-loss, take-profit, kill switch, volatility filter).
  - No coding needed; coders can edit the generated JavaScript.
- **Live advice.** It reads the market's state (volatility, trend, spread, order-book imbalance, order flow) and suggests which kind of strategy usually suits it.
- **Backtest lab.**
  - Tests your bot on 10–40 fresh markets and reports average profit, hit rate, worst market, drawdown and a t-statistic ("skill score").
  - Ranks every strategy on identical markets.
  - Optimises a setting, then re-tests the winner on unseen markets to expose overfitting.
- **Market events:** good news, bad news, panic selling, random headlines and a volatility control.

## What it teaches

- **Information is the edge.** A plain market maker gets picked off by informed traders. One that tilts its quotes toward order pressure earns small, steady profits.
- **Order flow predicts short-term prices.** An order-flow follower with a short look-back won in every test market. A slow one lost badly, because speed is the edge.
- **Overfitting is real.** Tuning settings until they look great often fails on new markets, which is why the lab always re-tests on unseen markets.

These are real market-microstructure effects. In real markets, the same edges last milliseconds and go to the fastest, lowest-cost firms.

## Built with

Plain HTML, CSS and JavaScript in a single file, with no libraries. Built with Claude (Anthropic's AI) as a coding partner.
