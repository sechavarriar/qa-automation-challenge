# Performance results

Local run on November 24, 2026, with k6 2.4.0 on a single load generator and a home network. Each test ran once, so these numbers are a reference and not a baseline. The data is in [`performance/results/`](../performance/results).

## Load: `GET /products` (FakeStoreAPI), 50 virtual users

| Metric | Threshold | Result |
|---|---|---|
| Response time, P95 | < 500 ms | 209 ms ✅ |
| Throughput | > 25 req/s | 31.8 req/s ✅ |
| Error rate | < 1% | 0% ✅ |
| Checks | > 99% | 99.77% ✅ |

## Stress: `POST /users` (GoRest), up to 200 virtual users

| Phase | Virtual users | P95 | Error rate | Under 5%? |
|---|---|---|---|---|
| 1 | 0 → 50 | 975 ms | 0% | ✅ |
| 2 | 50 → 100 | 430 ms | 0% | ✅ |
| 3 | 100 → 200 | 426 ms | 5.5% | ❌ |

The limit found is the GoRest rate limit: 429 responses start at about 193 virtual users, with no 5xx and no loss of speed. This is the request limit per token, **not the capacity of the server**. GoRest's terms do not allow trying to saturate the service, so the test stops by itself if server errors or requests without a response go over 10%.

## Spike: `GET /products` (FakeStoreAPI), 10 → 100 → 10 virtual users

| Phase | Virtual users | P95 | Threshold |
|---|---|---|---|
| Base | 10 | 196 ms | < 500 ms ✅ |
| Spike | 100 | 236 ms | < 1000 ms ✅ |
| Recovery | 10 | 195 ms | < 500 ms ✅ |

## What the results show

- **No server saturation was found.** The median response time stayed stable in the three tests.
- **Error rate comes first.** In GitHub Actions, Cloudflare's anti-bot filter blocked k6 on FakeStoreAPI: the P95 was 44 ms, which looks excellent, with 100% errors. The tests now check access first and stop if they are blocked, and the valid results are the local ones.
- **Totals can hide a limit.** The stress test ended with 3.25% errors overall, but its last 10 seconds reached 28.3%.

## Running them in GitHub Actions

Cloudflare blocks k6 on FakeStoreAPI from GitHub's runners (403 with a JavaScript challenge), so the load and spike tests only give results when run locally. The [performance workflow](../.github/workflows/performance-tests.yml) is started by hand: when it is blocked, it ends with a warning instead of a failure, because a block is not a performance result. The stress test against GoRest does run there.
