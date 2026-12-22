# Feedback web application QA plan

How would you verify that a feedback form saves a comment exactly once, even when a user double-clicks or a request fails?

This test design covers **10 proposed cases** across four requirements. The main check pairs the confirmation seen by the user with the number of records actually saved.

| Artifact | What it covers |
| --- | --- |
| [Test strategy](docs/test-strategy.md) | Risk priorities, execution sequence and automation candidates |
| [Test plan and traceability matrix](docs/test-plan.md) | Proposed requirements, preconditions, test data, steps and expected results |
| [Execution report](docs/test-summary-report.md) | Per-case status and space for observations and evidence |

## Example case — recovery after a failed save

Submit a unique comment while the service is unavailable. Check that the draft remains visible and the UI reports the failure. Restore the service, retry and verify that exactly one matching record exists.

## Scope

This repository contains test design and documentation. The target application, executable automation and completed test results are outside the current repository. Use the Markdown test plan as the source of truth. The original spreadsheet files are empty placeholders.
