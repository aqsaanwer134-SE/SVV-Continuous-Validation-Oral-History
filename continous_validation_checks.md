# Task 3: Generate Continuous Validation Evidence

Evidence generated and preserved on **every** CI pipeline execution. It is stored as pipeline artifacts, even when the run fails (`if: always()`).

| Evidence required | Information to be recorded |
| --- | --- |
| Validation test results | Number of tests passed and failed (and skipped), total tests, execution time, test names, and the JUnit XML file (`results.xml`) |
| Quality check outcomes | Each quality criterion (functional correctness, reliability, performance, security, maintainability, usability) marked as satisfied or not satisfied, with measured values such as search time and coverage % |
| Failed validation conditions | Name of each failed check, expected vs actual result, error message or stack trace, and the affected quality attribute |
| Software version | Git commit identifier (SHA), branch name, author, and commit timestamp |
| Pipeline execution status | Successful or failed, pipeline run number, start and end time, duration, and the trigger (push or pull request) |
| Validation report | Overall validation summary: total checks, pass/fail counts, criteria satisfied, pipeline status, and links to the stored artifacts |

## Sample Validation Report

| Field | Value |
| --- | --- |
| Commit ID | `a3f9c21` (example) |
| Branch | `feature/publish-permission` |
| Tests passed / failed | 46 / 1 |
| Criteria satisfied | 8 of 10 |
| Failed condition | Missing recording date accepted (Functional correctness) |
| Performance | Search 1.4 s (limit 2 s): satisfied |
| Coverage | 84% (minimum 80%): satisfied |
| Pipeline status | **Failed** |
| Overall result | Not releasable until the failed check is fixed |

## Why This Evidence Matters

- **Traceability:** each result is linked to an exact Git commit.
- **Accountability:** failures show what broke, where, and in which change.
- **Audit trail:** preserved reports prove that validation was done on every change.
- **Release control:** a failed pipeline blocks merging, so unpublished or private interviews are not exposed by faulty code.
