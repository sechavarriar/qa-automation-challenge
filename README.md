# API automation with Playwright, Cucumber and k6

[![API Tests](https://github.com/sechavarriar/qa-automation-challenge/actions/workflows/api-tests.yml/badge.svg)](https://github.com/sechavarriar/qa-automation-challenge/actions/workflows/api-tests.yml)

**95 automated scenarios on two public REST APIs found 8 defects in FakeStoreAPI. The tests stay red until the API is fixed: no expected value was changed to make them pass.**

Functional tests for [FakeStoreAPI](https://fakestoreapi.com/) and [GoRest](https://gorest.co.in/) run on every pull request, every push and every night. Load, stress and spike tests with k6 complete the picture.

**[Defects found](#defects-found) · [Performance results](docs/performance.md) · [Contact me on LinkedIn](https://www.linkedin.com/in/sechavarriar/)**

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

## How a failure becomes a defect

![From a red scenario to a documented defect](docs/images/defect-flow.svg)

Every expected value comes from the requirements, the API contract or the HTTP standard, and each case is designed first in a matrix in [`docs/test-design/`](docs/test-design). When the API does not meet it, the scenario is tagged `@bug` and linked to its defect. The smoke and regression runs leave those 27 scenarios out, so **a red build always means a new failure**, and `npm run test:bugs` checks whether any defect has been fixed.

## Coverage

| API | Scenarios | Passing | Failing because of known API defects |
|---|---|---|---|
| FakeStoreAPI (products, carts, users, auth) | 81 | 54 | 27 |
| GoRest (users) | 14 | 14 | 0 |
| **Total** | **95** | **68** | **27** |

Performance, measured locally: `GET /products` keeps a P95 of 209 ms with 50 virtual users, and the GoRest rate limit appears at about 193. [All the results and what they show](docs/performance.md).

## What this project shows

- **Test design before code**, with the source of every expected value written down.
- **Assertions that are never adjusted to the API.** A defect is documented, not hidden.
- **Contract checks** of every response with JSON Schema.
- **Independent scenarios:** the same result with 1, 2 or 4 processes.
- **Sensitive data masked** in logs and reports.
- **Performance with judgment:** thresholds, a stop when the target blocks the test, and a written analysis.

**Built with:** Playwright · Cucumber · TypeScript · k6 · JSON Schema (Ajv) · GitHub Actions

> The scenarios, tags and code comments are written in Spanish.

## Run it

You need Node.js 22 or later and, for the performance tests, [k6](https://grafana.com/docs/k6/latest/set-up/install-k6/).

```bash
git clone https://github.com/sechavarriar/qa-automation-challenge
cd qa-automation-challenge
npm ci
cp .env.example .env   # add a GoRest token for the GoRest scenarios
npm run test:smoke
```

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

The HTML report is saved in `reports/html/index.html`, and `reports/fallos.md` summarizes each failure with its request and response. How the project is organized, the CI and the technical decisions are in the [engineering notes](docs/engineering-notes.md).

## AI-assisted workflow

`.claude/` has two skills and two agents for [Claude Code](https://claude.com/claude-code), which also helped write the code and this README. The tests, the pipeline and k6 do not depend on them and never call an AI service.

| Piece | What it does |
|---|---|
| `disenar-casos` | Designs the test case matrix from the requirements and the contract |
| `escribir-tests` | Turns an approved matrix into features, steps and API Objects |
| `revisor-tests` | Reviews the code against the rules and the matrix, read-only |
| `triage-fallos` | Classifies the failures of a run, read-only |

The flow is: design → **human approval** → write → review → run → triage → **human decision**. The main rule is that the AI cannot change an expected value to make a test pass. All the rules are in [`reglas-qa.md`](.claude/reglas-qa.md), and the triage agent was tested with failures planted on purpose ([results, in Spanish](docs/ai-testing/triage.md)).

## Related projects

- [mobile-automation](https://github.com/sechavarriar/mobile-automation): Android app tests with Appium, Cucumber and an AI workflow
- [stripe-api-automation](https://github.com/sechavarriar/stripe-api-automation): payment API tests against Stripe test mode
- [playwright-ai-reporter](https://github.com/sechavarriar/playwright-ai-reporter): an AI explains why a Playwright test failed
