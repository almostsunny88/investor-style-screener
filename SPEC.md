# Investor Style Screener: SPEC

## 1. Purpose
A Streamlit web app that scores stocks using **rule-based models inspired by the publicly discussed investment philosophies** of 20 well-known investors. Users pick one or several investors, optionally adjust weights, enter one or more tickers, and see a score with a transparent rule-by-rule explanation.

This is an educational project. It does **not** predict prices, and it does **not** claim to reproduce what any real person would do or recommend.

### Mandatory disclaimer (visible at the top of the page and in the README)
"For learning and research only. Not investment advice. The rules are simplified interpretations of publicly discussed investing ideas. They are not the views of the people they are named after, and no endorsement is implied."

## 2. Scope
**v1 (build this first)**
- Fetch fundamentals for a ticker with yfinance.
- 20 investor profiles (section 5), all defined as configuration, not code.
- Score each stock 0-100 per investor, plus a weighted composite when several are selected.
- Per-rule table: metric, actual value, threshold, pass / fail / N/A.
- Several tickers (comma separated), ranked by composite score.

**v2 (only if time allows)**
- "Top N by score" list, equal weighted, labelled as an illustration of the ranking, not a recommendation.
- A similarity view showing which investor profiles score stocks alike (many of them will).
- Price-based backtest, only with its limitation documented: free data gives *current* fundamentals, so a fundamentals-based backtest has look-ahead bias.

**Out of scope**
- Price prediction, real-time data, trading, accounts.
- Any quote or statement attributed to a real person. Explanations are template-generated from the numbers only.

**Considered and deliberately excluded**
- Macro and quantitative investors such as George Soros, Ray Dalio and Jim Simons. Their approaches depend on macro views, reflexivity or proprietary models, not on company fundamentals, so a fundamentals screen would misrepresent them. This is a design decision to explain in the README.
- Elon Musk is an entrepreneur, not an investor with a published investment framework.

## 3. Data
- Source: yfinance (`Ticker.info`). Before writing rules, print the available keys for 2-3 tickers and confirm exact field names. Do not assume them.
- Base fields: `returnOnEquity`, `returnOnAssets`, `debtToEquity`, `profitMargins`, `grossMargins`, `operatingMargins`, `freeCashflow`, `marketCap`, `trailingPE`, `priceToBook`, `priceToSalesTrailing12Months`, `enterpriseToEbitda`, `currentRatio`, `trailingEps`, `dividendYield`, `payoutRatio`, `earningsGrowth`, `revenueGrowth`, `currentPrice`, `fiftyTwoWeekHigh`, `52WeekChange`, and a PEG ratio (field name may vary).
- Derived metrics (computed in one place): `earnings_yield = 1 / trailingPE`, `fcf_yield = freeCashflow / marketCap`, `pct_below_52w_high = 1 - currentPrice / fiftyTwoWeekHigh`.
- **Units check:** some fields are ratios (0.15) and some are percentages (150). Check every field against the Yahoo Finance page for the same ticker, normalise to one convention, and note it in a comment.
- **Missing data:** a rule with missing data is N/A and excluded from that investor's score. If fewer than 60% of an investor's rules have data, show "insufficient data".
- Cache fetched data (`st.cache_data`, 1 hour TTL). Catch network errors and show a friendly message.

## 4. Configuration design (this is what makes 20 investors manageable)
- One file, `profiles.py`, holds all investors as plain data. Each profile has: `name`, `archetype`, `fit` (High / Medium / Low), `summary` (one neutral sentence, no quotes), `source_to_read`, and `rules`.
- Each rule is a tuple: `(metric, operator, threshold)`, e.g. `("roe", ">=", 0.15)`, plus an optional `("earnings_growth", "between", (0.10, 0.50))`.
- One generic function scores any profile. No investor-specific code.
- Adding an investor = adding one entry to `profiles.py`.
- `fit` says how well company fundamentals can represent that investor's approach. Show it in the UI, so users see the model's limits.

## 5. The 20 profiles
Percentages are written as ratios in code. Thresholds are **starting points chosen for simplicity**, to be reviewed by the project author against each investor's public material (last column). The README must say so.

| # | Investor | Archetype | Rules | Fit | Read |
|---|---|---|---|---|---|
| 1 | Warren Buffett | Quality at a fair price | ROE >= 15%; D/E <= 0.5; profit margin >= 15%; FCF > 0; P/E <= 25 | High | Berkshire shareholder letters |
| 2 | Charlie Munger | Great business, fair price | ROE >= 18%; gross margin >= 40%; D/E <= 0.4; FCF > 0; P/E <= 30 | Medium | Berkshire / Daily Journal talks |
| 3 | Benjamin Graham | Deep value | P/E <= 15; P/B <= 1.5; current ratio >= 2; EPS > 0; pays dividend | High | The Intelligent Investor |
| 4 | Seth Klarman | Margin of safety | P/B <= 1.0; D/E <= 0.5; FCF > 0; EV/EBITDA <= 8; current ratio >= 1.5 | Medium | Margin of Safety |
| 5 | Walter Schloss | Cheap, no debt | P/B <= 1.0; D/E <= 0.3; P/E <= 15; EPS > 0 | High | Buffett's "Superinvestors of Graham-and-Doddsville" |
| 6 | Joel Greenblatt | Earnings yield + returns | Earnings yield >= 8%; ROE >= 20% (proxy for return on capital); EV/EBITDA <= 12; EPS > 0 | Medium | The Little Book That Beats the Market |
| 7 | Mohnish Pabrai | Low risk, high uncertainty | D/E <= 0.5; FCF > 0; P/E <= 15; ROE >= 12%; >= 20% below 52-week high | Medium | The Dhandho Investor |
| 8 | Michael Burry | Cash-flow value | EV/EBITDA <= 8; FCF yield >= 8%; D/E <= 0.5; EPS > 0 | Medium | Public interviews |
| 9 | John Neff | Low P/E + yield + growth | P/E <= 15; dividend yield >= 2%; earnings growth >= 7%; EPS > 0 | High | John Neff on Investing |
| 10 | David Dreman | Contrarian value | P/E <= 15; P/B <= 2; dividend yield >= 2%; ROE >= 12%; current ratio >= 2 | Medium | Contrarian Investment Strategies |
| 11 | John Templeton | Bargain hunting | P/E <= 12; P/B <= 1.5; >= 25% below 52-week high; EPS > 0 | Medium | Templeton's published investing rules |
| 12 | Peter Lynch | Growth at a reasonable price | PEG <= 1; earnings growth 10-50%; D/E <= 0.8; revenue growth >= 10% | High | One Up on Wall Street |
| 13 | Jim Slater | Growth + relative strength | PEG <= 0.75; earnings growth >= 15%; 52-week change > 0; D/E <= 0.5 | High | The Zulu Principle |
| 14 | Philip Fisher | Quality growth | Revenue growth >= 15%; gross margin >= 40%; profit margin >= 10%; D/E <= 0.5 | Medium | Common Stocks and Uncommon Profits |
| 15 | Terry Smith | Quality compounder | ROE >= 20%; gross margin >= 50%; operating margin >= 20%; FCF yield >= 3%; D/E <= 0.8 | Medium | Fundsmith investor letters |
| 16 | Nick Train | Enduring brands | ROE >= 15%; gross margin >= 40%; pays dividend; FCF > 0; D/E <= 1.0 | Medium | Lindsell Train letters |
| 17 | Bill Ackman | Simple, predictable, cash generative | FCF yield >= 4%; ROE >= 15%; operating margin >= 15%; D/E <= 1.0; EPS > 0 | Medium | Pershing Square letters |
| 18 | William O'Neil | CAN SLIM style | Earnings growth >= 25%; revenue growth >= 25%; <= 15% below 52-week high; ROE >= 17% | Medium | How to Make Money in Stocks |
| 19 | Cathie Wood | Disruptive innovation | Revenue growth >= 25%; gross margin >= 50%; P/S <= 20 | Low | ARK public research |
| 20 | Jeremy Siegel | Dividends + valuation | Dividend yield >= 2%; payout ratio <= 70%; P/E <= 20; EPS > 0; earnings growth > 0 | Medium | Stocks for the Long Run |

Notes for the README:
- Many profiles overlap. That is expected, and it is itself a finding worth showing.
- Qualitative parts of these approaches (management quality, moats, narratives, price patterns, institutional ownership) are not captured by fundamentals. That is why each profile has a `fit` rating.

## 6. Scoring and blending
- Each rule gives 1 point if passed. Investor score = passed / available rules x 100.
- The user can blend up to **5** investors at once (more makes weights meaningless). Default: equal weights; optional sliders, normalised to 100%.
- Composite = weighted average of selected scores, ignoring "insufficient data" investors and re-normalising weights.

## 7. Interface
- Top: title and disclaimer.
- Sidebar: investor search box, filter by archetype, checkboxes (max 5), weight sliders. Show each investor's `fit` rating.
- Main: ticker input; ranking table (ticker, composite, one column per selected investor); per-ticker expander with the per-rule table and one template sentence per rule (e.g. "ROE is 22.1%, above the 15% threshold, so this rule passes.").

## 8. Engineering rules for the agent
- Work in small steps. Finish one, tell me how to run and check it, then wait.
- Keep scoring logic in pure functions (a dict of numbers in, results out), with no network calls, so it can be unit tested.
- Write unit tests for the scoring function using fake data.
- Do not install new packages without asking me first.
- No API keys or secrets in code or in files tracked by Git.
- After each file you create, add a short plain-English explanation of it to `NOTES.md`.

## 9. How I will check the work
- Pick 3 tickers. Compare every number the app shows against Yahoo Finance by hand.
- Run the unit tests.
- Try a ticker with missing data and an invalid ticker. The app must not crash.
- For 5 investors of my choice, read the source in the last column and be able to explain each threshold.

## 10. Build order
1. Fetch data for AAPL, KO, TSLA and print raw fields, names and units.
2. `profiles.py` with 3 investors only (Buffett, Graham, Lynch), the generic scoring function and unit tests.
3. Streamlit interface for one investor and one ticker, with the per-rule table.
4. Add the remaining 17 profiles to `profiles.py` (data only), plus search and archetype filter.
5. Multi-investor blending, multiple tickers, ranking.
6. README (method, limitations, excluded investors, disclaimer), screenshots, deploy.
