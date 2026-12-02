# Authorization review: learning from corrections

Original work sample for this fork, not an upstream DocETL feature. These are fictional test fixtures, not measured model results.

| Fictional input | Expected decision | Why |
|---|---|---|
| Requested 12 visits. Approved 4 visits through June 30. | Record 4, not 12; cite “Approved 4 visits”. | The request is not the decision. |
| Amendment: approved 2 additional visits. Original letter unavailable. | Record the increment; flag the total as unknown. | Two additional visits is not a cumulative limit. |
| Approved through June 30. Appeal due July 15. | Record June 30 as authorization expiry. | An appeal deadline is not an authorization end date. |

## Feedback loop
For each disagreement, keep the original prediction, supporting text, reviewer correction and reason. Change the extraction rule only after identifying the error type. Replay old cases to catch regressions; evaluate separately on untouched letters. Track wrong auto-approvals separately from unnecessary referrals: a system that refers everything is not useful even if it never auto-approves incorrectly.

[Six-case companion work sample](https://github.com/ni937/authorization-review-sample)
