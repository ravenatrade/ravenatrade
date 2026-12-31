# Building RAVENA

**[Ali Shojae Zadeh](https://github.com/alishojay) · Founder and developer**  
[Product](https://ravena.trade) · [Public code examples](https://github.com/ravenatrade/ravena-examples)

## Running Python in a browser

A first-time visitor may need to download the Python runtime before a script can run. The original timeout counted that download against execution time. On a slow connection, even a short script could time out before it started.

I separated runtime preparation from script execution, added browser caching and exposed progress, cancellation and retry controls. The same distinction applies to strategy tests.

**How to check it** — Run the same short script in a fresh browser profile and again after the runtime is cached. Compare setup time and execution time separately.

## Showing when market data is actually flowing

A WebSocket can connect successfully while the selected channel delivers no trades. In WebSocket Studio, I changed the receiving indicator to depend on incoming data. In the validator, I separated structural checks from freshness checks.

**How to check it** — Compare a recent valid record with an older record of the same shape. Both can pass the format check while only one meets the freshness requirement.

## Preserving a research question across screens

A comparison of RSI and MACD on ETH at four-hour intervals needs four inputs. Losing the market or interval in navigation changes the experiment.

[Open the ETH comparison](https://ravena.trade/try?compare=rsi,macd&coin=ETH&tf=4h&run=1)

**How to check it** — Check the selected market and interval before interpreting the results. For a historical comparison, record the exact data window and costs as well. A link that reruns on current data can produce different results later.
