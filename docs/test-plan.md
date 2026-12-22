# Feedback submission test plan

**Scope** — Verify that a user can submit a comment once, understand validation errors and recover from a failed request. This is a proposed acceptance contract for a feedback form. Confirm it with the application owner before running tests.

## Proposed requirements and traceability

| ID | Acceptance criterion | Cases |
| --- | --- | --- |
| R1 | A valid comment produces one saved record and visible confirmation. | F01, F02 |
| R2 | Blank comments and comments above the configured limit are rejected. | F03–F06 |
| R3 | A failed save preserves the draft and a retry saves one record. | F07, F08 |
| R4 | Keyboard users can submit and locate validation errors. | F09, F10 |

## Preconditions

Use a test build, a staging data store and synthetic comments. Record the build identifier, browser, operating system, test time and configured maximum length L. Confirm how to count saved records and simulate a failed request. If these details are missing, mark affected cases blocked.

## Manual cases

Start each case with a fresh form and a unique test marker where space permits. Compare the record count before and after each attempt.

| ID | Test action | Expected result |
| --- | --- | --- |
| F01 | Enter a short valid comment and submit once. | Confirmation appears and one matching record exists. |
| F02 | Submit a comment containing accents, an apostrophe and a line break. | The stored comment preserves the intended text. |
| F03 | Submit an empty form. | A required-field error appears and no record is created. |
| F04 | Submit only spaces. | The form rejects the blank comment. |
| F05 | Submit exactly L ordinary letters. | One record contains the complete input. |
| F06 | Attempt to enter L+1 letters. | The limit is clear and no oversized record is saved. |
| F07 | Simulate a failed save, then restore service and retry. | The draft survives the failure. Retry saves it once. |
| F08 | Activate submit twice during a slow response. | Only one matching record is saved. |
| F09 | Complete a valid submission using Tab and Enter. | Controls have visible focus and the submission succeeds. |
| F10 | Submit an empty form using the keyboard. | The error is announced or reachable and the field can be corrected. |

## Exit criteria

Run all applicable cases. Resolve or explicitly accept open defects involving data loss, duplicate records or an inaccessible submission path. Attach redacted evidence to the [execution report](test-summary-report.md).
