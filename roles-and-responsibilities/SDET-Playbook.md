# SDET Playbook — Staff & Principal Level Knowledge

> **Author:** Neil J. Marshall — Senior SDET | AI Test Automation Architect
> **Purpose:** The knowledge that senior engineers carry in their heads —
> now written down. Built from real interview experience and architect-level
> thinking developed across Microsoft, Salesforce, Indeed, and Finix.
>
> *"For decades the most valuable engineering knowledge has been shared
> in conference hallways, podcasts, and lunch conversations.
> This playbook makes that knowledge accessible to everyone."*

---

## Table of Contents

1. [Building AI Test Automation from Scratch](#1-building-ai-test-automation-from-scratch)
2. [Release and Deployment Validation](#2-release-and-deployment-validation)
3. [Version to Version Planning](#3-version-to-version-planning)
4. [CI/CD Architecture and Design](#4-cicd-architecture-and-design)
5. [Working with QA Manager and Stakeholders](#5-working-with-qa-manager-and-stakeholders)
6. [AI-Powered Testing Responsibilities](#6-ai-powered-testing-responsibilities)
7. [Load and Performance Testing](#7-load-and-performance-testing)
8. [4xx and 5xx — AI Remediation Strategy](#8-4xx-and-5xx--ai-remediation-strategy)
9. [Interview Answers — Staff/Principal Level](#9-interview-answers--staffprincipal-level)
10. [Wisdom from Staff and Principal SDET](#10-wisdom-from-staff-and-principal-sdet)

---

## 1. Building AI Test Automation from Scratch

### The First Question to Ask

> **"What broke in production last month?"**
> Test that first. Nothing else matters more.

### Day 1-30 — Listen Before You Build

```
Week 1 — Understand the system:
  Talk to developers:
    → What APIs exist? Get the OpenAPI specs.
    → What services talk to each other?
    → What breaks most often?

  Talk to product managers:
    → What are the critical user workflows?
    → What would cost the most if it broke?
    → What is the release cadence?

  Talk to QA manager:
    → What is currently tested?
    → What is NOT tested?
    → What is the biggest quality pain point?

  Read everything:
    → Existing test suite (if any)
    → OpenAPI/Swagger specs
    → Incident postmortems (what broke before?)
    → Architecture diagrams

Week 2 — Assess and prioritize:
  Create a risk matrix:
    HIGH risk + LOW coverage = test this FIRST
    HIGH risk + HIGH coverage = maintain carefully
    LOW risk + LOW coverage  = backlog
    LOW risk + HIGH coverage = candidate for deletion

Week 3-4 — Propose the framework:
  One-page testing strategy document:
    → Shared library design
    → Industry/domain capstone structure
    → CI/CD integration plan
    → Reporting approach
    → Timeline and milestones
```

### Framework Design Decisions

```
Decision 1: Language
  Java  → enterprise, Spring-heavy companies
  Python → healthcare, data engineering, ML companies
  Both  → maximum versatility (your approach)

Decision 2: Test runner
  TestNG → parallel execution, data-driven, enterprise
  JUnit  → Spring Boot, developer-written tests
  pytest → Python, simple, powerful fixtures

Decision 3: HTTP client
  RestAssured → dedicated QA teams, fluent API
  Spring WebTestClient → Spring Boot applications
  requests (Python) → lightweight, flexible

Decision 4: Mock server
  WireMock → Java, deterministic, contract testing
  responses (Python) → lightweight Python mocking
  Pact → consumer-driven contract testing

Decision 5: Reporting
  Allure → beautiful, attachments, hierarchy
  HTML reports → simple, always works
  TestRail integration → enterprise test management
```

### Build Iteratively — Never Big Bang

```
Sprint 1: Framework skeleton + 1 happy path test
Sprint 2: Full CRUD coverage for 1 endpoint
Sprint 3: Negative tests + error scenarios
Sprint 4: Second domain/service
Sprint 5: Performance baseline
Sprint 6: AI test generation layer
Sprint 7: CI/CD integration
Sprint 8: Monitoring and alerting
```

---

## 2. Release and Deployment Validation

### The Four Stages of Release Validation

```
STAGE 1 — Pre-deployment (Pull Request):
  Trigger: developer opens PR
  What runs: unit tests + API contract tests
  Time budget: under 5 minutes
  Gate: PR cannot merge if this fails
  Owner: shared (dev + SET)

STAGE 2 — Staging deployment:
  Trigger: merge to main/develop branch
  What runs: full regression suite
  Time budget: under 30 minutes
  Gate: no release to production if this fails
  Owner: SET team

STAGE 3 — Production deployment:
  Trigger: deployment completes
  What runs: smoke tests (critical path only)
  Time budget: under 2 minutes
  Gate: automatic rollback if smoke fails
  Owner: SET team + DevOps

STAGE 4 — Post-deployment monitoring:
  Trigger: ongoing 24/7
  What runs: synthetic monitoring tests
  Time budget: N/A (continuous)
  Gate: alert + escalate if degradation detected
  Owner: SET team + SRE
```

### Smoke Test Strategy

```
What goes in a smoke test suite:
  → 5-10 tests MAXIMUM
  → Only the most critical user paths
  → Must complete in under 2 minutes
  → Tests that verify the system is ALIVE

Examples for healthcare API:
  1. POST /Patient → returns 201
  2. GET /Patient/{id} → returns 200
  3. POST /Claim → returns 201
  4. GET /auth/token → returns 200
  5. GET /health → returns 200

If ANY of these fail → rollback immediately.

Key principle:
  Smoke tests answer ONE question:
  "Is the system alive and responding?"
  NOT "Is every feature working?"
```

### Deployment Validation Checklist

```
Before deployment:
  ✅ All regression tests passing
  ✅ Performance baseline comparison (no regression)
  ✅ Database migration scripts reviewed
  ✅ Feature flags configured correctly
  ✅ Rollback plan documented

During deployment:
  ✅ Monitor error rate in real time
  ✅ Watch p95 response time
  ✅ Check dependent services are healthy

After deployment:
  ✅ Smoke tests pass
  ✅ Synthetic monitoring active
  ✅ On-call engineer briefed
  ✅ Release notes published
```

### Rollback Triggers

```
Automatic rollback if:
  → Smoke tests fail
  → Error rate exceeds 5% within 5 minutes
  → p95 response time doubles
  → Any critical payment/auth API returns 5xx

Manual rollback consideration if:
  → Error rate between 1-5%
  → Specific non-critical endpoint degraded
  → User complaints spike in support tickets
```

---

## 3. Version to Version Planning

### The Impact Analysis Process

```
When a new version is released:

Step 1: Diff the OpenAPI specs
  old_spec.yaml vs new_spec.yaml
  → What endpoints were ADDED?   → need new tests
  → What endpoints were CHANGED? → update existing tests
  → What endpoints were REMOVED? → retire tests
  → What fields changed?         → update assertions

  AI can automate this:
  "Compare these two OpenAPI specs and list
   all breaking changes that would affect
   existing API tests."

Step 2: Test impact analysis
  For each changed endpoint:
  → Which test classes reference it?
  → Which assertions use the changed fields?
  → Which test data factories need updating?

Step 3: Coverage gap analysis
  → New endpoints with zero test coverage?
  → Use TestGenerator to scaffold new tests
  → Human reviews generated tests against requirements

Step 4: Test debt review
  → Flaky tests: fix or delete
  → Slow tests: optimize or move to nightly
  → Outdated tests: update or retire
```

### Test Versioning Strategy

```
Option A — Single test suite (most common):
  → Tests always target latest version
  → Old version tests retired on deprecation
  → Simple, low maintenance

Option B — Version-tagged tests:
  → @Test(groups = "v1")
  → @Test(groups = "v2")
  → Run v1 tests against v1 endpoint
  → Run v2 tests against v2 endpoint
  → Use when supporting multiple API versions

Option C — Contract testing (Pact):
  → Consumer defines expected contract
  → Provider verifies contract on every build
  → Catches breaking changes before deployment
  → Most sophisticated — use at enterprise scale
```

### Test Debt Management

```
What is test debt?
  → Tests that no longer reflect reality
  → Tests that pass but don't actually test anything
  → Flaky tests that randomly fail
  → Tests so slow they block the pipeline

How to manage it:
  Monthly test debt review:
    → Run full suite, note flaky tests
    → Identify tests taking >30 seconds
    → Check coverage trends (going up or down?)
    → Archive tests for deprecated endpoints

  Test debt metrics to track:
    → Flakiness rate: % tests failing randomly
    → Mean test duration: getting slower?
    → Coverage delta: gaining or losing coverage?
    → False positive rate: tests failing for wrong reasons
```

---

## 4. CI/CD Architecture and Design

### The Complete Pipeline

```
Developer pushes code
        ↓
┌─────────────────────────────────┐
│  PR Created                     │
│  → Lint + compile (30 sec)      │
│  → Unit tests (2 min)           │
│  → API contract tests (3 min)   │
│  GATE: must pass to merge       │
└─────────────────────────────────┘
        ↓ PR merged
┌─────────────────────────────────┐
│  Build + Deploy to Staging      │
│  → Full regression suite        │
│  → 87 tests (30 min)            │
│  → Allure report generated      │
│  GATE: must pass for production │
└─────────────────────────────────┘
        ↓ Approved for production
┌─────────────────────────────────┐
│  Production Deployment          │
│  → Blue/Green or Canary deploy  │
│  → Smoke tests (2 min)          │
│  GATE: auto-rollback if fails   │
└─────────────────────────────────┘
        ↓ Deployment complete
┌─────────────────────────────────┐
│  Continuous Monitoring          │
│  → Synthetic tests every 5 min  │
│  → Datadog APM watching p95     │
│  → Alert if degradation         │
└─────────────────────────────────┘
```

### Quality Gates — What to Enforce

```
PR gate (fast — must be under 5 min):
  → Unit test pass rate: 100%
  → No new compiler warnings
  → Code coverage delta: no decrease allowed

Staging gate (thorough — up to 30 min):
  → All regression tests pass
  → Performance: p95 within 10% of baseline
  → No new critical bugs introduced

Production gate (quick — under 2 min):
  → Smoke tests: 100% pass
  → Error rate: under 1% for 5 minutes
  → Health check endpoints: all green
```

### GitHub Actions — Your Current Setup

```yaml
# Your ci.yml structure
on:
  push:
    branches: [main, develop]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - checkout
      - setup Java 17
      - mvn clean test -pl api -am
      - Generate Allure report
      - Publish to GitHub Pages

# What to ADD for full pipeline:
  performance:
    needs: test
    steps:
      - Run Gatling load test
      - Compare to baseline
      - Fail if p95 degrades >10%

  smoke:
    needs: [test, performance]
    environment: staging
    steps:
      - Run smoke test subset only
      - Alert Slack if fails
```

### AI in the CI/CD Pipeline

```
Where AI adds value in CI/CD:

1. Test generation on new code:
   → PR opens → AI reads diff
   → AI suggests new tests for new code
   → Developer reviews suggestions
   → Approved tests added to suite

2. Flaky test detection:
   → AI monitors test history
   → Identifies tests failing >5% randomly
   → Auto-creates ticket: "Fix flaky test X"

3. Root cause analysis:
   → Test fails in CI
   → AI reads logs + stack trace
   → AI suggests: "Similar to incident #234 —
     likely a database connection pool issue"

4. Coverage gap analysis:
   → AI reads OpenAPI spec
   → AI reads existing tests
   → AI identifies untested paths
   → Reports coverage gaps to team
```

---

## 5. Working with QA Manager and Stakeholders

### What Your QA Manager Needs from You

```
Daily (async — Slack/email):
  → CI pipeline status: green or red?
  → Any new critical failures?
  → Blockers that need their help?

Weekly:
  → Test pass rate dashboard
  → New bugs found by automation
  → Tests added this week
  → Flaky tests identified

Monthly:
  → Release quality report
  → Coverage trends (going up?)
  → Test debt status
  → Capacity planning: what more to test?

Release:
  → Go/No-go recommendation
  → Known risks if releasing
  → Test coverage summary
```

### What You Need from QA Manager

```
Access:
  → Staging environment credentials
  → Test data creation permissions
  → CI/CD pipeline admin access
  → Bug tracking system access

Political cover:
  → When developers resist writing tests
  → When product wants to skip testing
  → When release pressure pushes quality aside

Priorities:
  → Which features to test first?
  → Which bugs are release blockers?
  → What is acceptable risk?

Budget:
  → Tool licenses (Datadog, TestRail)
  → Cloud test environment costs
  → Training and conference attendance
```

### The Quality Conversation with Product

```
Product: "Can we skip testing and release faster?"

Wrong answer: "No, testing is important."
  → Sounds defensive
  → Creates adversarial relationship

Right answer:
  "I can help you release faster AND safely.
   Let me identify the 20% of tests that cover
   80% of the risk. We run those on every PR
   in 5 minutes. Full regression runs weekly.
   You get speed AND confidence."

Principle: Never be the quality police.
Be the person who makes everyone faster.
```

### Escalation Strategy

```
When to escalate to QA Manager:
  → Critical tests failing for >2 hours
  → Release is at risk
  → Developer team is blocking test work
  → Production incident with test implications

When to escalate to Engineering Director:
  → Systemic quality issues across teams
  → Resource requests not being fulfilled
  → Pattern of skipping quality gates

When NOT to escalate:
  → Individual test failures (fix it yourself)
  → Minor flakiness (handle it yourself)
  → Tool configuration issues (handle it yourself)

Rule: Never surprise your manager.
If something is going wrong → tell them early.
Give them time to help, not just time to react.
```

---

## 6. AI-Powered Testing Responsibilities

### The Three Roles of AI in Testing

```
Role 1: Test Generator
  What AI does: reads spec → generates test stubs
  What YOU do: review for correctness and coverage
  Risk: AI generates tests for what code DOES,
        not what it SHOULD do
  Mitigation: always validate against requirements,
              not just against the API

Role 2: Test Analyzer
  What AI does: reads test results → identifies patterns
  What YOU do: confirm analysis, prioritize fixes
  Value: finds flaky tests, coverage gaps, trends

Role 3: Test Healer
  What AI does: detects broken test → suggests fix
  What YOU do: approve or reject the fix
  Risk: AI may fix the test instead of the bug
  Mitigation: always check if the API actually changed
              before accepting a test fix
```

### AI Test Generation — The Human Review Gate

```
Never ship AI-generated tests without review.

Review checklist:
  ✅ Does the test match the requirement (not just the code)?
  ✅ Are boundary conditions covered?
  ✅ Are negative scenarios included?
  ✅ Is the test data realistic?
  ✅ Would this test catch a real bug?
  ✅ Is the assertion specific enough?
  ✅ Does the test name describe what it tests?

Common AI test generation failures:
  → Tests that always pass (too permissive assertions)
  → Tests that test implementation not behavior
  → Missing edge cases (empty arrays, null fields)
  → Hardcoded test data that expires
  → Tests that depend on other tests
```

### Observability + AI Integration

```
The AI-powered monitoring loop:

1. API serves traffic
2. Datadog collects metrics:
   → Request rate, error rate, latency
   → Per endpoint breakdown
   → Historical trend data

3. AI analyzes metrics:
   → "Error rate on /claims increased 0.5% in last hour"
   → "p95 latency on /Patient doubled since deployment"
   → "Pattern matches incident from 2024-03-15"

4. AI takes action:
   → Alerts on-call engineer via PagerDuty
   → Posts analysis in Slack with runbook link
   → For 5xx: triggers auto-restart if pattern matches
   → For 4xx: creates ticket for developer review

5. AI learns from resolution:
   → "Restarting the claims service daemon fixed it"
   → Next time same pattern → auto-restart faster
```

---

## 7. Load and Performance Testing

### The Four Types of Load Tests

```
1. Load Test (normal operations):
   Question: "Can we handle expected peak traffic?"
   How: ramp to expected max users, hold for 30 min
   Pass criteria: p95 < SLA, error rate < 1%

2. Stress Test (find the breaking point):
   Question: "Where does it break?"
   How: keep increasing users until API fails
   Value: know your limits before production does

3. Spike Test (sudden surge):
   Question: "What happens at Black Friday?"
   How: jump from 10 to 1000 users instantly
   Value: does system recover gracefully?

4. Soak/Endurance Test (long duration):
   Question: "Does it leak memory over time?"
   How: normal load for 8-24 hours
   Value: catches slow resource leaks
```

### Key Metrics — Memorize These

```
Response Time Percentiles:
  p50  → median — half of requests faster than this
  p95  → 95% of requests faster than this ← MOST IMPORTANT
  p99  → 99% of requests faster than this
  max  → slowest single request (often an outlier)

  Example SLA: "p95 must be under 500ms"

Throughput:
  → Requests per second (RPS)
  → Transactions per second (TPS)
  → Higher = better capacity

Error Rate:
  → % of requests that fail
  → Target: under 1% under normal load
  → Under 5% under stress test

Concurrency:
  → Virtual users (VUsers) running simultaneously
  → Not the same as requests per second
  → 100 VUsers × 2 requests each = 200 RPS
```

### Gatling Example — Study This

```scala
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

  val createPetScenario = scenario("Create Pet")
    .exec(
      http("POST /pet")
        .post("/pet")
        .body(StringBody("""{"id":99,"name":"LoadTest","status":"available"}"""))
        .check(status.is(200))
    )

  setUp(
    getPetScenario.inject(
      rampUsers(50).during(30.seconds),      // ramp up
      constantUsersPerSec(50).during(2.minutes) // hold
    ),
    createPetScenario.inject(
      rampUsers(10).during(30.seconds)
    )
  ).assertions(
    global.responseTime.percentile(95).lt(500), // p95 < 500ms
    global.failedRequests.percent.lt(1)          // error rate < 1%
  )
}
```

### JMeter Test Plan Structure

```
Thread Group
  → Number of Threads: 100 (concurrent users)
  → Ramp-Up Period: 30 seconds
  → Loop Count: 10 (each user runs 10 times)

  HTTP Request Sampler
  → Server: petstore.swagger.io
  → Path: /v2/pet/1
  → Method: GET

  Response Assertion
  → Response Code: 200

  Constant Timer
  → Thread Delay: 1000ms (think time)

Listeners
  → Summary Report (pass/fail overview)
  → Response Time Graph (trends)
  → Aggregate Report (p95, p99, throughput)
```

### Performance Baseline Strategy

```
Step 1: Establish baseline (before release):
  → Run load test on current production
  → Record p50, p95, p99 for each endpoint
  → Store in performance-baseline.json

Step 2: Run on new build (staging):
  → Same load test on new version
  → Compare to baseline

Step 3: Evaluate delta:
  → p95 within 10% of baseline → PASS
  → p95 10-20% worse → WARN (investigate)
  → p95 >20% worse → FAIL (block release)

Step 4: AI enhancement:
  → AI reads historical performance data
  → Predicts degradation trends before they become critical
  → "At current trajectory, p95 will exceed SLA in 3 weeks"
```

---

## 8. 4xx and 5xx — AI Remediation Strategy

### The Critical Distinction

```
4xx = CLIENT ERRORS
  The REQUEST is wrong.
  → 400 Bad Request: malformed payload
  → 401 Unauthorized: missing/invalid token
  → 403 Forbidden: authenticated but no permission
  → 404 Not Found: resource does not exist
  → 409 Conflict: state conflict
  → 422 Unprocessable: validation failure

  AI remediation: DETECT and REPORT only
  → AI cannot fix a bad client request
  → Developer must fix the calling code
  → AI should: alert, log, create ticket

5xx = SERVER ERRORS
  The SERVER is failing.
  → 500 Internal Server Error: server crashed
  → 502 Bad Gateway: upstream service down
  → 503 Service Unavailable: overloaded
  → 504 Gateway Timeout: upstream too slow

  AI remediation: CAN auto-remediate
  → Restart crashed service
  → Scale up overloaded pods
  → Rollback bad deployment
  → Reroute traffic to healthy instances
```

### AI Remediation Decision Tree

```
Error detected
      ↓
Is it 4xx or 5xx?
      ↓
4xx → Alert developer, create ticket, log for analysis
      AI cannot auto-fix — needs code change

5xx → Check error pattern
      ↓
      Is it a known pattern? (matches historical incidents?)
      ↓
      YES → Apply known remediation automatically
            → Restart daemon
            → Scale pods
            → Rollback deployment
            → Notify engineer of auto-remediation

      NO  → Alert on-call engineer immediately
            → Provide AI analysis of likely cause
            → Suggest remediation options
            → Wait for human decision
```

---

## 9. Interview Answers — Staff/Principal Level

### "How would you build AI test automation from scratch?"

```
"I start by understanding business risk, not technology.
Which API failure costs the company the most money
or harms the most users? I test that first.

Week 1: I talk to developers, product, and QA to map
the system and identify the highest-risk untested areas.

Week 2: I propose a testing strategy — shared library
with factory and validator patterns, domain-specific
capstones, CI/CD integration, and an AI test generation
layer using OpenAPI specs.

Then I build iteratively — one happy path test first,
then negative cases, then performance baselines.
AI accelerates the scaffolding but every generated test
gets human review against requirements, not just code.

In my current framework I have 87 tests across
Healthcare FHIR R4, Insurance, and PetStore using
exactly this approach."
```

### "What is your role in release validation?"

```
"I own the quality gate between code and production.

Pre-deployment: API contract tests run on every PR.
No merge without contract tests passing.

Staging: Full regression runs on every build.
I generate an Allure report and give a go/no-go
recommendation before any production deployment.

Post-deployment: Smoke tests run within 2 minutes
of production deploy. If they fail, automatic rollback.

Ongoing: Synthetic monitoring runs critical tests
every 5 minutes in production. I get paged if they fail.

I use AI to analyze anomalies — feeding Datadog metrics
into an LLM to detect degradation patterns before
they become incidents."
```

### "How do you handle version to version planning?"

```
"I treat test suites like living code.

When a new version releases I run an impact analysis —
diff the old and new OpenAPI specs to identify changed,
added, and removed endpoints.

Changed endpoints: I update existing tests.
New endpoints: I use AI generation to scaffold tests,
then review against requirements.
Removed endpoints: I retire the tests.

I track test debt monthly — flaky tests get fixed or
deleted, slow tests get optimized, outdated tests
get retired. A flaky test is worse than no test
because it trains engineers to ignore failures."
```

### "How do you work with QA managers?"

```
"I give my QA manager what they need before they ask.

Weekly: a dashboard showing pass rate, new bugs found,
and coverage trends. They should never have to ask
'how are the tests doing?'

For releases: a clear go/no-go recommendation with
the evidence behind it. Not just 'tests pass' but
'here are the specific risks if we release now.'

I try to be the person who makes the team faster,
not the quality police. When I can show developers
that my tests caught a bug before it reached production,
they become advocates for the test suite.

The best outcome is when developers ask YOU to write
tests for their new feature before they ship it."
```

### "What is your AI test automation strategy?"

```
"Three layers:

Generation: AI reads OpenAPI specs and generates
test stubs. I review every generated test against
requirements — AI tests what the API does,
humans ensure it tests what the API should do.

Analysis: AI monitors test results over time,
identifies flaky tests, coverage gaps, and
performance degradation trends automatically.

Remediation: For 5xx server errors, AI can
auto-remediate known patterns — restart services,
scale pods, rollback deployments. For 4xx client
errors, AI detects and routes to the right developer.
The distinction is critical — 4xx needs code fixes,
5xx needs infrastructure response.

Everything goes through a human review gate.
AI accelerates, humans own the decisions."
```

---

## 10. Wisdom from Staff and Principal SDET

### On the Purpose of Testing

```
"Tests are not your product.
 Working software is the product.
 Tests are the safety net.
 Design the safety net for the team,
 not to show off your framework architecture."
 — Principal SDET wisdom

"The best test is the one that catches a bug
 before the customer does. Not the most elegant.
 Not the most architecturally pure.
 The one that catches the bug."
 — Staff SDET wisdom

"If no developer has ever thanked you for
 catching a bug before production,
 you are not testing the right things."
 — Principal SDET wisdom
```

### On Test Quality

```
"A flaky test is worse than no test.
 It trains engineers to ignore failures.
 Fix it immediately or delete it.
 There is no middle ground."
 — Staff SDET wisdom

"Delete tests that no longer reflect reality.
 An outdated test that passes gives false confidence.
 False confidence is more dangerous than no confidence."
 — Principal SDET wisdom

"Coverage percentage is a vanity metric.
 100% coverage with bad assertions means nothing.
 One good test that catches a real production bug
 is worth more than 50 tests that only verify
 the happy path."
 — Staff SDET wisdom
```

### On AI in Testing

```
"AI generates tests for what the API DOES.
 You need tests for what the API SHOULD DO.
 These are often the same thing.
 But when they differ — that difference IS the bug."
 — Principal SDET wisdom

"Use AI to move faster, not to think less.
 The moment you stop reviewing AI-generated tests
 is the moment you start shipping untested code."
 — Staff SDET wisdom

"Observability without action is just pretty dashboards.
 The value of AI monitoring is the automated response,
 not the detection."
 — Principal SDET wisdom
```

### On Career Growth

```
"The difference between Senior and Staff SDET:

 Senior SDET asks: 'How do I test this feature?'
 Staff SDET asks:  'Should we even build this feature
                    the way it is designed?'

 Senior tests what exists.
 Staff influences what gets built."
 — Engineering Director wisdom

"The engineers who advance fastest are not the
 most technically brilliant. They are the ones
 who make everyone around them more effective.
 Build frameworks others can use.
 Write documentation others can follow.
 Mentor engineers who become better than you."
 — Staff SDET wisdom

"Never stop asking what you do not know yet.
 The day you think you know everything
 is the day your career stops growing."
 — Principal SDET wisdom
```

### On Accessibility and Learning

```
"Knowledge that only lives in conference hallways,
 podcast episodes, and lunch conversations
 is knowledge that excludes most engineers.

 Write it down.
 Make it accessible.
 The best engineering cultures share their wisdom
 openly — not as gatekeeping secrets."

This playbook exists because the most valuable
engineering knowledge should be available
to every engineer regardless of how they learn.
```

---

## Quick Reference — Interview Cheat Sheet

```
BUILD FROM SCRATCH:
  Week 1: Listen. Risk assessment. Stakeholder talks.
  Week 2: Propose framework. One-pager strategy doc.
  Week 3+: Build iteratively. Happy path first.
  Always: Business risk drives priority, not technology.

RELEASE VALIDATION:
  PR gate: contract tests, 5 min max
  Staging gate: full regression, 30 min max
  Production gate: smoke tests, 2 min max
  Ongoing: synthetic monitoring, 24/7

LOAD TESTING:
  Tools: Gatling (code), JMeter (GUI), k6 (JS)
  Metrics: p95 response time, throughput, error rate
  Types: load, stress, spike, soak
  SLA: p95 < 500ms, error rate < 1%

4xx vs 5xx:
  4xx = client error → alert, log, ticket, no auto-fix
  5xx = server error → alert + can auto-remediate

AI TEST GENERATION:
  OpenAPI spec → LLM → test stubs → HUMAN REVIEW → suite
  Always validate against requirements, not just code

CI/CD PIPELINE:
  PR → unit + contract → staging → regression →
  approval → production → smoke → monitoring
```

---

*This playbook is a living document.
Updated as new wisdom is gained from interviews,
projects, and collaboration.*

*github.com/njmarshall/ai-test-automation*
