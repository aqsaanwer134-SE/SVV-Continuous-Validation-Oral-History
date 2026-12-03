# SVV-Continuous-Validation-Oral-History

# SVV-Continuous-Validation-Oral-History

**Lab Title:** Continuous Validation Evidence in CI Pipelines
**Role:** Software Quality Validation Engineer
**System:** Digital Oral History Archive

## Overview

The Digital Oral History Archive stores interview recordings, manages publication permissions, and publishes approved interviews to the public. The organization has reported these quality problems:

- Interviews can be published without the interviewee's permission.
- Private interviews may appear in public search results.
- Incomplete interview information is accepted.
- Searching a large number of interviews is too slow.
- Some code changes introduce unexpected failures.

This repository defines **continuous software quality validation**: every time developers push changes, a CI pipeline runs automated quality checks and preserves evidence of the results.

## Repository Contents

| File | Description |
| --- | --- |
| `README.md` | Project overview and structure |
| `Task1_Validation_Criteria.md` | Measurable software quality criteria |
| `Task2_Automated_Validation_Checks.md` | Automated checks with expected/actual results and Pass/Fail |
| `Task3_Continuous_Validation_Evidence.md` | Evidence generated and preserved on every pipeline run |

## Pipeline Flow

```
Developer push / pull request
        |
        v
CI pipeline triggered (e.g. GitHub Actions)
        |
        v
Build -> Unit tests -> Integration tests -> Security checks -> Performance test -> Static analysis
        |
        v
Evidence generated: test results, quality outcomes, failed conditions, commit ID, status, report
        |
        v
Pipeline PASS (merge allowed)  or  FAIL (merge blocked)
```

## Quality Gate Rule

A pipeline run is **successful only if all validation checks pass**. Any failed check marks the pipeline as failed and blocks the merge.

## Note

The "Actual result" values in Task 2 are taken from a sample pipeline run, to show how results are recorded. In a real project they are produced automatically on each execution.
