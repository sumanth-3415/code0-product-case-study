
# Developer Problem Research – Code0

**Candidate:** Lingari Sumanth  
**Role:** Product Management Intern  
**Product:** Code0  
**Repository:** FastAPI  
**Repository URL:** https://github.com/fastapi/fastapi

---

## 1. Research Objective

The objective of this research is to identify common challenges developers face when working with unfamiliar or complex software repositories.

The research uses FastAPI as a case study to examine developer workflows involving code discovery, dependency understanding, debugging, testing, and code modifications.

The findings will help identify opportunities for improving the Code0 developer experience.

## 2. Target Users

| User Type | Needs |
|---|---|
| New developers | Understand an unfamiliar repository quickly |
| Experienced developers | Navigate complex modules efficiently |
| Open-source contributors | Understand project conventions before contributing |
| Software engineers | Identify dependencies and affected components |
| Technical leads | Understand change risks and testing requirements |

## 3. Developer Workflow Under Investigation

A developer working on an unfamiliar codebase typically needs to:

1. Understand the repository structure.
2. Identify the correct implementation files.
3. Trace how important functions interact.
4. Understand dependencies between components.
5. Identify relevant tests.
6. Estimate the impact of proposed changes.
7. Validate the implementation.

Each activity provides an opportunity to investigate potential developer friction.

## 4. Potential Developer Problems

The following are research hypotheses. They must be validated through repository exploration, Code0 experiments, and developer feedback before being described as confirmed problems.

### Problem 1: Difficult Repository Onboarding

**Problem statement:**

Developers joining an unfamiliar project may spend considerable time understanding its directory structure, important modules, and relationships between components.

**Potential impact:**
- Slower onboarding.
- Repeated exploration.
- Difficulty identifying where to begin.

**Research question:**

Can Code0 help a new developer understand the repository structure and identify important starting points?

### Problem 2: Difficulty Tracing Dependencies

**Problem statement:**

When functionality is distributed across multiple modules, understanding how dependencies are declared, connected, and executed can require manual source-code investigation.

**Potential impact:**
- More time spent navigating files.
- Difficulty understanding execution order.
- Increased investigation effort.

**Research question:**

Can Code0 explain dependency relationships using accurate source references?

### Problem 3: Understanding Application Execution Flow

**Problem statement:**

Developers may find it difficult to trace how an incoming request moves through routing, dependencies, endpoint execution, and response processing.

**Potential impact:**
- Slower debugging.
- Incomplete understanding of framework behaviour.
- Difficulty locating relevant implementation code.

**Research question:**

Can Code0 provide a clear explanation of application execution paths?

### Problem 4: Identifying the Impact of Code Changes

**Problem statement:**

Modifying a shared function or component may affect other parts of the application. Developers need to identify potential downstream dependencies before making changes.

**Potential impact:**
- Unexpected regressions.
- Additional debugging.
- Increased review effort.

**Research question:**

Can Code0 identify related callers, dependent modules, and relevant tests when a component changes?

### Problem 5: Finding Relevant Tests

**Problem statement:**

In a large repository, developers may struggle to locate tests that cover a particular function, class, or behaviour.

**Potential impact:**
- Incomplete test coverage.
- Additional manual searching.
- Reduced confidence in modifications.

**Research question:**

Can Code0 identify relevant tests for a selected implementation?

### Problem 6: Understanding Complex Code Explanations

**Problem statement:**

An explanation without a clear sequence, relevant source references, or practical examples may be difficult for developers to follow.

**Potential impact:**
- Repeated questions.
- Additional manual verification.
- Reduced trust in AI-generated explanations.

**Research question:**

Are Code0 explanations clear, structured, and supported by source references?

### Problem 7: Repeating Repository Investigation

**Problem statement:**

Developers may need to repeat similar investigations when returning to a previously explored feature or switching between tasks.

**Potential impact:**
- Repeated work.
- Loss of investigation context.
- Reduced productivity.

**Research question:**

Can investigation notes and useful findings be preserved and revisited?

### Problem 8: Unclear Change Validation Steps

**Problem statement:**

After modifying a component, developers need to know which tests or validation steps should be performed.

**Potential impact:**
- Missing regression checks.
- Unnecessary test execution.
- Reduced confidence before submitting changes.

**Research question:**

Can Code0 recommend relevant validation steps based on the modified component?

## 5. Research Prioritisation

The following table gives preliminary priority estimates. These are not measured user-research results.

| Problem | Potential Impact | Preliminary Priority |
|---|---|---|
| Repository onboarding | High | P1 |
| Dependency tracing | High | P1 |
| Application execution flow | High | P1 |
| Change impact understanding | High | P1 |
| Finding relevant tests | High | P1 |
| Explanation clarity | Medium–High | P2 |
| Repeated investigation | Medium | P2 |
| Change validation | High | P1 |

## 6. Validation Plan

The hypotheses will be investigated using the following methods:

### A. Repository Investigation

- Inspect the FastAPI directory structure.
- Trace route declarations.
- Explore dependency injection.
- Locate relevant implementation and test files.

### B. Code0 Experiments

- Ask Code0 to explain repository structure.
- Ask Code0 to trace application execution.
- Ask Code0 to investigate `Depends()`.
- Ask Code0 to identify possible effects of a code change.
- Compare the responses with the actual source code.

### C. Evidence Collection

For every experiment, record:

- The exact prompt.
- The actual response.
- Relevant source references.
- Whether the response was correct.
- What required manual verification.
- Screenshots of the interaction.

## 7. Problem Validation Tracker

| Problem | Validation Evidence | Status |
|---|---|---|
| Repository onboarding | Repository structure and recommended reading order returned | Observed; usefulness not user-tested |
| Dependency tracing | Declaration → graph construction → request-time resolution trace | Observed in Code0 response |
| Execution flow | Application creation and route-registration chain | Observed in Code0 response |
| Change impact | Route-registration and dependency-impact analyses | Analyses observed; changes not implemented |
| Finding relevant tests | Specific test modules and functions identified | Test source inspected; tests not executed |
| Explanation clarity | Five written responses reviewed | Qualitatively reviewed; no formal user study |
| Repeated investigation | Multiple prompts used across repository workflows | Workflow observed; time savings not measured |
| Change validation | Regression test suggestions provided | Suggested only; no tests executed |

## 8. Key Research Insights

The research suggests three particularly valuable areas for further investigation:

1. Helping developers understand unfamiliar repositories.
2. Helping developers understand the relationships between components.
3. Helping developers make safer changes through better impact and test analysis.

These areas will be considered during feature proposal development.

## 9. Conclusion

This research establishes a structured set of developer problems to investigate during the Code0 assessment.

The five Code0 investigations provide initial qualitative evidence about repository exploration, dependency tracing, route registration, change-impact reasoning, and test discovery. They do not establish that Code0 lacks any capability, nor do they measure productivity gains. Product opportunities remain hypotheses to validate against the full current product and additional developer feedback.

---

**Research status:** Initial qualitative observations recorded. Problem statements and opportunities remain hypotheses; no external developer interviews, quantitative measurements, or comparative usability study were conducted.
