# AlphaOS restart: research charter

Mission: identify, evaluate and monitor buy/sell opportunities in SPY and QQQ across shares, long options and defined-risk spreads. Manual execution only. No additional paid services without approval.

## Horizons
- Intraday: minutes to hours, default flat by session end; 1/5/15 minute bars; initial options research 0–1 DTE.
- Weekly swing: 2–10 sessions; hourly, four-hour and daily bars; initial options research 7–21 DTE.
- Position: weeks to months; daily and weekly bars; initial options research 30–90+ DTE.
Holding period and option expiry are independent. These are proposed research defaults, not validated strategies. Overnight risk must be explicit for swing/position trades.

## Research first
1. Inventory existing authorized historical and current underlying data, coverage, timestamps, adjustments, costs and candle finality. Do not assume entitlement or availability.
2. Establish simple baselines per horizon: trend continuation, breakout and range/reversion. Classify UP/DOWN/CHOP/UNKNOWN independently for each horizon. Avoid lookahead and overfitting; use chronological out-of-sample evaluation, realistic execution and costs, sample counts, expectancy, drawdown and uncertainty. Compare against appropriate passive/no-trade baselines.
3. Return a common evidence-backed setup: horizon, direction, status, entry trigger, invalidation, target, timestamp, risk and historical evidence. Separate long exits from bearish entries. Position-specific exits require position context.
4. Map validated underlying setups to shares, long options and spreads only with instrument-specific pricing, liquidity, expiration, capital and risk evidence. Test option P&L independently using actual historical quotes and costs; no synthetic claims of verified returns.
5. Build a minimal single-screen horizon selector and conversational assistant only after research/data contracts work. No forced signals or invented confidence percentages. Missing/stale data means UNKNOWN/WAIT.

## Release boundary
Preserve legacy archive and main. Existing reset branch is a planning branch, not yet a clean implementation. Start isolated minimal implementation after data audit; selectively reuse verified code. No merge, production deployment, migrations, paid data or automated execution without approval. Validate all three horizons separately; an unvalidated horizon remains explicitly research-only.
