# API automation with Playwright, Cucumber and k6

[![API Tests](https://github.com/sechavarriar/api-automation-playwright-k6/actions/workflows/api-tests.yml/badge.svg)](https://github.com/sechavarriar/api-automation-playwright-k6/actions/workflows/api-tests.yml)

Functional and performance tests for two public REST APIs, [FakeStoreAPI](https://fakestoreapi.com/) and [GoRest](https://gorest.co.in/), running in GitHub Actions on every pull request, on every push and every night.

**Stack:** Playwright · Cucumber · TypeScript · k6 · JSON Schema (Ajv) · GitHub Actions

> The scenarios, tags and code comments are written in Spanish.

## What this project shows

- **Test design before code.** Every case comes from a matrix in [`docs/test-design/`](docs/test-design) that records where its expected value comes from.
- **Assertions that are never adjusted to the API.** Expected values come from the requirements, the API contract or the HTTP standard. When the API does not meet them, the scenario stays red and is documented as a defect.
- **Independent scenarios.** No state is shared, so the suite gives the same result with 1, 2 or 4 processes.
- **Contract validation** of API responses with JSON Schema.
- **Sensitive data masked** in logs and reports.
- **Performance tests with thresholds:** load, stress and spike, with a written analysis of the results.

## Coverage

| API | Scenarios | Passing | Failing because of known API defects |
|---|---|---|---|
| FakeStoreAPI (products, carts, users, auth) | 81 | 54 | 27 |
| GoRest (users) | 14 | 14 | 0 |
| **Total** | **95** | **68** | **27** |

The 27 failing scenarios are tagged `@bug`. The smoke and regression runs exclude them, so a red build always means a new failure. `npm run test:bugs` runs only those 27, to check whether any defect has been fixed.

## Defects found

| Id | Resource | Behavior | Expected | Received | Cases |
|---|---|---|---|---|---|
| FS-01 | products, carts, users | Get an id that does not exist | 404 | 200, empty or `null` | 4 |
| FS-02 | products | Get a non-numeric id | 400 | 200, empty | 1 |
| FS-03 | products, carts, users | Create with a body that breaks the contract | 400 | 201 | 8 |
| FS-04 | products, carts, users | Update an id that does not exist | 404 | 200 | 6 |
| FS-05 | products, carts, users | Delete an id that does not exist | 404 | 200 | 3 |
| FS-06 | auth | Valid login | 200 (OpenAPI) | 201 | 2 |
| FS-07 | users | Create a user | The created user | Only `{"id": 11}` | 1 |
| FS-08 | users | Update a user | Response with `id` | No `id` | 2 |

Each case also has a `@defecto-FS-nn` tag that links it to its defect. In addition, `GET /users` returns passwords in plain text. The contract includes them, so there is no test for it, but it would be a serious problem in a real product.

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

## Run locally

**Requirements:** Node.js 22 or later and, for the performance tests, [k6](https://grafana.com/docs/k6/latest/set-up/install-k6/).

```bash
npm ci
cp .env.example .env
npm run test:smoke
```

Set `GOREST_TOKEN` in `.env` with a GoRest token that has access to v2. FakeStoreAPI needs no token.

| Command | Runs |
|---|---|
| `npm test` | Every scenario, including the known defects |
| `npm run test:smoke` | The critical path of each resource |
| `npm run test:regression` | The full regression, without known defects |
| `npm run test:bugs` | Only the known defects |
| `npm run test:fakestore` / `npm run test:gorest` | One API |
| `npm test -- --tags "@carts and @negativo" --parallel 2` | Any tag filter, in parallel |
| `npm run perf:load` / `perf:stress` / `perf:spike` | Performance tests |
| `npm run typecheck` | TypeScript type check |

The HTML report is saved in `reports/html/index.html`. A readable summary of the failures, `reports/fallos.md`, includes the request and response of each call.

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
- Performance tests have [their own workflow](.github/workflows/performance-tests.yml): started by hand, plus the load test every Sunday.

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

## Performance results

Local run on November 24, 2026, with k6 2.4.0 on a single load generator and a home network. Each test ran once, so these numbers are a reference and not a baseline. The data is in [`performance/results/`](performance/results).

### Load: `GET /products` (FakeStoreAPI), 50 virtual users

| Metric | Threshold | Result |
|---|---|---|
| Response time, P95 | < 500 ms | 209 ms ✅ |
| Throughput | > 25 req/s | 31.8 req/s ✅ |
| Error rate | < 1% | 0% ✅ |
| Checks | > 99% | 99.77% ✅ |

### Stress: `POST /users` (GoRest), up to 200 virtual users

| Phase | Virtual users | P95 | Error rate | Under 5%? |
|---|---|---|---|---|
| 1 | 0 → 50 | 975 ms | 0% | ✅ |
| 2 | 50 → 100 | 430 ms | 0% | ✅ |
| 3 | 100 → 200 | 426 ms | 5.5% | ❌ |

The limit found is the GoRest rate limit: 429 responses start at about 193 virtual users, with no 5xx and no loss of speed. This is the request limit per token, **not the capacity of the server**. GoRest's terms do not allow trying to saturate the service, so the test stops by itself if server errors or requests without a response go over 10%.

### Spike: `GET /products` (FakeStoreAPI), 10 → 100 → 10 virtual users

| Phase | Virtual users | P95 | Threshold |
|---|---|---|---|
| Base | 10 | 196 ms | < 500 ms ✅ |
| Spike | 100 | 236 ms | < 1000 ms ✅ |
| Recovery | 10 | 195 ms | < 500 ms ✅ |

### What the results show

- **No server saturation was found.** The median response time stayed stable in the three tests.
- **Error rate comes first.** In GitHub Actions, Cloudflare's anti-bot filter blocked k6 on FakeStoreAPI: the P95 was 44 ms, which looks excellent, with 100% errors. The tests now check access first and stop if they are blocked, and the valid results are the local ones.
- **Totals can hide a limit.** The stress test ended with 3.25% errors overall, but its last 10 seconds reached 28.3%.

## AI-assisted workflow

`.claude/` has two skills and two agents for [Claude Code](https://claude.com/claude-code), which also helped write the code and this README. The tests, the pipeline and k6 do not depend on them and never call an AI service.

| Piece | What it does |
|---|---|
| `disenar-casos` | Designs the test case matrix from the requirements and the contract |
| `escribir-tests` | Turns an approved matrix into features, steps and API Objects |
| `revisor-tests` | Reviews the code against the rules and the matrix, read-only |
| `triage-fallos` | Classifies the failures of a run, read-only |

The flow is: design → **human approval** → write → review → run → triage → **human decision**. The main rule is that the AI cannot change an expected value to make a test pass. All the rules are in [`reglas-qa.md`](.claude/reglas-qa.md), and the triage agent was tested with failures planted on purpose ([results, in Spanish](docs/ai-testing/triage.md)).
