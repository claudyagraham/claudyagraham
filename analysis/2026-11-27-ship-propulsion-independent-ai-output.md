Scenario 18 — Independent FX Hedging Analysis
Ship Propulsion | FIN 321 — International Finance
1. Executive summary
Based on my independent calculations, I recommend that the U.S. ship-propulsion engineering firm use a 12-month forward contract to hedge 100% of its EUR 5,600,000 receivable, conditional upon confirming that the quoted forward rate of 1.1807 USD/EUR is executable.

The forward hedge generates the highest USD proceeds across all eleven exchange-rate sensitivity scenarios while eliminating exposure to euro depreciation.

Recommended strategy — Forward hedge
$6,611,920.00
Locked-in USD proceeds at settlement, assuming the quoted rate is executable

Additional proceeds vs. unhedged base case
+$486,080.00
Additional proceeds vs. money-market hedge
+$414,011.39
Best-performing scenarios
11 of 11
Covered interest parity validation
FAIL — 6.2616%
However, the substantial covered interest parity discrepancy raises concerns about whether the forward quote represents a realistic, executable market rate. Therefore, the recommendation is conditional rather than unconditional.

This analysis uses exclusively the following two documents:
- Stage 2 — FX Hedging Model Technical Specification
- Stage 4 — Market Data and Population Memo
All calculations were independently reconstructed from the documented inputs and formulas. The existing Excel workbook was not accessed or used to generate the results.
2. Exposure and model inputs
The company is a U.S. engineering firm expecting payment from a Greek shipyard. Its functional currency is USD, but its receivable is denominated in EUR. Consequently, depreciation of the euro before settlement reduces the dollar value of the receivable.
Input variables
I use the November 23, 2026 inputs documented in the Stage 4 memo rather than the earlier illustrative values in Stage 2. 

GitHub+1
Variable	Description	Value
FC_AMT	Foreign currency receivable	€5,600,000
S₀	Initial spot exchange rate	1.0939 USD/EUR
F₀	Indicative forward rate	1.1807 USD/EUR
R_USD	USD annual interest rate	4.570%
R_FC	EUR annual interest rate	3.370%
T_DAYS	Settlement horizon	365 days
BASIS	Day-count denominator	360 days
K_PUT	Put option strike	1.0939 USD/EUR
K_CALL	Call option strike	1.0939 USD/EUR
PREM_PUT	Put option premium	0.0245 USD/EUR
PREM_CALL	Call option premium	0.0448 USD/EUR


Assumptions
For consistency with the specification, I apply simple interest, ACT/360 day counting, full-notional hedging, nominal option-premium deductions, and no transaction costs, taxes or counterparty defaults.

I assume the base-case settlement exchange rate equals the initial spot rate:

\[ S_T=S_0=1.0939 \]

This is a modeling assumption, not a prediction of the future exchange rate.

The time adjustment used in the money-market calculations is:

\[ t=\frac{365}{360}=1.013888889 \]

All intermediate calculations retain full precision, with final monetary outputs rounded to two decimal places.
3. Independent hedge calculations
3.1 Unhedged position
Under the unhedged strategy, the company waits until settlement and converts the EUR receivable into USD at the prevailing exchange rate.

Formula:

\[ USD_{\text{unhedged}}=FC_{\text{AMT}}\times S_T \]

Calculation:

\[ =5,600,000\times1.0939 \]

\[ \boxed{\$6,125,840.00} \]

The company's proceeds remain entirely dependent on the future exchange rate.

For every 1% depreciation of the euro relative to the initial spot rate:

\[ 6,125,840\times0.01=\$61,258.40 \]

Therefore, every 1% decline in the euro reduces the USD value of the receivable by $61,258.40.

Base-case proceeds: $6,125,840.00
3.2 Forward hedge
The company enters into a forward contract today to sell EUR 5,600,000 and receive USD in 365 days.

Formula:

\[ USD_{\text{forward}}=FC_{\text{AMT}}\times F_0 \]

Calculation:

\[ =5,600,000\times1.1807 \]

\[ \boxed{\$6,611,920.00} \]

Benefit relative to the unhedged base case:

\[ 6,611,920-6,125,840 \]

\[ =\boxed{\$486,080.00} \]

The company eliminates exchange-rate uncertainty but gives up potential gains if the euro appreciates beyond the contractual forward rate.

Forward hedge proceeds: $6,611,920.00
3.3 Money-market hedge
The money-market hedge uses a combination of EUR borrowing, immediate currency conversion and USD investment.

Money-market hedge transaction flow

Borrow EUR today
€5,414,980.64
Convert EUR into USD
$5,923,447.32
Spot rate: 1.0939 USD/EUR

Invest USD for 365 days

Annual interest rate: 4.570%

Receive investment proceeds
$6,197,908.61
Use the €5.6 million customer payment to repay the EUR loan.

Step 1: Calculate the amount of EUR to borrow today.

\[ MM_{\text{borrow}}= \frac{FC_{\text{AMT}}}{1+R_{FC}\times t} \]

\[ =\frac{5,600,000} {1+0.0337\times\frac{365}{360}} \]

\[ =\boxed{€5,414,980.64} \]

The loan accumulates to EUR 5,600,000 at maturity, allowing the customer payment to repay it completely.

Step 2: Convert the borrowed euros into USD.

\[ MM_{\text{USD now}}=MM_{\text{borrow}}\times S_0 \]

\[ =5,414,980.640638\times1.0939 \]

\[ =\boxed{\$5,923,447.32} \]

Step 3: Invest the USD proceeds until settlement.

\[ MM_{\text{proceeds}}=MM_{\text{USD now}} (1+R_{USD}\times t) \]

\[ =5,923,447.322794 \left(1+0.0457\times\frac{365}{360}\right) \]

\[ =\boxed{\$6,197,908.61} \]

Benefit relative to the unhedged base case:

\[ 6,197,908.61-6,125,840 \]

\[ =\boxed{\$72,068.61} \]

The money-market hedge eliminates exchange-rate exposure if the borrowing and investment rates can be secured, but it generates less USD than the indicative forward contract.

Money-market hedge proceeds: $6,197,908.61
3.4 Put option hedge
The company purchases a EUR put option, providing the right, but not the obligation, to sell euros at the strike price of 1.0939 USD/EUR.

This protects the company from euro depreciation while retaining potential benefits from euro appreciation.

Step 1: Calculate the total option premium.

\[ PREM_{\text{total}}=FC_{\text{AMT}}\times PREM_{\text{PUT}} \]

\[ =5,600,000\times0.0245 \]

\[ =\boxed{\$137,200.00} \]

Step 2: Calculate the minimum net USD proceeds.

\[ PUT_{\text{floor}}=FC_{\text{AMT}}(K_{\text{PUT}}-PREM_{\text{PUT}}) \]

\[ =5,600,000(1.0939-0.0245) \]

\[ =5,600,000\times1.0694 \]

\[ =\boxed{\$5,988,640.00} \]

Step 3: Calculate the base-case net proceeds.

\[ PUT_{\text{net}}= FC_{\text{AMT}}\times\max(S_T,K_{\text{PUT}}) -PREM_{\text{total}} \]

\[ =5,600,000\times\max(1.0939,1.0939) -137,200 \]

\[ =\boxed{\$5,988,640.00} \]

Benefit or loss relative to the unhedged base case:

\[ 5,988,640-6,125,840 \]

\[ =\boxed{-\$137,200.00} \]

The option's premium reduces the company's net proceeds. Nevertheless, the option provides a minimum level of protection while allowing participation in favorable currency movements.

Put option base-case proceeds: $5,988,640.00
3.5 Call option — reference calculation
Although a call option premium is provided, a long EUR call does not protect the company against depreciation of its EUR receivable.

The total call premium would be:

\[ 5,600,000\times0.0448=\$250,880 \]

At the base-case settlement exchange rate, the call has no intrinsic value, resulting in a standalone net option payoff of −$250,880.

Consistent with the specification, I exclude the call from the four primary hedging alternatives.
4. Base-case comparison
The following results were independently calculated before comparing them with the figures reported in the Stage 4 memo.
USD proceeds by strategy
Settlement spot rate = 1.0939 USD/EUR

Forward hedge

$6,611,920.00

Money-market hedge

$6,197,908.61

No hedge

$6,125,840.00

Put option hedge

$5,988,640.00

Bar scale: $0–$7 million
Strategy	USD proceeds	Benefit vs. no hedge
Forward hedge	$6,611,920.00	+$486,080.00
Money-market hedge	$6,197,908.61	+$72,068.61
No hedge	$6,125,840.00	$0.00
Put option hedge	$5,988,640.00	−$137,200.00


The forward hedge produces approximately 7.93% more USD than the unhedged base case.

The money-market hedge ranks second, while the put option produces the lowest base-case net proceeds because of its upfront premium.
5. Covered interest parity analysis
Covered interest parity (CIP) provides a theoretical relationship between the spot exchange rate, forward exchange rate and the interest rates of the two currencies.

Under consistent, frictionless market conditions, the forward hedge and money-market hedge should generate equivalent proceeds.
Step 1: Calculate the CIP-implied forward rate
\[ F_{\text{CIP}}= S_0\frac{1+R_{USD}\times t} {1+R_{FC}\times t} \]

Substituting the inputs:

\[ =1.0939 \frac{1+0.0457\times\frac{365}{360}} {1+0.0337\times\frac{365}{360}} \]

\[ =\boxed{1.1067693945} \]
Step 2: Compare the implied and indicative forward rates
Forward rate	USD/EUR
CIP-implied forward	1.106769
Scenario-indicative forward	1.180700
Difference	0.073931


Step 3: Calculate the USD proceeds discrepancy
\[ \text{Parity gap}= |USD_{\text{MM}}-USD_{\text{forward}}| \]

\[ =|6,197,908.61-6,611,920.00| \]

\[ =\boxed{\$414,011.39} \]
Step 4: Calculate the percentage parity gap
\[ \text{Parity gap \%}= \frac{|USD_{\text{MM}}-USD_{\text{forward}}|} {USD_{\text{forward}}}\times100 \]

\[ =\frac{414,011.39}{6,611,920}\times100 \]

\[ =\boxed{6.261591\%} \]

Covered interest parity validation

FAIL

Permitted tolerance

0.01%

Calculated discrepancy

6.2616%

Multiple of permitted tolerance

626.16×
Interpretation
The parity discrepancy is economically significant. However, it does not automatically establish an executable arbitrage opportunity.

The Stage 4 memo identifies the forward rate as a scenario assumption, the spot rate as a reference quotation, and the interest rates as proxies for financing and investment rates. These are not necessarily prices at which the company can transact simultaneously. 

GitHub

The failed parity validation should therefore be preserved and investigated rather than eliminated by artificially changing the inputs.
6. Exchange-rate sensitivity analysis
To evaluate each strategy under different currency conditions, I independently calculated settlement exchange rates ranging from −5% to +5% of the initial spot rate in 1% increments.

Settlement exchange-rate formula:

\[ S_T=S_0(1+\%\text{ change}) \]

For example, if the euro depreciates by 5%:

\[ S_T=1.0939(0.95)=1.039205 \]

The unhedged proceeds become:

\[ 5,600,000\times1.039205=\$5,819,548 \]

The following table shows all eleven independently calculated scenarios.
Sensitivity table
All proceeds are expressed in USD.
EUR change	Settlement spot	No hedge	Forward	Money market	Put option
−5%	1.039205	$5,819,548.00	$6,611,920.00	$6,197,908.61	$5,988,640.00
−4%	1.050144	$5,880,806.40	$6,611,920.00	$6,197,908.61	$5,988,640.00
−3%	1.061083	$5,942,064.80	$6,611,920.00	$6,197,908.61	$5,988,640.00
−2%	1.072022	$6,003,323.20	$6,611,920.00	$6,197,908.61	$5,988,640.00
−1%	1.082961	$6,064,581.60	$6,611,920.00	$6,197,908.61	$5,988,640.00
0%	1.093900	$6,125,840.00	$6,611,920.00	$6,197,908.61	$5,988,640.00
+1%	1.104839	$6,187,098.40	$6,611,920.00	$6,197,908.61	$6,049,898.40
+2%	1.115778	$6,248,356.80	$6,611,920.00	$6,197,908.61	$6,111,156.80
+3%	1.126717	$6,309,615.20	$6,611,920.00	$6,197,908.61	$6,172,415.20
+4%	1.137656	$6,370,873.60	$6,611,920.00	$6,197,908.61	$6,233,673.60
+5%	1.148595	$6,432,132.00	$6,611,920.00	$6,197,908.61	$6,294,932.00


Best-performing strategy in every scenario: Forward hedge.
Hedge performance sensitivity
USD proceeds under different settlement exchange rates

ForwardMoney marketNo hedgePut option

$5.7M$6M$6.2M$6.4M$6.7M−5%−4%−3%−2%−1%0%+1%+2%+3%+4%+5%
Hedge benefit relative to no hedge
EUR change	Forward benefit	Money-market benefit	Put option benefit
−5%	+$792,372.00	+$378,360.61	+$169,092.00
−4%	+$731,113.60	+$317,102.21	+$107,833.60
−3%	+$669,855.20	+$255,843.81	+$46,575.20
−2%	+$608,596.80	+$194,585.41	−$14,683.20
−1%	+$547,338.40	+$133,327.01	−$75,941.60
0%	+$486,080.00	+$72,068.61	−$137,200.00
+1%	+$424,821.60	+$10,810.21	−$137,200.00
+2%	+$363,563.20	−$50,448.19	−$137,200.00
+3%	+$302,304.80	−$111,706.59	−$137,200.00
+4%	+$241,046.40	−$172,964.99	−$137,200.00
+5%	+$179,788.00	−$234,223.39	−$137,200.00


Interactive sensitivity test
The following calculator extends the analysis beyond the specified ±5% range to demonstrate when alternative strategies could outperform the forward hedge.

Change in euro value
0.0%
−20%

−10%

0%

+10%

+20%

Settlement spot rate

1.093900 USD/EUR

Forward

$6,611,920.00

Money market

$6,197,908.61

No hedge

$6,125,840.00

Put option

$5,988,640.00

Highest-proceeds strategy

Forward

Reset to base case
7. Break-even analysis
The specified sensitivity range demonstrates that the forward hedge performs best within ±5%. However, it does not establish that the forward hedge is superior under every possible exchange rate.
7.1 Forward hedge versus unhedged position
The unhedged position equals the forward hedge when:

\[ FC_{\text{AMT}}\times S_T= FC_{\text{AMT}}\times F_0 \]

Therefore:

\[ S_T=\boxed{1.1807} \]

The required euro appreciation is:

\[ \left(\frac{1.1807}{1.0939}-1\right)\times100 \]

\[ =\boxed{7.9349\%} \]

The euro must appreciate by more than approximately 7.93% for the unhedged position to outperform the forward hedge.
7.2 Forward hedge versus put option
When the euro appreciates above the strike price:

\[ 5,600,000(S_T-0.0245)=6,611,920 \]

Dividing by the receivable amount:

\[ S_T-0.0245=1.1807 \]

\[ S_T=\boxed{1.2052} \]

The required euro appreciation is:

\[ \left(\frac{1.2052}{1.0939}-1\right)\times100 \]

\[ =\boxed{10.1746\%} \]

The euro must appreciate by more than approximately 10.17% for the put option hedge to outperform the forward hedge.
7.3 Put option versus unhedged position
The downside break-even exchange rate for the put option is:

\[ S_T=K_{\text{PUT}}-PREM_{\text{PUT}} \]

\[ =1.0939-0.0245 \]

\[ =\boxed{1.0694} \]

This corresponds to approximately 2.24% euro depreciation.

The put option generates higher net proceeds than remaining unhedged when euro depreciation exceeds this threshold.
Key exchange-rate thresholds
Percentage changes measured relative to the initial EUR/USD spot rate.

These thresholds provide additional evidence supporting the forward hedge while acknowledging its opportunity cost under substantial euro appreciation.
8. Independent verification of Stage 4 results
After completing the calculations independently, I compared the results against the figures documented in the Stage 4 memo.
Calculation	Independent result	Stage 4 reported result	Status
Unhedged proceeds	$6,125,840.00	$6,125,840.00	Match
Forward proceeds	$6,611,920.00	$6,611,920.00	Match
EUR borrowed	€5,414,980.64	€5,414,980.64	Match
USD converted	$5,923,447.32	$5,923,447.32	Match
Money-market proceeds	$6,197,908.61	$6,197,908.61	Match
Put option proceeds	$5,988,640.00	$5,988,640.00	Match
CIP-implied forward	1.106769	1.106769	Match
USD parity gap	$414,011.39	$414,011.39	Match
Percentage parity gap	6.2616%	6.2616%	Match
Parity validation	FAIL	FAIL	Match


The reported figures used for comparison are taken from the Stage 4 memo. 

GitHub

Independent verification conclusion: All ten reported calculations agree with the independently reconstructed results at the stated rounding precision.

This supports the mathematical correctness of the reported results under the documented assumptions. It does not independently validate the workbook's actual formulas, cell references, named ranges, or the authenticity of the underlying market quotations.
9. Ambiguities, missing information and limitations
9.1 Forward quote executability — critical
The forward rate of 1.1807 is supplied as a scenario-indicative assumption rather than a confirmed dealer quotation.

The documents do not establish that the firm can actually sell EUR 5,600,000 at this rate for the specified maturity.

Because this input drives the superiority of the forward hedge, its verification is essential before implementation.

Recommended action: Obtain an executable forward bid for the complete receivable amount and exact maturity.
9.2 Incomplete market-data verification
The Stage 4 memo contains an uncompleted instruction to record retrieval timestamps and verify historical observations.

Consequently, the documents alone do not establish that the reported spot and interest rates have been independently authenticated against the original market records.

I have not consulted those external records because this analysis is restricted to the two designated documents.

Recommended action: Complete the source verification and timestamp documentation before treating the inputs as authenticated market observations.
9.3 Interest rates are proxies rather than corporate financing rates
The USD rate is based on a Treasury yield, while the EUR rate is based on EURIBOR. Neither establishes the company's actual available borrowing or investment terms.

The money-market hedge therefore represents a modeled outcome rather than a confirmed executable transaction.

Actual financing spreads and investment yields could alter its proceeds.

Recommended action: Obtain firm-specific EUR borrowing and USD investment quotations before executing a money-market hedge.
9.4 Option premium timing
The simplified model deducts the option premium at its nominal value. This excludes the opportunity cost of paying $137,200 at inception rather than settlement.

To illustrate the economic effect, the premium's settlement-date future value would be:

\[ FV_{\text{premium}}= 137,200\left(1+0.0457\times\frac{365}{360}\right) \]

\[ =\$143,557.12 \]

Under this alternative treatment:

\[ 6,125,840-143,557.12 \]

\[ =\boxed{\$5,982,282.88} \]
Premium treatment	Base-case net put proceeds
Nominal premium	$5,988,640.00
Future-valued premium	$5,982,282.88
Difference	$6,357.12


The nominal treatment overstates the settlement-equivalent economic value of the option by $6,357.12 relative to this alternative convention.

I retain the nominal treatment for the main analysis because the revised specification expressly adopts that convention. 

GitHub

This alternative treatment does not change the recommended strategy.
9.5 Specification version consistency
Retrieval of the Stage 2 document returned differing versions of its content. One contained overlapping instructions regarding option-premium timing and interest-rate conventions, while the revised version explicitly resolved these issues.

I prioritized the revised calculation instructions and the dated Stage 4 inputs. This choice reproduces the reported results without requiring any adjustments to the input values.

Recommended action: Reference specific GitHub commit versions of both documents in the final submission to ensure the analysis is reproducible.
9.6 Option pricing consistency
The put and call premiums are carried forward from the scenario, while the strike is reset to the updated spot exchange rate.

The documents do not establish whether those premiums remain appropriate for the updated strike, market conditions or maturity.

The apparent cost of option hedging may therefore differ from its actual market cost.

Recommended action: Obtain updated option quotations with matching strike, maturity and notional amounts.
9.7 Limited sensitivity range
The ±5% sensitivity range is useful for comparing strategies but does not capture all possible currency movements.

No exchange-rate probability distribution or forecast is provided. Therefore, the documents do not support calculating expected proceeds, the probability of losses, or the probability that any strategy will outperform another.

My extended break-even analysis establishes performance thresholds but does not assign probabilities to them.
9.8 Missing corporate risk-management requirements
The documents do not establish the company's minimum required USD proceeds, risk tolerance, financing capacity, liquidity requirements, hedging policy or willingness to sacrifice exchange-rate upside.

They also do not quantify the potential impact of customer payment delays, transaction costs, counterparty credit exposure or hedge accounting.

These omissions limit the ability to determine whether a full hedge is optimal from a broader corporate treasury perspective.
10. Strategic recommendation
Primary recommendation: 100% forward hedge
I recommend entering into a 365-day forward contract to sell EUR 5,600,000 and receive USD at the indicative forward rate of 1.1807, subject to quote verification.
Proposed transaction
Instrument

FX forward

Position

Sell EUR / Buy USD

Hedge ratio

100%

Notional

€5,600,000

Tenor

365 days

Target forward rate

1.1807 USD/EUR

Modeled upfront option premium

$0

Contractual USD proceeds if executed at the target rate
$6,611,920.00
The recommendation is supported by five principal considerations:
1. Highest proceeds: The forward generates the largest USD proceeds across all eleven specified sensitivity scenarios.
2. Downside protection: It eliminates the company's exposure to euro depreciation on the contracted amount.
3. Cash-flow certainty: It allows management to establish the USD value of the receivable in advance.
4. No option premium: It avoids the modeled $137,200 upfront put option premium.
5. Reduced financing complexity: It avoids arranging a separate EUR loan and USD investment as required by the money-market hedge.
Contingency recommendation
If the indicative forward rate cannot be obtained, the company should reassess the available strategies using verified executable quotations.

The calculated money-market-equivalent forward rate is:

\[ \boxed{1.1067693945\text{ USD/EUR}} \]

Assuming the documented money-market rates remain obtainable and transaction costs are equal:
- An executable forward rate above 1.1067693945 favors the forward over the money-market hedge.
- A forward rate equal to this threshold produces equivalent modeled proceeds.
- A forward rate below this threshold favors the money-market hedge financially.
The final decision should also consider financing capacity, credit exposure, liquidity and transaction costs.
11. Final conclusion
The independent analysis confirms that the four primary hedge outcomes reported in the Stage 4 memo are mathematically consistent with the documented inputs and calculation methodology.

The forward hedge generates $6,611,920 in USD proceeds, exceeding the unhedged base case by $486,080 and the money-market hedge by $414,011.39. It also outperforms all other strategies throughout the specified exchange-rate sensitivity range.

Nevertheless, the 6.2616% covered interest parity discrepancy represents a material market-data limitation. Although it does not invalidate the arithmetic, it prevents the results from being treated as a fully verified, executable market comparison.

I therefore recommend a full forward hedge, conditional upon confirming the forward quotation, validating the underlying market inputs, and ensuring that the contract satisfies the company's treasury requirements. If the indicative rate cannot be secured, the company should recalculate the alternatives using comparable executable market quotations before committing to a hedging strategy.

Do you like this personality?
