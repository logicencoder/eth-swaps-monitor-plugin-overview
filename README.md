# Ethereum Chain Swap Monitor

![Ethereum Chain Swap Monitor on a desktop: header with pools, blocks checked, total swaps, current block, 24-hour volume, big-swap count and gas price, the live alert feed with an ARB to WETH swap opened, and the saved quote tables with the PAXG/WETH pool expanded](assets/ethereum-chain-swap-monitor-dashboard.png)

[Ethereum Chain Swap Monitor](https://logicencoder.com/ethereum-chain-swap-monitor/) shows swaps in 1,475 Ethereum liquidity pools seconds after they land in a block, for traders and on-chain analysts who want to follow buying and selling of a token, its biggest trades and its most active addresses. This WordPress plugin renders the page: a live alert feed with the full detail of every swap, saved buy and sell quote tables per pool, volume and buy/sell charts, top tokens, biggest swaps, the 20 most active addresses and a 3D Flow view of the routes in the feed. The swaps come from the Python scanner described in [eth-chain-swaps-monitor-overview](https://github.com/logicencoder/eth-chain-swaps-monitor-overview); the browser reads them straight from its live service, and WordPress only serves the page.

## Tech stack

| Layer | Technologies |
|---|---|
| Page | WordPress plugin in PHP: a shortcode renders the dashboard with its styles and scripts inline, and a short data summary written on the server |
| Interface | Plain JavaScript; Chart.js 4.4.1 for the volume, buy/sell and top-token charts; three.js, shipped with the plugin, for the Flow view |
| Live data | WebSocket push of every new swap and of statistics every 5 seconds; while the socket is down the page polls statistics and alerts every 8 seconds and quote tables every 20 seconds; charts reload every 60 seconds; a hidden browser tab skips the polling |
| Data | Python scanner and live service with SQLite ([eth-chain-swaps-monitor-overview](https://github.com/logicencoder/eth-chain-swaps-monitor-overview)) |

## Header and data freshness

The header shows the number of watched pools, blocks checked, total swaps, the current block and its transaction count, the 24-hour dollar volume, the number of swaps of $5,000 or more in 24 hours and the current gas price. A line under it gives the time of the newest data from the scanner, its age in seconds and whether it arrived over the live WebSocket or by polling; when the newest data is more than 60 seconds old the line says so and its dot is no longer green.

## Live alerts

**Live alerts** lists the newest 60 swaps, newest first, each with its time, block, exchange and pool version, and a BUY or SELL badge. The newest swap opens on its own, a click opens another one, and one swap is open at a time. An open swap shows the two tokens, the token amount, the dollar value and the price, the trader address and the transaction hash linked to Etherscan, the pool's total liquidity, its two tokens and contract, the swap's share of the pool, the transaction type, gas used, gas price, network fee, priority fee, LP fee and the position of the transaction in its block.

The search box matches a transaction hash, an address or a token symbol, the filter shows all swaps, only buys or only sells, and the count in the title says how many of the matching swaps held by the page are shown. **Export CSV** downloads the filtered list with time, side, symbol, amount, dollar value, price, address, transaction hash, block and exchange. **Freeze** stops the list from redrawing while you read; new swaps are still collected and appear when you turn Freeze off.

## Saved quote tables

**Saved quote tables** holds the latest quote table of every pool that has one, with the number of coins and pools covered. Each row names the pair, the pool address, the exchange and version and the pool's liquidity in dollars; opening it shows the liquidity breakdown (dollar value and token balance of each side, total and ratio) and what buying and selling the token for $100 up to $1,000 would return, with the price and slippage of every amount. The list sorts by latest or oldest update, by coin name in either direction or by highest or smallest liquidity, and it has its own Freeze switch.

## Volume, buy and sell, top tokens and biggest swaps

![Volume chart of buy and sell dollar volume per hour over the last 24 hours with buy, sell and net totals, a buy versus sell donut, a top-ten token bar chart, the biggest swaps of the last 24 hours with side, token, dollar value, address and time, and the start of the top addresses table](assets/ethereum-chain-swap-monitor-charts-addresses.png)

**Volume** stacks buy and sell dollar volume per hour or per day over the last 24 hours, 3 days, 7 days or 30 days, in the browser's time zone, and sums up the period's buys, sells and net flow under the chart. **Buy vs Sell** splits the dollar volume of a period into buys and sells as a donut with both shares and amounts. **Top tokens** ranks the 10, 20 or 50 tokens with the most dollar volume, and **Biggest swaps** lists the 10 largest swaps with side, token, dollar value, address linked to Etherscan and time. These three panels share one period selector.

## Top addresses

**Top addresses** ranks the 20 addresses with the most swaps, with buys, sells, total swaps, the side and time of the last swap, and every address linked to Etherscan. The search box narrows the table to the addresses that contain the typed text.

## Panels

Every panel folds away with a click on its title, and the six panels above the address table can be dragged into another order, which the browser remembers together with the chosen periods, the volume grouping and the top-token count.

## Flow view

![Flow view with the monitored pool routes drawn in 3D as pairs of token nodes, a summary of displayed alerts, their known dollar subtotal, unpriced alerts and routes represented, a list of routes with buy and sell counts and pool links, above the live alert feed and quote tables in full width](assets/ethereum-chain-swap-monitor-flow-view.png)

The **Layout** switch in the header changes between the original panels and **Flow**, which adds a 3D view of up to 12 routes from the swaps currently shown in the feed. Each route joins its quote token and its token, and moving dots show the share of buys and sells on it. The view turns with a drag, pans with Shift or the **Pan** button, zooms with the wheel or the + and − buttons, resets, and opens full screen. Beside it, tiles give the number of displayed alerts, their known dollar subtotal, the swaps without a dollar value and how many routes are drawn, followed by every route with its buy and sell counts, subtotal and a link to the pool on Etherscan. The view follows the feed's search, filter and Freeze, and the browser remembers the chosen layout.

---

Private code: [eth-swaps-monitor-plugin](https://github.com/logicencoder/eth-swaps-monitor-plugin)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
