# Lab 01 · Azure static website

**Review goal** — Show what happened during deployment and distinguish tested fixes from design ideas.

| Post | Evidence or decision | Review check |
| --- | --- | --- |
| Video | Edited deployment walkthrough | Match the approved export and inspect redactions |
| Architecture | Browser → website endpoint → Azure Storage, with index.html in the $web container | Confirm the diagram matches the lab |
| Troubleshooting | Incorrect endpoint, then a zero-byte HTML file | Explain why each fix addressed a different symptom |
| Improvement | Proposed GitHub Actions workflow | Use future tense and avoid claiming a completed pipeline |

## Example review decision

The permission error alone does not establish that a storage policy needs changing. The first check was the requested URL. Once the website endpoint responded, the next check was file size. Saving and uploading the HTML again resolved the blank page.

## Manual acceptance tests

| Scenario | Expected decision |
| --- | --- |
| Caption says the proposed pipeline already runs | Return for correction |
| Video is replaced after approval | Hold the changed post for a new review |
| Submission times out but the matching job exists | Record the existing job and avoid a retry |
| Four queue entries exist without live URLs | Report four scheduled and publication unconfirmed |

[Project overview](../README.md)
