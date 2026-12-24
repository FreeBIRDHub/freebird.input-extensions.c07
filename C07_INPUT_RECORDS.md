# C 07.00.a input records

`CNTRPRTY_OR_ISSR_EXPSR_RSK_EXPSR_DT` holds the figures a bank's credit risk engine has
already calculated. A cell of C 07.00.a selects records by their member codes and sums one
figure. The report is therefore right when the engine delivers one record per exposure and
stage, each carrying only the figures of that stage. Figures of other stages are left empty.

Every record carries `OWN_FUNDS_CALCULATION_COMPONENT` `QX2007`, `PRUDENTIAL_PORTFOLIO`
`QX2000`, its exposure class `EXPSR_CLSS` (`1` is SA: Equity exposures, the only sheet
populated so far), its `TYPE_OF_RISK` (`QX2016` credit risk, `X1` counterparty credit risk;
the total rows select both) and what describes the exposure on the rows it belongs to
(`ACCOUNTING_ITEMS`, `IMPAIRMENT_STATUS`, `RISK_WEIGHTS` and so on).

`RISK_WEIGHTS` is the member of the template's risk weight row, not a percentage. A weight the
template has no row for is delivered as `X55` (other risk weights, row 0280). That is the case
for the transitional equity weights of Article 495a CRR: 160 % and 220 % in 2027, 190 % and
280 % in 2028, 220 % and 340 % in 2029, before the 250 % and 400 % of Article 133 apply.

A counterparty credit risk exposure (`X1`) belongs to the exposure class of the counterparty.
On the Equity sheet rows 0090 to 0130 are therefore normally empty.

| Record | Member codes that mark it | Figures | Columns |
| --- | --- | --- | --- |
| Gross | `TYPE_OF_ADJUSTMENT` `QX2126` | original exposure; value adjustments (negative); `EXPOSURE_VALUE` net of them | 0010, 0030, 0040 |
| Guarantee | `QX2126`, `OWN_FUNDS` `QX2007`, `CRM_EFFECTS_COLLATERAL` `X22`, `ACCOUNTING_ITEMS_USED_AS_COLLATERAL_OR_GUARANTEE_RECEIVED` `QX2039` | `AMOUNT_OF_CRM_SUBSTITUTION_EFFECTS` (negative) | 0050 |
| Credit derivative | `QX2126`, `OWN_FUNDS` `QX2007`, `CRM_EFFECTS_COLLATERAL` `X3`, `TYPE_OF_FINANCIAL_INSTRUMENTS_USED_IN_CREDIT_RISK_MITIGATION` `QX2157` | the same (negative) | 0060 |
| Simple method collateral | `QX2126`, `OWN_FUNDS` `QX2007`, `CRM_EFFECTS_COLLATERAL` `X13`, `CALCULATION_METHOD` `QX2042`, `CLLTRL_RL_TYP` `1` | the same (negative) | 0070 |
| Outflow | `QX2126`, `OWN_FUNDS` `QX2007`, `CRM_EFFECTS_COLLATERAL` `X10`, `FLOWS_DIRECTION` `QX2011` | the covered part (negative), in the obligor's exposure class | 0090 |
| Inflow | as the outflow, with `FLOWS_DIRECTION` `QX2009` | the covered part (positive), in the protection provider's exposure class | 0100 |
| Comprehensive method | `CRM_EFFECTS_COLLATERAL` `X6`, `CLLTRL_RL_TYP` `2` | volatility adjustment to the exposure; Cvam (negative); of which volatility and maturity adjustments | 0120, 0130, 0140 |
| Net | `TYPE_OF_ADJUSTMENT` `QX2127` | `EXPOSURE_VALUE` after substitution; `FULLY_ADJUSTED_EXPOSURE_VALUE_E` | 0110, 0150, 0160 to 0195 |
| Exposure value | `TYPE_OF_ADJUSTMENT` `QX2128` | `EXPOSURE_VALUE` | 0200 |
| RWEA before factors | `TYPE_OF_ADJUSTMENT` `QX2149` | `RISK_WEIGHTED_EXPOSURE_AMOUNT` | 0215 |
| Supporting factor | `REGULATORY_ADJUSTMENTS_INCLUDED_IN_THE_EXPOSURE` `QX2048` or `QX2049` | `ADJUSTMENTS_TO_THE_RISK_WEIGHTED_EXPOSURE_AMOUNT` (negative) | 0216, 0217 |
| RWEA | `TYPE_OF_ADJUSTMENT` `QX2148` (`USE_OF_EXTERNAL_RATINGS` `X7` when rated) | `RISK_WEIGHTED_EXPOSURE_AMOUNT` | 0220, 0230 |

## Substitution

Under substitution (guarantees and credit derivatives, Article 235 CRR; the Financial
Collateral Simple Method, Article 222(3)) the covered part of an exposure takes the risk
weight of the protection provider or of the collateral. It leaves the obligor's exposure
class and arrives in the provider's, or in the class of the collateral. The engine delivers:

- the protection itself, on the obligor's sheet (0050 to 0070);
- an outflow record in the obligor's class and an inflow record in the provider's class,
  of the same amount with opposite signs, also when both classes are the same;
- after substitution, one set of Net, Exposure value and RWEA records for each part the
  exposure was split into, each in the class and at the risk weight it ends in.

The report sums these. It does not derive a flow from the protection, cap protection at the
exposure, or split an exposure: the engine has done that. What the sums assume:

- amounts carry the sign the template reports (reductions negative);
- a figure is delivered once: a record of one stage leaves the figures of other stages empty;
- an inflow or outflow is delivered for the class it belongs to; an inflow from an exposure
  under the IRB approach (Article 235a CRR) has no outflow in these records, so outflows and
  inflows net to zero over all classes only for a bank without such exposures;
- the protection amounts are the adjusted values the engine recognised (Ga after currency and
  maturity mismatch, Articles 233 and 239), before conversion factors: Articles 222(3), 223(4)
  and 235(1) apply protection to 100 % of an off balance sheet item, and the conversion
  factor is applied afterwards (Article 228).

Protection is only recognised where it lowers the risk weighted amount (Article 193(1)). An
inflow into the equity class comes from collateral in shares, which takes 250 % (Article
222(3)); it therefore arises only from exposures with a higher risk weight and is rare.

## Comprehensive method

Under the Financial Collateral Comprehensive Method nothing moves between classes. The
engine delivers Cvam as the amount it recognised, which Article 239(2) caps at the exposure,
so that E* (Article 223(5)) is not negative and 0150 = 0110 + 0120 + 0130 holds.

## Which method the bank uses

The records say it: `CRM_EFFECTS_COLLATERAL` `X13` (with `CALCULATION_METHOD` `QX2042`) is
the Financial Collateral Simple Method, `X6` the Comprehensive Method. Unfunded protection
is always substitution. An institution uses one of the two financial collateral methods
(Article 222(1) CRR; both only for the purposes of Articles 148(1) and 150(1)), so a delivery
with records of both is a finding for the bank to explain, not something the report resolves.

## Checks on a scenario

BirdBench's `utils_infrastructure/c07_release/c07_cells.py` computes every cell of the sheet
from a scenario and checks the template's identities: 0040 = 0010 + 0030,
0110 = 0040 + 0090 + 0100, 0150 = 0110 + 0120 + 0130, 0220 = 0215 + 0216 + 0217, the total
row against the exposure type rows and against the risk weight rows, and the off balance
sheet E* against its breakdown by conversion factor.

On the Equity sheet 0216 and 0217 are empty, because the supporting factors of Articles 501
and 501a CRR apply to retail, corporate and immovable property exposures. On sheets where the
currency mismatch multiplier of Article 123a applies (retail and residential property),
column 0220 also includes it, and 0220 = 0215 + 0216 + 0217 does not hold there.
