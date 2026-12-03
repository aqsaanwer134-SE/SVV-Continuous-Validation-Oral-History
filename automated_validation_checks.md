# Task 2: Develop Automated Validation Checks

Each check runs automatically in the CI pipeline on every push or pull request. The results below are from a **sample pipeline run**.

| Quality attribute | Automated validation check | Expected result | Actual result | Pass/Fail |
| --- | --- | --- | --- | --- |
| Functional correctness | Unit test `test_publish_without_permission_rejected`: call publish on an interview with permission = false | Publish is rejected; status stays "Unpublished"; error returned | Publish rejected; status stayed "Unpublished"; error returned | Pass |
| Functional correctness | Unit test `test_publish_with_permission_succeeds`: publish an interview with permission = true and complete data | Status becomes "Published" and the interview is searchable | Status became "Published"; interview searchable | Pass |
| Functional correctness | Unit test `test_missing_mandatory_fields_rejected`: submit records each missing title, interviewee, date, or recording | Each submission is rejected with a field-specific error; nothing is saved | 3 of 4 submissions rejected; the record with a missing recording date was saved | Fail |
| Reliability | Regression suite: run all unit and integration tests with `pytest` | 100% of tests pass | 46 of 47 tests passed (the failure is the check above) | Fail |
| Reliability | Integration test `test_corrupted_file_upload`: upload a corrupted audio file | Upload rejected gracefully; no crash; nothing stored | Upload rejected with a clear message; no crash | Pass |
| Performance | Load test `test_search_10k_records`: seed 10,000 records and time a keyword search | Response time is 2 s or less | Response time 1.4 s | Pass |
| Security | Integration test `test_public_search_hides_private`: seed 20 private and 20 published interviews, search as a public user | 0 private interviews returned; only the 20 published ones | 0 private returned; 20 published returned | Pass |
| Security | Authorization test `test_non_admin_cannot_publish`: attempt publish/edit/delete as a regular user | HTTP 403; interview unchanged | HTTP 403; interview unchanged | Pass |
| Maintainability | Static analysis: run `flake8` and `pytest --cov` with a minimum coverage threshold | 0 lint errors; coverage 80% or more | 0 lint errors; coverage 84% | Pass |
| Usability | Form validation test `test_error_messages_clear`: submit invalid input and inspect the messages | Each message names the field and the problem | All messages named the field and the problem | Pass |

## Sample Run Summary

- Checks executed: 10
- Passed: 8
- Failed: 2 (missing-field validation and the regression suite that includes it)
- Pipeline status: **FAILED** (merge blocked until the missing-date validation defect is fixed)

## Example CI Workflow (`.github/workflows/validation.yml`)

```yaml
name: Continuous Validation
on: [push, pull_request]
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements.txt pytest pytest-cov flake8
      - run: flake8 .
      - run: pytest --cov=app --cov-fail-under=80 --junitxml=results.xml
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: validation-evidence
          path: |
            results.xml
            coverage.xml
```
