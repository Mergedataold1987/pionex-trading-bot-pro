<h1 align="center">Pionex Trading Bot Pro - Automated Crypto Trading Bot on Windows 10/11</h1>

<p align="center"><i>Pionex Trading Bot Pro is a desktop application that configures and monitors automated crypto trading strategies on the Pionex exchange. It gives retail traders a Windows interface for grid bots, DCA bots, backtesting, and portfolio rebalancing without needing to build scripts or watch charts all day.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-1f6feb?style=flat&labelColor=555" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Pionex Trading Bot Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://mergedataold1987.github.io/pionex-trading-bot-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Pionex Trading Bot Pro

Pionex Trading Bot Pro is a Windows desktop client for setting up and supervising the automated trading bots that run on the Pionex exchange. It is published by Pionex and differs from manual charting platforms in that the strategies execute exchange-side, so trades keep filling even when the desktop app is closed or the PC is asleep. Unlike generic bot frameworks that require API keys and custom code, it exposes the exchange's built-in grid and DCA engines through a graphical interface.

The program was built for retail crypto traders who want a repeatable process rather than discretionary clicking. On Windows it stores your bot configurations, backtest results, and trade history in local profile files, and it works alongside a browser session or mobile app signed into the same Pionex account. You can keep it open on a second monitor while you use other tools, since the actual order placement happens on Pionex's servers rather than on your machine.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB |
| Network | Stable broadband connection | Wired or low-latency broadband |
| Storage | 500 MB free space | 2 GB free space for logs and backtest data |
| Account | Verified Pionex account with API access enabled | Pionex account with two-factor authentication turned on |

## What It Does

* Connects to your Pionex account through an API key and keeps the session alive while the app is open.
* Creates grid bots by letting you pick a price range, a number of grid lines, and an investment amount, then previews the resulting order ladder before launch.
* Configures DCA bots with safety orders, price deviation steps, and take-profit targets so that a position averages down automatically during a drop.
* Runs historical backtests against past price candles and reports fill counts, drawdown, and total return for the chosen parameters.
* Rebalances a portfolio by calculating the drift from your target allocations and placing the buy and sell orders needed to correct it.
* Displays live bot status, filled orders, and unrealized profit in a single dashboard with per-bot detail panels.
* Exports trade logs and backtest summaries to CSV so you can review performance in a spreadsheet.

## Why It's Useful

Grid trading by hand is tedious in a way that is easy to underestimate. Placing thirty limit orders across a price range, then replacing each one as it fills, is a job that eats an entire afternoon and rewards a single mistake with a missed fill. A grid bot does that bookkeeping for you, and this program is where you set the range and line count once and let it run.

The backtesting side matters for a different reason. Most people who lose money on a bot lose it because they picked a grid range that looked reasonable on a green weekly candle but fell straight through during a retest. Running the same parameters against six months of history takes a couple of minutes here and shows you the drawdown before real money is involved.

Portfolio rebalancing is the quiet one. If you hold five coins and one of them triples, your allocation drifts far from what you intended, and rebalancing by hand means doing a dozen small calculations and orders. The rebalance screen shows the drift in percentages and generates the trades, which turns a twenty-minute chore into a two-minute check.

## Getting Started

1. Download the installer from the release page, run it, and accept the default install location on your system drive.
2. Open Pionex Trading Bot Pro and sign in with your Pionex credentials, or paste an API key created in your exchange account settings under API Management.
3. Go to Settings > General and confirm that Two-Factor Confirmation is enabled and that your preferred quote currency is set to USDT.
4. Open Bots > New Grid Bot, choose a trading pair such as BTC/USDT, and enter a lower price, an upper price, and an investment amount.
5. Press Backtest to run the parameters against the last 90 days, adjust the range if the drawdown looks uncomfortable, then press Create Bot to launch it on the exchange.
6. Return to the Dashboard tab and confirm the bot shows a green Running status with the expected number of open orders.

## Common Tasks

**Launch a range-bound grid bot.** Open Bots > New Grid Bot, select the pair, drag the range sliders to set your lower and upper bounds, and choose how many grid lines to place. The order preview updates as you change values, so you can see the spacing before committing.

**Add safety orders to a DCA bot.** Open Bots > New DCA Bot and set the safety order count, the price deviation percentage between orders, and the volume scale. The panel shows the total capital required if every safety order fills, which is the number to check before starting.

**Check whether a strategy would have survived last month.** Open Backtest, pick the pair and date range, load a saved bot configuration, and press Run. The results tab reports maximum drawdown and win rate alongside total return.

**Bring a drifted portfolio back to target.** Open Portfolio > Rebalance, enter the target percentage for each coin, and press Calculate. The app lists the buy and sell orders needed and places them once you confirm.

## FAQ

### Does the bot keep trading if I close the app or shut down my PC?
Yes. The grid and DCA strategies run on Pionex's exchange servers, so orders continue to fill after you close the desktop client. The app is a control panel for creating and monitoring bots, not the execution engine itself.

### Can I run multiple bots on the same trading pair at once?
Yes, and it is a common setup. Each bot has its own investment amount and price range, so you can run a tight range and a wide range on the same pair. Just watch the combined capital committed, which the dashboard totals at the top.

### What happens to a grid bot if the price leaves my chosen range?
The bot stops placing new orders on the side that has been exited and holds the position until price returns to the range. It does not close automatically. You can stop the bot manually, which cancels remaining orders and market-sells the held position at the current price.

### Are my API keys stored on my computer?
The app saves your API key locally in an encrypted profile file so you do not re-enter it each launch. Create the key with trading enabled but withdrawals disabled, which limits the damage if the file is ever exposed, and restrict the key to your own IP address in the Pionex settings.

## Notes

Pionex Trading Bot Pro is a product of Pionex. Windows is a trademark of Microsoft Corporation. Trading cryptocurrency carries risk of loss, and past backtest performance does not indicate future results. Refer to the official Pionex documentation for current account and API policies.