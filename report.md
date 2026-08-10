# Fed Rate Decisions and Emerging-Market Currency Response

## Summary

This project asks whether Fed policy-rate decisions move emerging-market
(EM) currencies in the days immediately after the announcement, and whether
EM currencies react more strongly than the broad US dollar (DXY). Using a
short event window around every rate-change decision from 2015 to 2025, I
measured the cumulative currency return following each hike and each cut for
four EM currencies (BRL, ZAR, INR, MXN), an equal-weighted EM basket, and
DXY.

The main finding is a cautious one. At the individual-currency level, almost
nothing is statistically significant once the number of tests is taken into
account. The EM basket shows a nominally significant reaction to both hikes
and cuts, but in the **opposite direction** to standard theory, and this
result does not survive a correction for multiple comparisons. DXY shows no
reliable reaction at all. Taken together, the evidence is best read as a weak
signal rather than strong proof: Fed decisions do not appear to move these
currencies in a clean, theory-consistent way over the decision-day window,
which is most consistent with the idea that rate decisions are largely priced
in before they are announced.

## Motivation

When the Fed raises rates, standard reasoning says capital is drawn toward
US assets, the dollar strengthens, and EM currencies weaken; when the Fed
cuts, the reverse should hold. A natural question for anyone thinking about
EM risk is whether this actually shows up in the data around decisions, and
whether some EM currencies are more sensitive than others. Comparing the EM
response to DXY adds a second layer: it tests not just "do EM currencies
move?" but "do they move more than the dollar index itself?" — a rough proxy
for EM fragility.

## Data & Methodology

Fed policy dates were taken from the FRED series `DFEDTARU` (the upper limit
of the federal funds target range), which is the rate that changes only when
the Fed makes a decision, rather than the noisy effective rate. Taking the
first difference of this series isolates the dates on which the rate actually
changed, and the sign of the change separates hikes from cuts. Because
`DFEDTARU` records the date the new rate takes effect — typically one day
after the announcement — each date was shifted back by one day to line up
with the announcement itself. This yields 20 hikes and 11 cuts over the
sample.

Currency and dollar-index data came from Yahoo Finance: USD/BRL, USD/ZAR,
USD/INR, USD/MXN, and DXY. The Turkish lira was deliberately excluded,
because its persistent structural depreciation would dominate any short-term
event effect. For the same reason, the analysis measures **short-window
returns** rather than long-run price levels: an exploratory chart of price
levels over the full sample confirmed that long-run trends completely swamp
any few-day event effect, which is why the analysis moved to event-window
returns.

For each event, I computed the cumulative return over a **3-day window**
beginning on the decision day itself (decision day plus the following two
trading days). The decision day was included deliberately — unlike the
volatility event studies in my other projects — because the market reacts on
the same day the Fed announces. Cumulative return was approximated as the sum
of daily returns over the window, which is effectively identical to compound
return at this scale. Note the currency convention: a rise in USD/BRL means
the real has **weakened**, and a rise in DXY means the dollar has
**strengthened** — both point the same way (dollar strength), so a positive
number is a weakening EM currency.

For each currency and direction, the window returns across all events were
collected into a sample, and a one-sample t-test (`ttest_1samp` against zero)
was used to ask whether the average post-event return differs from zero. The
EM basket was formed by averaging the four currencies' returns event by
event, and DXY was run through the identical procedure for comparison.

## Findings

Individual currencies, hikes (mean return, then p-value):

| Currency | Post-hike mean | p-value |
|---|---|---|
| MXN | -0.79% | 0.011 |
| ZAR | -0.64% | 0.093 |
| BRL | -0.39% | 0.206 |
| INR | -0.18% | 0.384 |

Individual currencies, cuts:

| Currency | Post-cut mean | p-value |
|---|---|---|
| BRL | +1.27% | 0.084 |
| ZAR | +1.21% | 0.061 |
| MXN | +0.94% | 0.211 |
| INR | +0.26% | 0.340 |

Every hike mean is negative and every cut mean is positive — a consistent
pattern, but one that runs **opposite** to the textbook prediction (a hike
"should" weaken EM currencies, producing a positive USD/xxx return). Only one
individual result, MXN after hikes, is significant at the conventional 5%
level; the rest are either borderline or clearly null.

Aggregating into the EM basket sharpens the picture:

| | Mean | p-value |
|---|---|---|
| EM basket, post-hike | -0.50% | 0.038 |
| EM basket, post-cut | +0.92% | 0.045 |
| DXY, post-hike | +0.16% | 0.601 |
| DXY, post-cut | +0.45% | 0.334 |

The basket is nominally significant for both directions, while DXY is not
significant for either. On its face this supports the idea that EM currencies
react more than the dollar index — DXY barely moves around decisions, while
the EM basket moves more. But the basket's direction is still the reverse of
theory.

Ranking the currencies by their post-hike response (most negative first):
MXN, then ZAR, BRL, and INR. This is a descriptive ordering only, not a
statistical hierarchy — apart from MXN, the individual differences are inside
the noise, so the ranking should be read as "what happened in this sample,"
not "which currency is reliably most reactive."

## Interpretation & Limitations

Three things need to be said plainly before drawing any conclusion.

First, this analysis runs a large number of tests — four currencies in two
directions, plus the basket and DXY, roughly ten in total. With that many
tests, the chance of at least one crossing the 5% threshold by luck alone is
substantial. A simple Bonferroni correction (dividing the threshold by the
number of tests, giving roughly 0.005) removes every significant result here,
including the basket. So the honest reading of the "significant" basket
result is that it is nominal only and does not survive correction.

Second, the observations are not independent, in two ways. The four
currencies co-move — they are all driven partly by the same underlying dollar
factor — so the basket contains less independent information than its four
components suggest. And the events themselves cluster: eight of the twenty
hikes fall in 2022 alone, all part of one tightening cycle. A t-test assumes
independent observations, so its p-values here are likely more optimistic
than the true uncertainty warrants.

Third, and most interesting, the pattern is consistently the reverse of
theory. Rather than forcing a story onto this, the most defensible
explanation is that Fed decisions are largely **priced in** before the
announcement. Markets anticipate the Fed's move well in advance, so by the
decision day the rate change itself is no longer a surprise; what moves the
currency on the day is whether the decision came in softer or harder than
expected, not the direction of the change. This would explain why the
decision-day window shows no clean, theory-consistent effect.

Other limitations reinforce caution. The sample is short — the Fed held rates
at zero from 2008 to late 2015, so there are no events in the first years of
the data — and the per-direction samples (20 hikes, 11 cuts) are small,
leaving limited power to detect a real effect. The EM basket is equal-weighted
across only four currencies, so results may reflect the specific choices
rather than EM currencies in general. The March 2020 emergency inter-meeting
cuts are included; they were unusual, and excluding them is a defensible
alternative.

Overall, the project's honest conclusion is not "the Fed moves EM currencies
in the opposite direction," but rather "no reliable, theory-consistent effect
is detectable in the decision-day window, and what nominal signal appears does
not survive correction." The one durable observation is the contrast with
DXY: the dollar index does not react to decisions while EM currencies move
somewhat more, which is at least consistent with EM currencies being more
sensitive — a direction worth exploring with a surprise-based measure (actual
vs expected rate change) in future work.