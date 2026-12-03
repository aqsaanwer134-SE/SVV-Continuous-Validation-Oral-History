# Task 1: Define Software Quality Validation Criteria

Measurable quality criteria for the Digital Oral History Archive.

| Quality attribute | Validation criterion | Expected result |
| --- | --- | --- |
| Functional correctness | Publishing an interview is attempted when the interviewee's publication permission is **not** recorded as granted. | The system rejects the request, the interview stays unpublished, and an error message is returned. |
| Functional correctness | Publishing an interview is attempted when permission **is** granted and all mandatory fields are filled. | The interview is published, with status "Published", and appears in public search. |
| Functional correctness | An interview record is submitted with a missing mandatory field (title, interviewee name, recording date, or recording file). | The record is rejected with a validation error naming the missing field; nothing is saved. |
| Reliability | The full automated test suite is executed on every code change (regression testing). | 100% of existing tests pass; no previously working feature fails after the change. |
| Reliability | The system is given an invalid or corrupted recording file at upload. | The upload is rejected gracefully with a clear message and no crash or data corruption. |
| Performance | A keyword search is run against a data set of 10,000 interview records. | Results are returned in 2 seconds or less. |
| Security | A search is made as an unauthenticated public user while private/unpublished interviews exist. | Only published interviews appear; 0 private interviews are exposed in the results. |
| Security | A non-administrator user tries to publish, edit, or delete an interview. | The action is denied (HTTP 403 or equivalent) and the interview is unchanged. |
| Maintainability | Static code analysis and code coverage are measured on each build. | Test coverage is at least 80%, there are 0 critical code-quality issues, and the linter finds no errors. |
| Usability | The interview submission form is given invalid input. | Each error message identifies the problem and the affected field in plain language. |

## Coverage of the Reported Problems

| Reported problem | Criteria addressing it |
| --- | --- |
| Published without permission | Functional correctness (permission check) |
| Private interviews in public search | Security (public search visibility) |
| Incomplete information accepted | Functional correctness (mandatory fields) |
| Slow search | Performance (search time) |
| Unexpected failures from code changes | Reliability (regression), Maintainability |
