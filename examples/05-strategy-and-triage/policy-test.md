# Policy test: Tradebook, before Q4 planning

Six open requests from the [Q3 backlog](before.md), tested against the five policies in the [strategy](strategy.md). The loud requests are in, and so are two quiet ones. Fictional, like every example in this repository.

Run it:

```bash
python plugins/feedback-triage/skills/feedback-triage/scripts/triage.py policy-test \
  examples/05-strategy-and-triage/strategy.md examples/05-strategy-and-triage/policy-test.md
```

What it found is in [policy-test-result.md](policy-test-result.md). In short: four of the five policies decide something, P-03 (payment methods) said nothing to all six, nothing in the strategy decides job photos on invoices, and cash cycle first and the person in the truck disagree about deposits.

```policy-test
id: PT-001
strategy: ST-2026H2
date: 2026-10-14
tested_by: Head of Product, Tradebook
requests:
  - ref: "#244"
    request: Send an invoice from a job site with no signal
    verdicts: {P-01: "yes", P-02: "yes", P-03: nothing, P-04: nothing, P-05: nothing}
  - ref: "#221"
    request: Take a deposit before starting a big job
    verdicts: {P-01: "yes", P-02: "no", P-03: nothing, P-04: nothing, P-05: nothing}
    note: Gets money in sooner, but deposits are set up from the office today.
  - ref: "#205"
    request: Dark mode
    verdicts: {P-01: "no", P-02: nothing, P-03: nothing, P-04: nothing, P-05: nothing}
  - ref: "#230"
    request: Two-way QuickBooks Desktop sync
    verdicts: {P-01: nothing, P-02: nothing, P-03: nothing, P-04: "no", P-05: nothing}
  - ref: "#247"
    request: AI estimate builder like a competitor's
    verdicts: {P-01: nothing, P-02: nothing, P-03: nothing, P-04: nothing, P-05: "no"}
  - ref: "#240"
    request: Photos of the finished job on the invoice
    verdicts: {P-01: nothing, P-02: nothing, P-03: nothing, P-04: nothing, P-05: nothing}
    note: Might cut disputes and so get invoices paid sooner, but nobody has shown that yet.
```
