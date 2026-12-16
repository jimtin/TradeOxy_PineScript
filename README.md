# How to Build Your Own TradingView Indicators in PineScript

## Episode 1 — Build your first TradingView indicator

[Read the tutorial on Medium by AppnologyJames](https://appnologyjames.medium.com/build-your-first-tradingview-indicator-pinescript-for-beginners-b40137a908db) · [Open the complete Pine Script v6 indicator](./Ep1:First_Indicator/my-first-sma-indicator.pine)

The indicator draws two simple moving averages of closing prices on the price chart. The orange line starts at 9 bars and the blue line at 25. You can adjust each length independently from 1 to 500 bars in **Settings → Inputs**.

To follow along, create a new indicator in TradingView’s Pine Editor, replace the starter code with the complete script, save it, and select **Add to chart**.

### Code snippets in article order

1. [Declare the Pine version and indicator](https://gist.github.com/jimtin/836eb317e4a8dfd79f45f9d872f50280)
2. [Define the two adjustable lengths](https://gist.github.com/jimtin/47c6bc199361b9e38b71112b6ebf8309)
3. [Calculate both moving averages](https://gist.github.com/jimtin/0139a55ea5aa227701207b8fbcfff831)
4. [Plot the orange and blue lines](https://gist.github.com/jimtin/8524f984edf82f4e25ac0782f873c770)

## Episode 2 — Make your TradingView chart (more) useful

[Read the tutorial on Medium by AppnologyJames](https://appnologyjames.medium.com/make-your-tradingview-chart-more-useful-visuals-with-pine-script-226b5da3b0c1) · [Open the complete Pine Script v6 indicator](./Ep2_Add_Visuals/add-visuals-to-your-tradingview-indicator.pine) · [Episode 2 guide and Gists](./Ep2_Add_Visuals/README.md)

Building on the Episode 1 indicator, this episode adds arrows that mark confirmed SMA crosses. A green up arrow appears when the orange SMA crosses above the blue one, and a red down arrow when it crosses below. Each signal waits for the candle to close before it shows.

The 14-bar Average True Range (ATR) sets the gap between each arrow and the outermost edge of the candle or moving averages. Zooming changes the visible gap. You can adjust the markers in **Settings → Inputs**.

- **Arrow Spacing** (default 0.5, minimum 0.1): multiplies the ATR to set how far each arrow sits from its candle.
- **Show Crossovers** (on by default): switches the arrows on or off.

### Further reading

- [`ta.crossover()`](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.crossover) and [`ta.crossunder()`](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.crossunder): detect the two kinds of cross
- [Bar states](https://www.tradingview.com/pine-script-docs/concepts/bar-states/) and [Repainting](https://www.tradingview.com/pine-script-docs/concepts/repainting/): why signals wait for the candle to close
- [`ta.atr()`](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.atr): the Average True Range used to space the arrows
- [Text and shapes](https://www.tradingview.com/pine-script-docs/visuals/text-and-shapes/) and [`plotchar()`](https://www.tradingview.com/pine-script-reference/v6/#fun_plotchar): how the arrows are drawn
- [`input.float()`](https://www.tradingview.com/pine-script-reference/v6/#fun_input.float) and [`input.bool()`](https://www.tradingview.com/pine-script-reference/v6/#fun_input.bool): the two new settings

© james16684
