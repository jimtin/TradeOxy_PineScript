# Episode 2 — Make your TradingView chart (more) useful

[Open the complete Pine Script v6 indicator](./add-visuals-to-your-tradingview-indicator.pine) · [Read the Medium tutorial by AppnologyJames](https://appnologyjames.medium.com/make-your-tradingview-chart-more-useful-visuals-with-pine-script-226b5da3b0c1)

The two moving averages from [Episode 1](../Ep1:First_Indicator/my-first-sma-indicator.pine) now have crossover markers. Look for a candle where the orange line crosses the blue line. Once that candle closes, the direction of the cross determines which arrow appears.

| Marker | What happened | Where it appears |
| --- | --- | --- |
| Green ⬆ | SMA 1 crossed above SMA 2 | Below the candle low and both averages |
| Red ⬇ | SMA 1 crossed below SMA 2 | Above the candle high and both averages |

## Try it on your chart

1. Open the [indicator file](./add-visuals-to-your-tradingview-indicator.pine) and copy the entire script.
2. In TradingView’s Pine Editor, create a new indicator, replace the starter code and select **Add to chart**. Hide the Episode 1 indicator if it’s still on the chart.
3. Open **Settings → Inputs** and try the controls below.

| Setting | Default | What to try |
| --- | --- | --- |
| SMA 1 (Orange) | 9 bars | Change to 5 to see how the orange line responds to recent closes. |
| SMA 2 (Blue) | 25 bars | Change to 50 to give the blue line a longer history. |
| Show Crossovers | On | Turn it off to hide both arrows and keep the two lines. |
| Arrow Spacing | 0.5 | Change to 1.0 to double the distance between each marker and its reference point. |

## How the spacing works

The script finds the lowest of the candle low and the two SMAs for an up arrow, or the highest of the candle high and the two SMAs for a down arrow. It then moves the marker outward by **14-bar Average True Range (ATR) × Arrow Spacing**.

For example, if ATR is 2.00 and the lowest of the three prices is 100.00, the default spacing puts the up arrow at 99.00. The gap is measured in price units, so its size on screen changes as you zoom. While ATR is unavailable, the script uses the candle’s high minus its low.

## Code snippets in article order

1. [Detect confirmed SMA crossovers](https://gist.github.com/jimtin/5b8fc288662055d25da59b7217365100)
2. [Calculate arrow spacing and position with ATR](https://gist.github.com/jimtin/5ac906e66a01b8ca410dcb4a3c652628)
3. [Draw the arrows with `plotchar()`](https://gist.github.com/jimtin/8aac32048902cf514ccaa9dd06e9def0)

© james16684
