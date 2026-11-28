# Prompt log


## 2026-11-13: Stage 2 FX Hedging Model Specification

**What I asked:** I used Claude to help review and proofread my Stage 2 FX hedging specification for Scenario 18, involving a EUR 5,600,000 receivable due in 365 days. After receiving instructor feedback, I used ChatGPT to help identify and correct issues in the specification before beginning the Stage 3 Excel workbook.

**What went wrong:** My original specification contained duplicate calculation instructions, inconsistent treatment of option premiums, outdated example inputs, and incomplete validation requirements. Some calculations were based on template values rather than my specific scenario. These inconsistencies could have caused the AI to generate an incorrect workbook.

**How I caught it:** I reviewed my professor's feedback and compared it with the specification saved in GitHub. I identified conflicting calculation sections, outdated GBP examples, placeholder inputs, and missing workbook requirements.

**What I changed:** I revised the specification to use one consistent calculation flow, clarified the nominal-premium convention for options, added worksheet architecture, updated the input table, and strengthened the validation and audit requirements. I also revised the sensitivity plan and base-case calculations to better support the Stage 3 workbook.

**What I would do differently:** I would organize the specification around one set of standardized variables and calculations from the beginning. I would also verify market inputs and financial formulas before using AI to generate a model, rather than relying solely on AI-generated explanations.

**AI Use:** Claude (Anthropic) assisted with the initial specification review. ChatGPT (OpenAI) helped interpret instructor feedback, identify inconsistencies, and draft revisions. I reviewed and edited the specification before committing the changes to GitHub.

AI use: Claude (Anthropic) did the arithmetic and drafted the brief; I reviewed and edited it.

----


## 2026-11-13: Stage 3 FX Hedging AI-Assisted Build and Audit

**What I asked:** I used ChatGPT to generate a working Excel workbook from my revised Stage 2 FX hedging specification. I requested ten named inputs, forward and money-market hedge calculations, option payoffs, a dynamic sensitivity table and chart, and visible validation checks.

**What went wrong:** During my review, I discovered that the EUR borrowing amount was incorrectly formatted with a dollar symbol. The covered-interest-parity check also reported a 4.8994% difference between forward and money-market proceeds, exceeding the specified 0.01% threshold.

**How I caught it:** I opened the workbook in Microsoft Excel, inspected the money-market calculations and validation results, and tested the model by changing the initial spot rate from 1.1081 to 1.1200. The sensitivity calculations updated correctly.

**What I changed:** I corrected the EUR borrowing currency formatting, retained and documented the failed parity validation, and restored the original spot rate after testing. I also reviewed the sensitivity chart and its four hedge strategies.

**What I would do differently:** I would verify original market-data sources earlier, check currency formatting immediately, and test model recalculation before relying on any AI-generated results.

## 2026-11-27: Stage 4 — FX Hedging Market Data and Population

**What I asked:** I used ChatGPT to help identify market-data sources, update my existing Excel workbook with Stage 4 inputs, explain the covered-interest-parity calculation, and prepare my market-data memo.

**What needed correction:** My initial foreign interest-rate input was 3.372%, which corresponded to an earlier observation. I updated it to 3.370% for the November 23 observation. I also found outdated source descriptions and notes from Stage 3.

**How I checked the results:** I reviewed the updated input cells, inspected the three money-market calculation steps, confirmed that the sensitivity analysis recalculated, and compared my workbook against the course FX Hedging Lab.

**What I changed:** I updated the market inputs and source descriptions, preserved the scenario's forward rate and option premiums, and documented the parity discrepancy instead of forcing a passing result.

**Cross-check findings:** The Excel workbook produced $6,197,908.61 in money-market proceeds, compared with approximately $6,197,909 in the FX Hedging Lab. Both calculations agreed after rounding. The forward hedge produced $6,611,920 in both models. The $414,011 parity discrepancy remained and was reported.

**What I would do differently:** I would gather the dated market observations and source information before updating Excel, verify the interest-rate conventions early, and complete the independent FX Lab comparison immediately after populating the workbook.

**AI Use:** ChatGPT (OpenAI) assisted with market-data research, calculations, troubleshooting, and drafting the memo. I manually updated the Excel workbook and reviewed the results against the course FX Hedging Lab.

**AI Use:** ChatGPT (OpenAI) generated the initial workbook and assisted with interpreting the results and preparing the audit documentation. I independently reviewed the workbook in Excel and performed the recorded checks.

## 2026-11-27: Stage 5 — Independent Validation and CFO Decision Memo

**What I asked:** I used ChatGPT to independently reconstruct the hedge calculations using my Stage 2 model specification and Stage 4 market-data memo. In a separate conversation, I asked the AI to calculate the hedge outcomes, identify any ambiguities, and recommend a strategy without providing my Excel workbook.

**What the AI produced:** The independent AI calculated the unhedged, forward, money-market, and put-option outcomes. Its calculations agreed with my workbook for the tested exchange-rate scenarios. It recommended a forward hedge, conditional on confirming an executable quotation.

**What needed additional verification:** The AI provided the long EUR call reference payoff only at the base-case exchange rate. I therefore checked the call net payoffs separately in Excel at three settlement exchange rates.

**How I checked the results:** I compared the AI's calculations with my Excel sensitivity analysis and verified the forward hedge, three-step money-market hedge, and put option using the documented formulas. I also calculated call-option payoffs at −5%, 0%, and +5%. The results were −$250,880, −$250,880, and +$55,412, respectively.

**What I found:** The AI reconstructed the core financial calculations correctly but also had access to the Stage 4 memo's reported outputs, so the test was not completely blind. The forward contract produced the highest proceeds across the tested scenarios. The 6.2616% covered-interest-parity discrepancy remained unresolved because the quoted forward and rate proxies were not confirmed as matched executable market prices.

**What I changed:** I documented the independent AI analysis, completed the additional call-option checks, prepared a validation report, and developed a CFO decision memo recommending a 100% forward hedge subject to price verification.

**What I would do differently:** I would define the source-verification requirements more precisely, distinguish indicative quotes from executable market prices, and ensure the independent AI test receives a specification that does not disclose the model's calculated results.

**AI use disclosure:** ChatGPT (OpenAI) assisted with independent analysis, formula explanations, comparative validation, drafting, and GitHub documentation. I reviewed the financial outputs, checked the option payoffs in Excel, and assessed the limitations of the recommendation.
