# Policy test PT-001: Tradebook

**Strategy:** ST-2026H2. **Requests tested:** 6. **Date:** 2026-10-14.

**Findings:** 1 of 5 policies says nothing to any request; 1 of 6 requests that no policy decides; 1 request where two policies disagree.

| Request | P-01 | P-02 | P-03 | P-04 | P-05 |
|---|---|---|---|---|---|
| #244 Send an invoice from a job site with no signal | yes | yes | nothing | nothing | nothing |
| #221 Take a deposit before starting a big job | yes | no | nothing | nothing | nothing |
| #205 Dark mode | no | nothing | nothing | nothing | nothing |
| #230 Two-way QuickBooks Desktop sync | nothing | nothing | nothing | no | nothing |
| #247 AI estimate builder like a competitor's | nothing | nothing | nothing | nothing | no |
| #240 Photos of the finished job on the invoice | nothing | nothing | nothing | nothing | nothing |
| **Decided** | 3 of 6 | 2 of 6 | 0 of 6 | 1 of 6 | 1 of 6 |

## Policies that decided nothing

- **P-03:** Payment methods follow what contractors' customers already use; we add a method only when target accounts' customers ask to pay that way. Its own example is "No to accepting crypto payments (#251)". If no open request looks like that, it may be decoration: rewrite it so it decides real requests, or drop it.

## Requests no policy decides

Each is a policy gap. Ask the owner for the missing policy, or rule on it with `policy: none`.

- #240 Photos of the finished job on the invoice

## Requests where policies disagree

Say which policy wins, in the order of the policies or in the policy itself.

- #221 Take a deposit before starting a big job: yes from P-01, no from P-02
