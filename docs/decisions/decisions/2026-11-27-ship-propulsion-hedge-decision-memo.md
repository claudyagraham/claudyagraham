# Stage 5 — FX Hedging Decision Memo

**To:** Chief Financial Officer, U.S. Ship-Propulsion Engineering Firm  
**From:** Claudya Graham, Treasury Analyst  
**Date:** November 27, 2026  
**Subject:** FX Hedging Recommendation — Scenario 18, EUR 5.6 Million Receivable

## Executive Recommendation

**I recommend hedging 100% of the company's EUR 5.6 million receivable with a 12-month forward contract, conditional on obtaining and verifying a firm executable quotation.**

Using the scenario-indicative forward exchange rate of 1.1807 USD/EUR, the company would lock in **$6,611,920 in USD proceeds** at settlement. This exceeds the modeled outcomes of the unhedged position, money-market hedge, and EUR put option across the entire ±5% exchange-rate sensitivity range.

The recommendation prioritizes cash-flow stability, budget certainty, and the preservation of contract margins. However, the indicated forward quotation differs substantially from the forward rate implied by the selected interest-rate proxies. This discrepancy must be resolved with the bank before executing the transaction.

## A. Exposure Summary

The company has invoiced a Greek shipyard for EUR 5,600,000, with payment expected in 365 days. Because the company reports its financial results in U.S. dollars, its ultimate USD proceeds depend on the EUR/USD exchange rate when the customer pays.

At the reference spot rate of 1.0939 USD/EUR, the receivable is valued at $6,125,840. A depreciation of the euro would reduce the dollar value of the receivable, potentially weakening project margins and making future cash-flow planning less predictable.

The company's principal objective is to protect the dollar value of this contracted receivable while considering the cost, liquidity requirements, and flexibility of available hedging strategies.

Four alternatives were evaluated: remaining unhedged, entering a forward contract, establishing a money-market hedge, and purchasing a EUR put option. A long EUR call was also examined as a reference payoff, although it does not provide the appropriate downside hedge for a euro-denominated receivable.

## B. Hedge Outcomes

The Stage 4 model produces the following base-case results using the November 23 market observations and the specified scenario assumptions.

| Strategy | USD proceeds | Difference from unhedged |
|---|---:|---:|
| No hedge | $6,125,840.00 | — |
| Forward hedge | $6,611,920.00 | +$486,080.00 |
| Money-market hedge | $6,197,908.61 | +$72,068.61 |
| EUR put option | $5,988,640.00 | −$137,200.00 |

**Unhedged position.** Remaining unhedged avoids transaction and option-premium costs, but leaves the full receivable exposed to exchange-rate movements. The company benefits if the euro appreciates and loses USD proceeds if it depreciates. This uncertainty is undesirable for a business seeking reliable proceeds from an already completed sale.

**Forward hedge.** The forward contract would establish a fixed conversion rate and provide the highest modeled USD proceeds. At the indicative rate of 1.1807, the company would receive $6,611,920 regardless of the settlement spot rate. The forward requires no modeled upfront option premium, although actual bank arrangements may involve credit requirements, collateral, or transaction charges.

**Money-market hedge.** Borrowing against the future EUR receivable, converting the borrowed euros into dollars, and investing those dollars until settlement produces approximately $6,197,909. This provides predictable proceeds but requires financing and investment transactions. The outcome depends on the availability of borrowing and deposit rates comparable to those assumed in the model.

**EUR put option.** Purchasing a put establishes a minimum USD outcome while preserving participation in euro appreciation. The modeled premium is $137,200, deducted from proceeds. With a strike of 1.0939 USD/EUR, the minimum net proceeds equal $5,988,640. This strategy provides flexibility but incurs a meaningful premium and produces lower proceeds than the indicative forward throughout the tested range.

## C. Sensitivity Interpretation

The model evaluates eleven settlement exchange rates, ranging from a 5% euro depreciation to a 5% euro appreciation relative to the base-case spot rate.

Three representative outcomes illustrate the trade-offs.

| Strategy | EUR −5% | Base case | EUR +5% |
|---|---:|---:|---:|
| Unhedged | $5,819,548 | $6,125,840 | $6,432,132 |
| Forward | $6,611,920 | $6,611,920 | $6,611,920 |
| Money market | $6,197,909 | $6,197,909 | $6,197,909 |
| Put option | $5,988,640 | $5,988,640 | $6,294,932 |

When the euro depreciates by 5%, the unhedged receivable falls to $5,819,548. The put establishes a protective floor, while the forward and money-market hedges maintain fixed USD values.

When the euro appreciates by 5%, the unhedged position benefits from the stronger euro and produces $6,432,132. The put also participates in the appreciation, after accounting for its premium. However, the forward still delivers the highest modeled proceeds at $6,611,920.

The forward hedge is the highest-proceeds strategy at all eleven tested exchange rates. Its advantage is not merely that it eliminates downside exposure; under the assumed quote, it also provides a better outcome than the other alternatives within this sensitivity range.

This conclusion is limited to the modeled exchange-rate scenarios and assumed pricing. A larger euro appreciation could change the relative attractiveness of remaining unhedged or purchasing the put.

## D. Recommendation and Interest-Rate Parity Review

I recommend the forward hedge because it delivers predictable proceeds and the highest modeled value across the tested scenarios, without requiring the upfront premium associated with the put.

However, the indicated forward quotation requires further investigation.

Using the spot rate of 1.0939 USD/EUR, a U.S. annual interest-rate proxy of 4.570%, a euro annual interest-rate proxy of 3.370%, and simple-interest ACT/360 conventions, the model calculates a covered-interest-parity-implied forward rate of approximately **1.106769 USD/EUR**.

The scenario-indicative forward quote is 1.180700 USD/EUR, creating a difference of approximately **0.073931 USD per EUR**.

Across the EUR 5.6 million receivable, the resulting difference between the modeled forward and money-market proceeds is approximately **$414,011**, or **6.2616% of the quoted forward proceeds**.

The parity validation therefore fails the model's 0.01% tolerance.

This is a material discrepancy. Potential explanations include the use of unmatched interest-rate proxies, differing financing and investment conditions, inconsistent quote dates or conventions, or an indicative forward quotation that is not currently available for execution.

The discrepancy does not, on its own, establish a realizable arbitrage opportunity. The Treasury yield and EURIBOR inputs are not equivalent to firm corporate transaction rates, and the forward quote remains scenario-indicative.

**The discrepancy makes the recommendation conditional rather than invalidating the comparative analysis.** Before execution, Treasury should obtain a firm 12-month EUR/USD forward quotation, confirm the quote convention and settlement date, and compare the executable forward proceeds with a money-market hedge priced using the firm's actual borrowing and deposit rates.

If the forward can be executed near 1.1807, it remains the preferred strategy. If the quoted forward is materially lower, the decision should be reassessed using updated executable prices.

## E. Executive Justification and Implementation

**Cash-flow stability and budget certainty.** Locking in the dollar value of the receivable helps the company plan future expenditures and evaluate project profitability without relying on favorable currency movements.

**Liquidity management.** The forward avoids the upfront option premium assumed in the put strategy. It also avoids the initial financing and investment transactions necessary for the money-market hedge. Treasury should nonetheless confirm any collateral, credit-line, or settlement requirements imposed by the counterparty.

**Flexibility and opportunity cost.** A forward eliminates participation in favorable exchange-rate movements beyond the contracted rate. Although a put preserves such upside, its $137,200 modeled premium reduces net proceeds. Within the tested ±5% range, that flexibility does not compensate for the difference in modeled proceeds.

**Pricing and execution controls.** The company should not treat the indicative forward quote as executable. Treasury must validate the bank's firm bid, confirm the notional and maturity, and evaluate any credit charges or transaction costs before entering the contract.

**Independent validation.** The core workbook calculations were compared against an independent AI reconstruction and the course FX Hedging Lab. The results agreed after rounding, supporting the model's calculation consistency. However, agreement between calculations does not independently validate the commercial market quotes.

### Proposed Next Actions

1. Request an executable 365-day EUR/USD forward quote for selling EUR 5.6 million.
2. Confirm the company's applicable euro borrowing rate and USD investment rate, including relevant fees and credit spreads.
3. Recalculate the forward and money-market comparison using matched, executable terms.
4. Obtain Treasury and CFO approval before committing the hedge.
5. Monitor the Greek shipyard receivable and match the hedge maturity and notional to the actual expected collection.

## Conclusion

The forward hedge is the preferred strategy under the current model because it offers the highest proceeds across the tested range while delivering cash-flow certainty.

The key qualification is pricing: the scenario forward rate is materially higher than the rate implied by the selected market proxies. The company should therefore proceed with a forward hedge **only after confirming a firm quotation and validating the resulting economics**.

This approach balances financial discipline with the company's need to protect the USD value of a significant international receivable.

---

**Supporting materials:** Stage 2 Model Specification; Stage 4 Market-Data Memo; Stage 5 Independent Validation Analysis; FX Hedging Excel Workbook.
