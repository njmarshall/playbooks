# Load Testing Guide

> API load testing — tools, metrics, strategies, and CI integration.
> Built from real experience with Gatling at Dalet and JMeter at Indeed.

---

## Why Load Testing Matters

```
An API that handles 1 user fine may fail at 1000.
A healthcare claims API that times out under load
means patients wait longer for treatment approvals.
An insurance quote API that crashes on Monday morning
means lost revenue and angry customers.

Load testing finds these problems before production does.
```

---

## The Four Types of Load Tests

### 1. Load Test (normal operations)
```
Question: "Can we handle expected peak traffic?"
How: ramp to expected max users, hold for 30 minutes
Pass criteria: p95 < SLA, error rate < 1%
When to run: before every major release
```

### 2. Stress Test (find the breaking point)
```
Question: "Where does it break?"
How: keep increasing users until API fails
Value: know your limits before production does
When to run: quarterly or before major events
```

### 3. Spike Test (sudden surge)
```
Question: "What happens at Black Friday?"
How: jump from 10 to 1000 users instantly
Value: does system recover gracefully?
When to run: before known traffic events
```

### 4. Soak/Endurance Test (long duration)
```
Question: "Does it leak memory over 8 hours?"
How: normal load for 8-24 hours
Value: catches slow resource leaks
When to run: monthly in staging
```

---

## Key Metrics — Memorize These

```
Response Time Percentiles:
  p50  → half of requests faster than this (median)
  p95  → 95% of requests faster ← MOST IMPORTANT
  p99  → 99% of requests faster
  max  → slowest single request

Typical SLAs:
  Healthcare API:  p95 < 500ms
  Payment API:     p95 < 200ms
  Search API:      p95 < 1000ms

Throughput:
  Requests per second (RPS)
  Transactions per second (TPS)
  Higher = better capacity

Error Rate:
  % of requests that fail
  Target: < 1% under normal load
  Alert: > 2%
  Critical: > 5%

Concurrency:
  Virtual users (VUsers) running simultaneously
  100 VUsers × 2 req/sec each = 200 RPS
```

---

## Tools Comparison

| Tool | Language | Best For | Learning Curve |
|---|---|---|---|
| **Gatling** | Scala/DSL | Code-based, CI/CD | Medium |
| **JMeter** | GUI + XML | Enterprise, GUI | Low |
| **k6** | JavaScript | Modern, cloud | Low-Medium |
| **Locust** | Python | Python teams | Low |

---

## Gatling — Code-Based Load Testing

### Basic Simulation
```scala
import io.gatling.core.Predef._
import io.gatling.http.Predef._
import scala.concurrent.duration._

class PetStoreLoadTest extends Simulation {

  val httpConf = http
    .baseUrl("https://petstore.swagger.io/v2")
    .acceptHeader("application/json")
    .contentTypeHeader("application/json")

  val getPetScenario = scenario("Get Pet by ID")
    .exec(
      http("GET /pet/1")
        .get("/pet/1")
        .check(status.is(200))
        .check(responseTimeInMillis.lt(500))
    )

  setUp(
    getPetScenario.inject(
      rampUsers(50).during(30.seconds),
      constantUsersPerSec(50).during(2.minutes)
    )
  ).assertions(
    global.responseTime.percentile(95).lt(500),
    global.failedRequests.percent.lt(1)
  )
}
```

### Run Gatling
```bash
# Maven plugin
mvn gatling:test

# Direct
./bin/gatling.sh -s PetStoreLoadTest

# With custom properties
mvn gatling:test \
  -Dgatling.simulationClass=PetStoreLoadTest \
  -Dusers=100 \
  -Dduration=300
```

---

## JMeter — GUI-Based Load Testing

### Test Plan Structure
```
Thread Group
  → Number of Threads: 100
  → Ramp-Up Period: 30 seconds
  → Loop Count: 10

  HTTP Request Sampler
  → Protocol: https
  → Server: petstore.swagger.io
  → Path: /v2/pet/1
  → Method: GET

  Response Assertion
  → Response Code: 200

  Constant Timer
  → Thread Delay: 1000ms

Listeners
  → Summary Report
  → Response Time Graph
  → Aggregate Report (shows p95, p99)
```

### Run JMeter from CLI (for CI)
```bash
jmeter -n \
  -t petstore-load-test.jmx \
  -l results.jtl \
  -e -o reports/
```

---

## k6 — Modern JavaScript Load Testing

### Basic Script
```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '30s', target: 50  },  // ramp up
    { duration: '2m',  target: 50  },  // hold
    { duration: '30s', target: 0   },  // ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'], // p95 < 500ms
    http_req_failed:   ['rate<0.01'], // error rate < 1%
  },
};

export default function () {
  const res = http.get('https://petstore.swagger.io/v2/pet/1');
  check(res, {
    'status is 200': (r) => r.status === 200,
    'response time < 500ms': (r) => r.timings.duration < 500,
  });
  sleep(1);
}
```

### Run k6
```bash
k6 run petstore-load-test.js
k6 run --vus 100 --duration 5m petstore-load-test.js
```

---

## CI/CD Integration

### GitHub Actions + Gatling
```yaml
performance:
  needs: test
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v3
    - name: Run Gatling load test
      run: mvn gatling:test -pl load-tests
    - name: Upload Gatling report
      uses: actions/upload-artifact@v3
      with:
        name: gatling-report
        path: load-tests/target/gatling/
    - name: Check performance regression
      run: |
        P95=$(cat load-tests/target/gatling/*/simulation.log | grep p95)
        if [ "$P95" -gt 500 ]; then
          echo "p95 exceeded 500ms SLA"
          exit 1
        fi
```

---

## Performance Baseline Strategy

```
Step 1 — Establish baseline:
  Run load test on current stable version
  Record p50, p95, p99 for each key endpoint
  Save to performance-baseline.json

Step 2 — Compare on new build:
  Run same load test on staging
  Compare to baseline

Step 3 — Evaluate delta:
  p95 within 10%  → PASS ✅
  p95 10-20% worse → WARN ⚠️ (investigate)
  p95 >20% worse  → FAIL ❌ (block release)

Step 4 — AI enhancement:
  Feed historical data to LLM
  Predict degradation trends proactively
  "p95 will exceed SLA in 3 weeks at current trajectory"
```

---

## Interview Answer — Load Testing

```
"How do you approach API load testing?"

Answer:
"I use Gatling for code-based load tests in CI
and JMeter for GUI-based analysis — I have used
both at Dalet for Spark pipeline performance testing.

My approach has three phases:

First, establish baseline — what is normal
response time at expected concurrency?

Second, load test — ramp to peak concurrency
and measure p95 response time, throughput,
and error rate. My pass criteria: p95 < 500ms,
error rate < 1%.

Third, stress test — push beyond normal limits
to find the breaking point and verify the system
degrades gracefully rather than catastrophically.

For AI integration I feed Datadog APM metrics
into an LLM to detect degradation patterns
before they breach SLA — proactive not reactive."
```
