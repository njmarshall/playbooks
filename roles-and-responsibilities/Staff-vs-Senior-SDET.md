# Staff vs Senior SDET — What Actually Changes

> The difference is not technical skill.
> It is scope of impact and ownership of outcomes.

---

## The Core Difference

```
Senior SDET asks:  "How do I test this feature?"
Staff SDET asks:   "Should we build this feature
                    the way it is designed?"

Senior SDET owns:  test execution quality
Staff SDET owns:   release quality of the entire system

Senior SDET is evaluated on: tests written, bugs found
Staff SDET is evaluated on:  production stability,
                              team velocity, quality culture
```

---

## Scope of Impact

| Dimension | Senior SDET | Staff SDET |
|---|---|---|
| **Scope** | Feature or service | Multiple services or org |
| **Planning horizon** | Sprint (2 weeks) | Quarter (3 months) |
| **Influence** | Own team | Cross-team |
| **Decisions** | How to test X | What to test and why |
| **Mentoring** | Occasionally | Consistently |
| **Architecture** | Follows patterns | Defines patterns |
| **Visibility** | Team | Engineering org |

---

## Day in the Life

### Senior SDET Daily Focus
```
→ Write tests for assigned features
→ Debug failing tests in CI
→ Review PR test coverage
→ Report test results to team
→ Fix flaky tests when assigned
```

### Staff SDET Daily Focus
```
→ Review testing strategy across 3 teams
→ Unblock junior SETs who are stuck
→ Meet with product to understand upcoming releases
→ Define quality gates for next quarter
→ Identify systemic quality issues across org
→ Propose AI tooling improvements to engineering director
→ Review incident postmortem for testing gaps
```

---

## What Gets You Promoted from Senior to Staff

```
NOT promoted for:
  → Writing more tests than anyone else
  → Knowing every RestAssured method
  → Finding the most bugs

PROMOTED for:
  → Making the entire team more effective
  → Defining standards others follow
  → Preventing bug CLASSES not just individual bugs
  → Influencing product decisions with quality data
  → Building frameworks others maintain without you
  → Speaking up in architecture reviews
```

---

## The Questions at Each Level

### Questions a Senior SDET answers:
```
→ How do I write a test for this endpoint?
→ Why is this test failing?
→ What assertions should I add?
→ How do I mock this dependency?
```

### Questions a Staff SDET answers:
```
→ What is our testing strategy for this quarter?
→ Which services have unacceptable quality risk?
→ How do we reduce our release cycle from 2 weeks to 1?
→ Should we adopt contract testing across all services?
→ How do we measure quality improvement over time?
→ What does our CI/CD pipeline need to support 10x growth?
```

---

## The Promotion Conversation

```
To get promoted to Staff you must demonstrate:

1. You are already doing Staff work
   → Not "I want to do Staff work someday"
   → Evidence: "Here is what I did last quarter
     that had org-wide impact"

2. Others depend on your judgment
   → Other teams consult you on testing decisions
   → Your frameworks are used beyond your team
   → Junior SETs come to you when stuck

3. You improve the system, not just work within it
   → You identified a process problem and fixed it
   → You proposed a tool that saved the team time
   → You prevented a class of bugs from recurring

4. You communicate at the director level
   → You can explain quality risk in business terms
   → You give go/no-go recommendations with confidence
   → You write documents that shape team direction
```

---

## Salary Reality — Bay Area 2026

```
Senior SDET:   $160,000 - $200,000 base
Staff SDET:    $210,000 - $280,000 base
Principal SDET: $280,000 - $380,000 base

Plus equity and bonus at each level.
The jump from Senior to Staff is significant.
It is worth understanding what it requires.
```

---

## Your Path — Neil's Assessment

```
Where you are now:
  → 15 years of real production experience ✅
  → Framework architecture (CRTP, SOLID) ✅
  → Domain expertise (FHIR R4, Insurance) ✅
  → 87 tests in production on GitHub ✅
  → Wiki documentation for team use ✅

What positions you for Staff:
  → Load testing expertise (building now)
  → Deployment validation ownership
  → CI/CD architecture design
  → Track record of cross-team impact

Honest assessment:
  You are performing at Staff level thinking
  but need Staff level track record.
  That track record comes from your next role.
  Get in. Demonstrate the thinking.
  The title follows the impact.
```
