# Policy test: [product], [date]

<!--
The test from "Building is free. Complexity isn't.": take five or more real open requests and ask
whether each policy in the strategy says yes, no or nothing to each one.

- Pick real requests from the backlog, not ones chosen to make the policies look good. Mix the
  loud ones with the quiet ones.
- For each request, give every policy a verdict. "yes" or "no" means the policy decides it on its
  own words. "nothing" means it doesn't, even if you can stretch it to.
- Then run: python scripts/triage.py policy-test strategy.md policy-test.md
  It reports policies that decided nothing, requests no policy decides, and requests where two
  policies disagree. The owner decides what to rewrite.
-->

```policy-test
id: PT-000                    # PT-001, PT-002, ...
strategy: ST-000              # the product-strategy block's id
date: YYYY-MM-DD
tested_by: ""                 # who gave the verdicts
requests:                     # at least five real open requests
  - ref: "#000"               # issue number or link
    request: ""               # what was asked for, in a line
    verdicts: {P-01: nothing, P-02: nothing}   # one per policy: "yes", "no" or nothing
    note: ""                  # optional: why, when a verdict was a close call
```
