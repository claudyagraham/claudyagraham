# Stage 4 — FX Hedging Market Data and Population Memo

**Author:** Claudya Graham  
**Course:** FIN 321 — International Finance  
**Scenario:** 18 — Ship Propulsion  
**Market observation date:** November 23, 2026  
**Client exposure:** EUR 5,600,000 receivable due in 365 days  
**Functional currency:** USD

## 1. Purpose

The purpose of Stage 4 is to populate the previously developed FX hedging workbook with dated market inputs, document the sources and assumptions, and verify that the financial model continues to calculate correctly.

The analysis compares four strategies: remaining unhedged, entering a forward contract, establishing a money-market hedge, and purchasing a EUR put option.

## 2. Market Data and Sources

The following inputs were used in the Stage 4 workbook:

| Variable | Value | Observation date | Source |
|---|---:|---|---|
| `S0_in` | 1.0939 USD/EUR | 2026-11-23 | European Central Bank, EUR/USD reference rate |
| `R_USD` | 4.570% | 2026-11-23 | U.S. Treasury, 1-year constant-maturity yield |
| `R_FC` | 3.370% | 2026-11-23 | Bank of Finland, 12-month EURIBOR |
| `F0_in` | 1.1807 USD/EUR | Scenario assumption | Scenario-indicative forward quote |
| `K_PUT`, `K_CALL` | 1.0939 USD/EUR | Model convention | Strike equal to spot |
| `PREM_PUT` | 0.0245 USD/EUR | Scenario assumption | Scenario-provided put premium |
| `PREM_CALL` | 0.0448 USD/EUR | Scenario assumption | Scenario-provided call premium |

**Source references:**

- European Central Bank: https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html
- U.S. Treasury: https://home.treasury.gov/resource-center/data-chart-center/interest-rates
- Bank of Finland: https://www.suomenpankki.fi/en/statistics/interest-rates-and-exchange-rates/euribor-rates/

**Retrieval timestamps and source verification:** 

### Market Data Source Verification Record

**Scenario:** 18 — Ship Propulsion  
**Historical market observation date:** November 23, 2026  
**Independent source verification date:** November 27, 2026  
**Verification timestamp:** Approximately 10:35 PM Hawaii Standard Time (HST, UTC−10:00)  
**Verification method:** Published historical market observations were retrieved and compared with the numerical inputs used in the Excel hedging workbook.

#### 1. EUR/USD Spot Exchange Rate (`S0_in`)

- **Workbook value:** 1.0939 USD/EUR
- **Verified historical value:** 1.0939 USD/EUR
- **Observation date:** November 23, 2026
- **Source:** European Central Bank (ECB), Euro Foreign Exchange Reference Rates
- **Original historical record:** https://www.ecb.europa.eu/stats/exchange/eurofxref/shared/pdf/2026/11/20261123.pdf
- **Verification result:** MATCH — The workbook value agrees exactly with the ECB's published reference exchange rate.

#### 2. U.S. Interest Rate (`R_USD`)

- **Workbook value:** 4.570% annually
- **Verified historical value:** 4.570% annually
- **Observation date:** November 23, 2026
- **Source:** U.S. Department of the Treasury, Daily Treasury Par Yield Curve Rates
- **Series:** 1-year constant-maturity Treasury yield
- **Original historical record:** https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?field_tdr_date_value_month=202611&type=daily_treasury_yield_curve
- **Verification result:** MATCH — The workbook value agrees exactly with the published 1-year Treasury yield.
- **Rate selection rationale:** The one-year Treasury yield serves as a USD interest-rate proxy because the receivable settles in approximately one year. It is not necessarily the firm's executable investment rate.

#### 3. Euro Interest Rate (`R_FC`)

- **Workbook value:** 3.370% annually
- **Verified historical value:** 3.370% annually
- **Observation date:** November 23, 2026
- **Source:** Bank of Finland, daily EURIBOR historical rates
- **Series:** 12-month EURIBOR
- **Original historical record:** https://www.suomenpankki.fi/en/statistics/interest-rates-and-exchange-rates/euribor-rates/
- **Verification result:** MATCH — The workbook value agrees exactly with the published 12-month EURIBOR observation.
- **Rate selection rationale:** The 12-month EURIBOR rate is used as a euro financing-rate proxy because its maturity approximately matches the receivable's settlement horizon.

#### 4. Scenario-Provided Assumptions

The following inputs were retained as modeling assumptions and were not represented as independently verified executable market quotations:

| Input | Value | Treatment |
|---|---:|---|
| `F0_in` | 1.1807 USD/EUR | Scenario-indicative forward quotation |
| `K_PUT` | 1.0939 USD/EUR | Strike equal to verified spot |
| `K_CALL` | 1.0939 USD/EUR | Strike equal to verified spot |
| `PREM_PUT` | 0.0245 USD/EUR | Scenario-provided put premium |
| `PREM_CALL` | 0.0448 USD/EUR | Scenario-provided call premium |

#### 5. Verification Conclusion

The three historical market inputs used in the Stage 4 Excel workbook were checked against published records for November 23, 2026. The EUR/USD reference spot rate, U.S. one-year Treasury yield, and 12-month EURIBOR rate all matched the workbook values exactly.

No numerical corrections were required for these three inputs.

Although the historical source values were verified, the model continues to rely on non-executable market proxies and a scenario-indicative forward quotation. The covered-interest-parity discrepancy remains unresolved and must be considered when evaluating the CFO recommendation.

The verified historical inputs support the accuracy of the model's data transcription but do not establish that the company could execute all hedging transactions at the modeled rates.


The ECB rate is a published reference rate, rather than a guaranteed executable exchange quote. The interest rates are market proxies rather than actual corporate borrowing and investment rates.

## 3. Interest-Rate Selection

The model uses a one-year U.S. Treasury yield as the USD investment-rate proxy and a 12-month EURIBOR rate as the foreign-currency financing-rate proxy.

These rates were selected because the receivable has a 365-day settlement horizon, making approximately one-year instruments relevant for comparison.

However, Treasury yields and EURIBOR are not equivalent funding instruments. Actual corporate borrowing rates, deposit yields, credit spreads, and executable exchange quotations may differ.

The model uses simple interest and an ACT/360 convention for both legs, following the course specification.

## 4. Covered Interest Parity Analysis

The CIP-implied forward rate is calculated using:

`F_CIP = S0_in * (1 + R_USD * 365 / 360) / (1 + R_FC * 365 / 360)`

Using the Stage 4 inputs:

- Spot rate: 1.0939 USD/EUR
- USD annual interest rate: 4.570%
- EUR annual interest rate: 3.370%
- Settlement horizon: 365 days

The calculated CIP-implied forward is approximately **1.106769 USD/EUR**.

The scenario-indicative forward quote is **1.180700 USD/EUR**.

The implied forward is therefore below the scenario quote, producing a substantial difference between the forward and money-market hedges.

## 5. Base-Case Comparison

| Strategy | USD proceeds |
|---|---:|
| No hedge | $6,125,840.00 |
| Forward hedge | $6,611,920.00 |
| Money-market hedge | $6,197,908.61 |
| Put option hedge | $5,988,640.00 |

The forward hedge produces approximately **$414,011.39 more than the money-market hedge**.

The workbook reports a **6.2616% parity difference**, exceeding its 0.01% validation tolerance.

The parity check therefore displays FAIL.

This result was preserved rather than artificially corrected. The scenario forward quote and the selected market-rate proxies are not matched executable instruments, so the difference should not be interpreted automatically as a realizable arbitrage opportunity.

## 6. Excel Workbook Validation

After updating the named input cells, I inspected the recalculated money-market hedge.

The workbook produced:

- EUR borrowed: €5,414,980.64
- USD converted at inception: $5,923,447.32
- USD invested to settlement: $6,197,908.61
- CIP-implied forward: 1.106769

The borrowing, conversion, and investment calculation checks all displayed PASS.

I also inspected the sensitivity analysis. The model produced 11 settlement exchange-rate scenarios, ranging from −5% to +5%, with a base-case spot exchange rate of 1.0939.

The sensitivity chart displayed the four strategies, including the fixed forward and money-market outcomes and the put option's downside floor.

The existing forward and option-premium assumptions were preserved as specified.

## 7. FX Hedging Lab Cross-Check

I entered the same Scenario 18 inputs into the course FX Hedging Lab and compared the results with my Excel workbook.

| Calculation | FX Hedging Lab | Excel workbook |
|---|---:|---:|
| Forward hedge | $6,611,920 | $6,611,920.00 |
| EUR borrowed | €5,414,981 | €5,414,980.64 |
| USD converted | $5,923,447 | $5,923,447.32 |
| Money-market proceeds | $6,197,909 | $6,197,908.61 |
| CIP-implied forward | 1.1068 | 1.106769 |

The Lab results agree with the workbook after rounding.

The Lab also reported an approximately $414,011 parity gap. Its warning flags a significant inconsistency between the quoted forward and the interest-rate-implied forward.

The Lab's numerical sensitivity table agrees with the workbook. The Lab chart uses a combined "Forward / MM" label even though its numerical table distinguishes the two proceeds. The comparison therefore relied on the separately reported calculations.

The Lab's eleven sensitivity scenarios identified the forward hedge as the highest-proceeds strategy throughout the tested range.

## 8. Limitations and Conclusion

The populated model provides a consistent comparison of the four strategies under the documented assumptions. However, its results depend on the selected spot reference rate, interest-rate proxies, indicative forward quote, and scenario-provided option premiums.

The market inputs do not constitute a complete set of simultaneously executable transaction quotations. The parity discrepancy remains an explicit limitation.

The workbook and FX Hedging Lab agree numerically after rounding, supporting the correctness of the core calculations under the shared assumptions.

The updated model provides a foundation for the Stage 5 executive decision memo, subject to final source-provenance verification.
