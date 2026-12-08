# Decisions log

The human decisions we took during the project: what we chose, why, and what we discarded. One row per decision, newest at the bottom.

| Date | Who | Decision | Why | What we discarded |
|---|---|---|---|---|
| 2026-12-08 | Daniel Mezei | News search through OpenRouter can't be backtested fairly. The live bot keeps Perplexity for now. | Asked Perplexity sonar through OpenRouter about the November 2026 Senate result, with the filter set to sources before 9 October 2026. It answered with the result anyway, citing a source from 6 November. A backtest with leaked news would make the news version look better than it is. | Backtesting the news version with Perplexity through OpenRouter |