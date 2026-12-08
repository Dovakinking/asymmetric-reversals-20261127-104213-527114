# FINAL RESULTS ANALYSIS

**Asymmetric Reversals** · Federico Baldi-Lanfranchi, Pierre Collin-Dufresne, and Kent D. Daniel · NBER Working Paper 35840, October 2026

QuantCodeAutomata replication review · 7 December 2026 · Audited release `asymrev_20261128_r1`

[All-market extension through December 4, 2026](all_market_20261208/README.md) reports paired next-close results for 207 overlapping months and 47 full post-2022 months, plus the open December position.

## Executive Summary

**Verdict — partial replication.** Stocks with the highest past residual returns subsequently underperform those with the lowest in the part of our data that overlaps the paper. On historical holdings of the iShares Russell 1000 ETF (IWB), the expanded model gives **−0.62% per month for RES** across 17 usable months. The paper reports −1.11% over 1972–2022. The asymmetric forecast portfolio (ASRES) gives **−1.13%** across 12 usable months. The paper reports **+1.18%** over 1974–2022. Our panels support the direction of simple reversal in the overlap. They do not establish the reported ASRES premium or the faster rebound after negative shocks. [Paper and publication record](https://www.nber.org/papers/w35840)

**What changed since the November QCA report.** The previous report recorded −0.39% for RES and +0.37% for ASRES on its 2011–2022 panel. We audited the supplied archive, repaired the earnings-date loader and the Figure 1 benchmark comparison, and ran controlled comparisons on two separately constructed panels. We report the November figures as originally published. The difference from the previous report combines changes in inputs, formation rules, and calendar coverage. The matched comparisons below isolate individual changes where the data allow.

[Original 2011–2022 run](RESULTS_2011_2022.md) · [Aggregate comparisons and figures](audit_20261207/) · [PDF edition](../docs/Asymmetric_Reversals_Replication.pdf)

**Post-2022 follow-up.** With execution on the next trading close and a charge of 10 bp per dollar traded, ASRES earned −0.02% per month on QCA and −0.54% on IWB. The follow-up corrects a further timing problem in the archive’s assignment of earnings disclosures to fiscal quarters. [Methods, matched returns and uncertainty](audit_20261207/OUT_OF_SAMPLE.md)

## Results Comparison

Returns are next-month gross portfolio spreads before trading costs, in percent per month. RES buys the highest past residual returns and sells the lowest, so a negative number indicates reversal. ASRES buys the highest forecast of future residual return and sells the lowest, so a positive number indicates a profitable forecast. The authors reverse the simple RES portfolio to **low minus high** when comparing trading strategies in Table 7.

| Portfolio | Paper | IWB through Dec 2022 | QCA through Dec 2022 | IWB after 2022 | QCA after 2022 |
|---|---:|---:|---:|---:|---:|
| RES, high minus low | −1.11% (Table 1) | −0.62% (17) | −0.43% (51) | +0.93% (11) | +1.09% (41) |
| ASRES, highest minus lowest forecast | +1.18% (Table 7) | −1.13% (12) | −0.31% (11) | −0.17% (10) | −0.08% (41) |

Parentheses in the panel columns count observed holding months. Each row uses the expanded model, capped capitalization weights and an earnings-announcement proxy. Both the paper and our weighted runs set residuals to zero in a three-trading-day earnings window and skip the last formation-day return. We date that window from SEC filings. The paper uses Compustat announcement dates. QCA's 11 usable ASRES months through 2022 cover February through December 2022. IWB's 12 are scattered between September 2018 and January 2022. The price histories end in December 2024 for IWB and August 2026 for QCA. All of these dates precede publication of the paper.

### Summary of Experiment Results

#### Experiment 1: Daily cross-sectional return decomposition and goodness of fit

The paper reports average annual adjusted R² of roughly 17% using characteristics and 20% after adding industries, with a late peak near 40%. The repaired Figure 1 uses weighted least squares and compares each specification with a stock-level Fama–French three-factor model (FF3) on the same stock-days. Its right panel measures the annual difference in **percentage points**. The archive had plotted a second set of R² levels there.

| Panel | Years through the paper endpoint | Mean annual adjusted R², characteristics only | Mean with industries | 2022 with industries | 2022 gap over FF3 |
|---|---|---:|---:|---:|---:|
| IWB historical holdings | 2015–2022 | 20.95% | 27.79% | 37.97% | +15.69 pp |
| QCA | 2018–2022 | 28.91% | 36.21% | 41.98% | +18.47 pp |

![Annual adjusted R² on IWB and QCA and the percentage-point gap over FF3, by year.](audit_20261207/annual_fit.png)

The first year in each panel is partial. Adding industries improves fit in every observed year. Agreement near the 2022 peak is evidence about that year only. The much shorter windows cannot validate the authors' 51-year average.

#### Experiment 2: Short-term residual reversal and systematic momentum

In the earlier price-only audit through 2022, simple RES was −0.43% on IWB (t = −1.24, 27 months) and −0.60% on QCA (t = −1.54, 54 months). Systematic return (SYS) was +1.04% on IWB (t = 0.70, 16 months) and +0.10% on QCA (t = 0.17, 52 months). The authors report +0.86% for SYS (t = 5.35). Both portfolios had the paper's sign in the overlap. The monthly SYS estimates are too imprecise to establish continuation.

The four-way comparison isolates weights and earnings treatment on the expanded IWB panel. Each row holds formation stocks and observed months fixed across its four specifications. All columns use the same 14 price characteristics.

| Signal | Equal weights | Equal weights + earnings dates | Capped cap weights | Capped cap weights + earnings dates | Months |
|---|---:|---:|---:|---:|---:|
| RES | −0.115% | −0.099% | −0.077% | −0.030% | 39 |
| ASRES | +0.157% | −0.074% | −0.078% | +0.047% | 17 |

#### Experiment 3: Idiosyncratic volatility, mispricing, and signed residuals

The price-only audit recovers the strong same-month relation between idiosyncratic volatility (IVOL) and the two signed residual sums. Adjusted R² is 87.8% on IWB and 88.8% on QCA, versus 81.6% in equation (15). All three quantities use the same daily residuals. The separate prediction test is weaker. The paper's Table 2 difference between the positive- and negative-residual slopes is −0.028 (t = −3.54). Our equal-weight regressions without the six paper controls yield −0.033 (t = −1.21) on IWB and +0.074 (t = 1.54) on QCA.

Linking the published mispricing scores (MISP) produced 10,216 security-month matches for 358 securities. Only 22 IWB formation months supported the quintile sort. Annualized IVOL rose from 16.08% in the underpriced group to 27.06% in the overpriced group. The link relies on an IPO reference file with selective issuer coverage. Table 3's full-sample conditional results remain open. The combined concentration coefficient in the price-only Table 4 test was also weak (t = −0.49 on IWB and −0.04 on QCA).

#### Experiment 4: Spanning the short-horizon anomalies

The price-only audit could test 11 of the 13 characteristics on IWB and 10 on QCA. Just one IWB characteristic, SMAX, cleared the two-sided 5% threshold in the baseline specification. None cleared it in the full IWB specification. SMAX remained significant on QCA (t = −2.50). Losing significance when most baseline effects are already weak provides little evidence that signed residuals explain the published set of anomalies.

#### Experiment 5: Daily responses to positive and negative shocks

The paper's unrestricted daily regression has 1,008 slopes and an intercept. The price-only audit required 1,010 complete stock histories on a given day. The maxima were 957 on IWB and 102 on QCA. Neither panel identified the unrestricted response. We estimated the paper's restricted spline alternative and tested the sum of the signed responses to +1% and −1% residual shocks. A positive early sum would support a faster rebound after losses.

| Five-trading-day response sum | Estimate | Pointwise 95% interval |
|---|---:|---:|
| IWB | −0.0170 pp | [−0.0338, −0.00025] pp |
| QCA | −0.077 pp | [−0.238, +0.083] pp |

At five days the IWB estimate is small and points in the opposite direction. At 21 trading days both intervals include zero. These pointwise spline results leave the paper's unrestricted response curves unverified.

#### Experiment 6: Out-of-sample asymmetric residual return factor

We used the archive's expanding historical coefficient estimates and 21-trading-day outcomes. The first daily forecast regressions require 252 days of history. We exclude holding months in the first two years from the start of the decomposition. For the comparison below we fixed capitalization weights, the repaired earnings-date rule, formation eligibility and observed holding months within each row. The expanded model adds filing-dated financial information, log capitalization, log price and FF49 industries to the 14 price characteristics. Of 47 candidate characteristics, 39 on IWB and 42 on QCA entered at least once.

| Panel and signal | Price model | Expanded model | Paired change | 95% interval for change | Months |
|---|---:|---:|---:|---:|---:|
| IWB · RES | +0.064% | −0.012% | −0.076 pp | [−0.523, +0.371] pp | 28 |
| IWB · ASRES | −0.357% | −0.696% | −0.339 pp | [−1.157, +0.479] pp | 22 |
| QCA · RES | +0.246% | +0.247% | +0.001 pp | [−0.718, +0.721] pp | 92 |
| QCA · ASRES | +0.053% | −0.125% | −0.178 pp | [−1.253, +0.898] pp | 52 |

![Paired changes in the RES and ASRES monthly spreads, with 95% Newey–West intervals.](audit_20261207/paired_spreads.png)

These are full available-window comparisons. All four paired change intervals include zero. The four-specification comparison in Experiment 2 uses a different intersection of stocks and months, which is why the IWB price-model levels differ. In the earlier price-only adaptation of Table 8, the ASRES loading on the short-term reversal factor was +0.040 on IWB (t = 0.31) and −0.161 on QCA (t = −1.19). The paper reports +0.23 (t = 8.21).

## Statistical & Economic Significance

**Does ASRES improve on a tradable simple reversal?** Table 7 reports +1.18% for ASRES and +1.07% for earnings-adjusted RES traded low minus high, with annualized Sharpe ratios of 2.55 and 2.12. The +0.11 pp difference between rounded means has no paired t-statistic in that table. Our 14-characteristic, capitalization-weighted model with earnings dates allows a direct paired test on common stocks and months. ASRES minus tradable RES averaged **−0.410 pp** on IWB (95% interval [−1.586, +0.767], 14 months) and **+0.996 pp** on QCA ([−0.158, +2.151], 52 months). Neither panel resolves the incremental premium.

The expanded IWB RES estimate through 2022 has t = −2.57 across 17 observed months. Its negative sign reverses after 2022. We used calendar-aware Newey–West errors for monthly spreads and their paired differences. These errors quantify variation within observed months. Missing holding outcomes and selective membership can also affect the means. Subtracting the RES and ASRES rows of the headline table would mix different holding calendars.

## Discrepancies (if any)

- **Earnings timing.** The archive's normal SEC loader discarded form-item numbers. It therefore missed 8-K Item 2.02 filings and could date an earnings event at a later 10-Q or 10-K. The repaired path yielded 64,930 issuer-quarters with an 8-K proxy and 2,040 periodic-filing fallbacks. Changing only that source, keeping capitalization weights and 14 price characteristics fixed, moved ASRES by +0.347 pp on the original IWB snapshot (22 months) and +0.879 pp on QCA (52 months). Both change intervals include zero. A filing date may differ from the first public announcement. [SEC EDGAR](https://www.sec.gov/search-filings/edgar-application-programming-interfaces)
- **Returns at exit.** Our primary runs use split-adjusted price returns. Adding identifiable cash dividends on the same expanded IWB portfolios changed RES by +0.007 pp (38 months) and ASRES by −0.056 pp (32 months). Zero months had every constituent of both legs independently verified for total returns. Missing distributions and delisting proceeds can affect the spread in either direction.
- **Attribution.** Both panels start after US decimalization. Table 9 reports +0.60% per month for ASRES from April 2001 through December 2022, compared with +1.18% over the full period. Our shorter windows still yield negative ASRES means through 2022. Different eligibility rules and incomplete returns leave the causes of the gap unresolved. The paper's pre/post-decimalization comparison and its size results in Table 9 remain open.

## Methodology Issues

IWB uses holdings known at formation and NYSE breakpoints within the eligible holdings. QCA uses a retrospectively liquidity-selected universe and panel-wide breakpoints. Both use a capitalization cap at the observed national NYSE 80th percentile in the weighted comparisons. If a stock already assigned to an extreme quintile lacks a daily holding return, that leg and the monthly spread are missing. This rule protects the formed portfolios from retrospective constituent removal and sharply reduces the IWB holding sample.

A full historical test needs the US CRSP daily and monthly files, including dead securities, distributions, delistings, dated share and exchange attributes, and enough prehistory for the lags. The market-wide denominator is needed for the paper's 0.003% entry and 0.002% exit rules. Compustat announcement dates (RDQ), historical SIC codes and dated CRSP–Compustat links are needed to check the SEC proxies. The paper also uses 151 monthly, security-level Jensen–Kelly–Pedersen characteristics. Finally, aggregate quintile returns and counts from the authors would help check the forecast sign and the last usable 21-day estimation outcome. [Paper](https://www.nber.org/papers/w35840) · [JKP data access](https://jkpfactors.com/data)

## Reliability

The frozen release passed an offline replay from stored inputs. It verified 2,823 file hashes and reproduced 27 comparison tables with relative tolerance 10⁻⁸ and absolute tolerance 10⁻⁹. Portfolio scores were rebuilt from inputs. The updated test suite passed 200 tests with five network-dependent checks excluded. This establishes that the local calculations can be repeated. The authors' historical panel, its security-level signals, and the unrestricted impulse responses still need independent comparison.

## Verdict

**Partially reproduced.** The decomposition gains fit from industries, and the simple residual reversal has the published sign in our pre-2023 overlap. The two available panels do not establish the paper's asymmetric shock response or its incremental ASRES premium. Full empirical reproduction requires the historical universe and returns, the authors' characteristic inputs, and a table-by-table rerun with matched portfolio definitions.
