# Stage 5 — Independent Validation Analysis

**Author:** Claudya Graham  
**Course:** FIN 321 — International Finance  
**Scenario:** 18 — Ship Propulsion  
**Date:** November 27, 2026

## 1. Independent AI Execution

I opened a separate ChatGPT conversation and provided my Stage 2 model specification and Stage 4 market-data memo. I asked the AI to independently calculate the hedge outcomes and recommend a strategy without providing the Excel workbook or correcting its analysis during the process.

The full original response has been preserved here:

[Independent AI Output](2026-11-27-ship-propulsion-independent-ai-output.md)

The AI independently reconstructed the formulas but also had access to the Stage 4 memo's reported results. Therefore, this exercise tests calculation reproducibility from the written documents rather than a completely blind comparison against unpublished workbook outputs.

## 2. Comparison of AI and Excel Results

Three settlement exchange rates were selected: 5% euro depreciation, the base case, and 5% euro appreciation.

### Scenario A — EUR depreciates 5%

Settlement exchange rate: 1.039205 USD/EUR.

| Strategy | Independent AI | Excel | Finding |
|---|---:|---:|---|
| Unhedged | $5,819,548.00 | $5,819,548.00 | Match |
| Forward | $6,611,920.00 | $6,611,920.00 | Match |
| Money market | $6,197,908.61 | $6,197,908.61 | Match |
| Put option | $5,988,640.00 | $5,988,640.00 | Match |
| Call reference | Not reported at −5% | −$250,880.00 expected | Requires workbook confirmation |

### Scenario B — Base case

Settlement exchange rate: 1.093900 USD/EUR.

| Strategy | Independent AI | Excel | Finding |
|---|---:|---:|---|
| Unhedged | $6,125,840.00 | $6,125,840.00 | Match |
| Forward | $6,611,920.00 | $6,611,920.00 | Match |
| Money market | $6,197,908.61 | $6,197,908.61 | Match |
| Put option | $5,988,640.00 | $5,988,640.00 | Match |
| Call reference | −$250,880.00 | −$250,880.00 expected | Requires workbook confirmation |

### Scenario C — EUR appreciates 5%

Settlement exchange rate: 1.148595 USD/EUR.

| Strategy | Independent AI | Excel | Finding |
|---|---:|---:|---|
| Unhedged | $6,432,132.00 | $6,432,132.00 | Match |
| Forward | $6,611,920.00 | $6,611,920.00 | Match |
| Money market | $6,197,908.61 | $6,197,908.61 | Match |
| Put option | $6,294,932.00 | $6,294,932.00 | Match |
| Call reference | Not reported at +5% | $55,412.00 expected | Requires workbook confirmation |

The forward hedge produces the highest USD proceeds in all three selected scenarios.

−5%	Manually verified in Excel; AI did not report this scenario
0%	Matches independent AI and Excel
+5%	Manually verified in Excel; AI did not report this scenario

**Outstanding verification:** The independent AI reported only the base-case call payoff. The other call figures above are independently calculated expectations, not claims about the AI's original output. The `Calc_Options` worksheet should be checked to confirm all three call values.

## 3. Hand Verification

The following outcomes were recalculated using the documented formulas, without relying on Excel formula outputs for the arithmetic.

### Calculation 1 — Forward Hedge

Formula:

`FWD_PROCEEDS = FC_AMT × F0_in`

Calculation:

`5,600,000 × 1.1807 = $6,611,920.00`

This matches both the independent AI result and Excel.

### Calculation 2 — Money-Market Hedge

**Step 1: Borrow EUR today**

`MM_BORROW_FC = FC_AMT / (1 + R_FC × T_DAYS / 360)`

`= 5,600,000 / (1 + 0.0337 × 365 / 360)`

`= €5,414,980.64`

**Step 2: Convert borrowed EUR into USD**

`MM_USD_NOW = MM_BORROW_FC × S0_in`

`= 5,414,980.64 × 1.0939`

`≈ $5,923,447.32`

**Step 3: Invest USD until settlement**

`MM_PROCEEDS = MM_USD_NOW × (1 + R_USD × T_DAYS / 360)`

`= 5,923,447.32 × (1 + 0.0457 × 365 / 360)`

`≈ $6,197,908.61`

Full precision was retained through the calculations.

The result agrees with the Excel workbook and independent AI after rounding.

### Calculation 3 — Put Option Hedge

At the base-case settlement spot of 1.0939 USD/EUR:

`PUT_PREM_TOTAL = FC_AMT × PREM_PUT`

`= 5,600,000 × 0.0245`

`= $137,200.00`

The protected gross proceeds are:

`5,600,000 × MAX(1.0939, 1.0939) = $6,125,840.00`

Subtract the premium:

`PUT_NET = 6,125,840.00 − 137,200.00`

`= $5,988,640.00`

This matches Excel and the independent AI.

## 4. Covered Interest Parity Validation

The independent AI calculated a CIP-implied forward rate of 1.106769 USD/EUR, compared with the scenario-indicative forward rate of 1.180700 USD/EUR.

**Rate discrepancy:**

`1.180700 − 1.106769 ≈ 0.073931 USD/EUR`

**USD proceeds discrepancy:**

`6,611,920.00 − 6,197,908.61 = $414,011.39`

**Percentage discrepancy:**

`414,011.39 / 6,611,920.00 × 100 = 6.2616%`

The parity check exceeds the model's 0.01% tolerance and correctly remains flagged as FAIL.

This does not automatically establish an arbitrage opportunity. The scenario forward quotation is indicative, while the interest rates are proxies rather than matched executable financing and investment quotes. The results therefore require further market verification.

## 5. Discrepancies and Limitations

**Finding 1 — Forward quote verification:** The AI identified that the quoted forward rate of 1.1807 has not been established as an executable bank quotation. The recommendation is therefore conditional.

**Finding 2 — Incomplete source provenance:** The AI detected that the Stage 4 memo contained an unfinished instruction concerning retrieval timestamps and historical market-data verification. This is a documentation gap requiring correction.

**Finding 3 — Call reference calculation:** The AI calculated the call's base-case payoff but did not supply call outcomes for the depreciation and appreciation scenarios. These require separate manual and workbook validation.

**Finding 4 — Interest-rate comparability:** The model uses a USD Treasury yield and EURIBOR as rate proxies. These do not necessarily represent the company's actual borrowing and investment terms.

**Finding 5 — Option premium treatment:** The specification deducts the nominal option premium without accumulating its financing cost. The AI identified this as a simplifying assumption affecting economic comparability.

## 6. Specification Retrospective

The independent AI was able to reproduce the primary hedge calculations and overall recommendation from the specification and market-data memo. This suggests that the main formulas, transaction exposure, named variables, and assumptions were sufficiently clear for another analyst to reconstruct the model.

However, several weaknesses became apparent. The specification relies on indicative and proxy market inputs without fully separating them from executable quotations. Although the formulas were correctly applied, the resulting parity gap demonstrates why data definitions and commercial assumptions are as important as calculation instructions.

The AI also identified incomplete source-verification documentation. A more complete specification would require a dedicated input-provenance register containing source URLs, observation dates, retrieval timestamps, quotation direction, day-count basis, and a clear distinction between actual quotes and assumptions.

Another improvement would be to explicitly require a five-strategy comparison that includes the call reference payoff across multiple settlement rates, even though a call does not hedge the EUR receivable against depreciation.

For version 2, I would include stronger instructions for premium timing, rate compatibility, independent validation, and how to handle failed parity checks. I would also specify that the final recommendation must be conditional when executable quotations have not been confirmed.

The main lesson from this exercise is that an AI-generated answer can reproduce a model accurately while still relying on unverified commercial assumptions. Correct arithmetic is necessary, but it is not sufficient for a defensible financial recommendation.

## 7. Validation Conclusion

The independent AI's primary hedge calculations agree with the Stage 4 workbook for the tested scenarios. The forward hedge is the strongest strategy within the specified ±5% range, assuming the indicative forward rate can actually be obtained.

Before implementation, the company should obtain a firm forward quotation, complete source verification, and reassess the economics using comparable executable market rates.

The next deliverable is the CFO decision memo, which will translate these findings into a practical hedging recommendation.
