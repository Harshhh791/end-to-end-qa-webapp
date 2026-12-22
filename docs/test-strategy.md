# Risk-based test strategy

Prioritize loss of submitted feedback, duplicate records and misleading confirmation messages. Treat each as a failure even if the UI looks correct.

| Priority | Risk | How to check |
| --- | --- | --- |
| P0 | Save fails silently | Compare the UI result with the saved record after a controlled failure and retry. |
| P0 | Double submission | Delay the response and activate the button twice. Count matching records. |
| P1 | Invalid or truncated text | Exercise empty, whitespace, boundary and Unicode inputs. |
| P1 | Keyboard access | Complete both success and correction flows without a mouse. |

## Execution order

1. Check the environment and run F01 as a smoke test.
2. Run recovery and duplicate checks F07–F08. Capture the sequence of responses and record counts.
3. Exercise the remaining validation and keyboard paths in the [test plan](test-plan.md).
4. Log defects with the case ID, build, reproduction steps, expected behavior, actual behavior and redacted evidence. Retest fixes on a named build.

## Automation proposal

Automate F01, F03, F05–F08 once a stable build is available. Use unique test data, wait for observable state changes and assert both user-visible feedback and persisted record counts. Keep a manual keyboard and assistive technology review for F09–F10.
