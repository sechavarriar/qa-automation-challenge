# Engineering notes

How the suite is built and run, and the criteria behind it.

## Project structure

```
Features/            Gherkin scenarios and all the test data
StepsDefinitions/    Step definitions: they turn Gherkin into operations and assertions
PageObject/Api/      API Objects: endpoints and operations, on top of a shared CrudApi
Utilities/           HTTP client, configuration, logging, JSON Schema contracts, reporting
performance/         k6 scripts, thresholds and results
docs/test-design/    Test case matrices
docs/ai-testing/     Results of the AI failure triage
.claude/             QA rules, skills and agents for the AI-assisted workflow
.github/workflows/   API and performance pipelines
```

## CI/CD

| Trigger | Runs |
|---|---|
| Pull request to `main` or `develop` | Smoke |
| Push to `main` or `develop` | Regression |
| Every night, 6:00 UTC | Regression |
| Manual | Tags, environment and number of processes to choose |

- The report is kept as a build artifact for 30 days, also when tests fail.
- `GOREST_TOKEN` is a GitHub Secret that only the test step receives.
- A new push to a pull request cancels the previous run.
- Email notifications are optional. They need the secrets `MAIL_USERNAME`, `MAIL_PASSWORD` and `MAIL_TO`.
- Performance tests have [their own workflow](../.github/workflows/performance-tests.yml), started by hand. See [performance](performance.md#running-them-in-github-actions).

## Technical decisions

| Decision | Reason |
|---|---|
| The created id is stored in the Cucumber World | Cucumber resets it for each scenario, which makes parallel runs safe |
| Retries only on GET, and only for network errors | A failed assertion or an unexpected status is never retried, and repeating a POST could duplicate data |
| Request bodies are written as text in the feature | Negative cases can send malformed JSON |
| Users created in GoRest are deleted at the end | GoRest does store the data |
| Zero scenarios executed counts as a failure | A mistyped tag must not give a green build |

## Assumptions

Some behaviors are not defined by the documentation of the APIs. These are the criteria used:

- An id that does not exist should return 404, following the HTTP standard.
- Wrong credentials should return 401.
- PATCH returns the `id`, and DELETE returns the deleted resource.
- After a DELETE, the FakeStoreAPI resource still exists, because its documentation says that nothing is really deleted.
