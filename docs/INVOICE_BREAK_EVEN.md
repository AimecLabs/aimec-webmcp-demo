# Is the invoice pilot worth testing? A break-even worksheet

Use this exercise alongside **Invoice automation** in the [local demo](../README.md). The numbers below are an independent, synthetic scenario. They are deliberately simple enough to audit on paper. They do not describe a customer or the preset defaults.

## Establish the baseline

Two clerks spend eight hours **each** per week matching delivery notes to invoices. At R200 per hour, that is 16 hours or R3,200 of work a week. The [AI ROI Calculator](https://aimec.io/ai-roi-calculator/) asks for the team total in its weekly hours field. Enter 2 people, 16 hours, R200 and 40% for the base case. Multiplying those 16 hours by headcount again would double the estimate.

Before comparing a result with the demo, check whether its fields use per-person or team hours and monthly or yearly costs. Keep this worksheet's assumptions separate from the model's estimates.

## Deduct the work that stays with people

Assume 48 working weeks a year, a recurring cost of R30,000 per year and a once-off setup cost of R12,000. Two hours a week of **additional** checking are needed after automation. Do not deduct those hours twice if your estimate of automation already includes checking.

At a 40% gross automation share:

1. Time removed each week = 16 × 0.40 = 6.4 hours.
2. Time available after extra review = 6.4 − 2 = 4.4 hours.
3. Annual value of capacity = 4.4 × R200 × 48 = R42,240.
4. Value after recurring costs = R42,240 − R30,000 = R12,240.
5. First-year value after setup = R12,240 − R12,000 = **R240**.

If staff remain on the same payroll, released time is capacity. To claim a cash saving you need evidence such as reduced paid overtime. Record where the time actually goes.

## Change just one input

| Gross share | Hours freed per week after review | Annual capacity value | Year one after both costs |
| ---: | ---: | ---: | ---: |
| 25% | 2.0 | R19,200 | −R22,800 |
| 40% | 4.4 | R42,240 | R240 |
| 55% | 6.8 | R65,280 | R23,280 |

Solve for the smallest share that covers the first year:

```text
share = (weekly review hours + (setup + recurring) / (hourly cost × weeks)) / team hours
      = (2 + 42000 / (200 × 48)) / 16
      = 0.3984375
```

That is about **39.84%**. The base case has just 1.5 minutes of weekly headroom (R240 ÷ R200 ÷ 48 × 60). A few extra checks could erase it.

## Turn the result into a pilot question

Run the demo once and write down the operating cost assumed by the Analyst. Substitute that cost, on an annual basis, for R30,000 in the equation. If the estimate includes implementation, split that out before adding setup. Compare the recommendation with your own threshold.

For a small trial, time a batch of synthetic invoices with and without assistance. Count exceptions and corrections. A simple log is enough:

| Batch | Items | Manual minutes | Assisted minutes including review | Corrections | Accepted items |
| --- | ---: | ---: | ---: | ---: | ---: |
| A | | | | | |

Compare batches of similar difficulty. When assisted minutes already include review, compare the observed net time saved directly with the required 4.375 hours per week at the original costs. Keep quality constant. An uncorrected invoice error should never be treated as a saving.
