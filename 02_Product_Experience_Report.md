
# Product Experience Report – Code0

**Candidate:** Lingari Sumanth  
**Role:** Product Management Intern  
**Product:** Code0 (CodeZero)  
**Repository:** FastAPI  
**Repository URL:** https://github.com/fastapi/fastapi

---

## 1. Executive Summary

This report evaluates the Code0 developer experience using an open-source software repository, FastAPI.

The evaluation focuses on understanding how an AI-native engineering workspace can help developers explore unfamiliar codebases, understand dependencies, navigate application workflows, and reason about the impact of code changes.

The assessment considers the product from the perspective of a developer who needs to understand an existing project before making modifications.

Five practical Code0 investigations were completed and their full-response records are included in the `Evidence/` folder. The findings below distinguish observed behaviour from hypotheses and from tests that were only recommended.

## 2. Evaluation Objectives

The main objectives are:

1. Understand the initial Code0 setup and onboarding experience.
2. Explore an existing GitHub repository using Code0.
3. Investigate application structure and important code components.
4. Understand how Code0 explains dependencies and execution flows.
5. Evaluate its usefulness for unfamiliar codebases.
6. Identify areas where the developer experience could improve.

## 3. Selected Repository

**Repository:** FastAPI

**Repository URL:** https://github.com/fastapi/fastapi

FastAPI is a Python framework used to build APIs. It provides an appropriate codebase for exploring routing, dependency injection, request processing, and testing.

### Why this repository was selected

- It is an established open-source project.
- It contains multiple modules and interconnected components.
- It provides practical examples of application routing and dependency management.
- It offers opportunities to examine code navigation and developer onboarding challenges.

## 4. Evaluation Methodology

The product evaluation is organised into five stages.

### Stage 1: Installation and Setup

Activities:
- Locate Code0 in the Visual Studio Code Marketplace.
- Install the extension.
- Complete the required setup and authentication.
- Open the FastAPI repository in Visual Studio Code.
- Explore the available Code0 interface.

Evidence to collect:
- Installation screenshot.
- Initial Code0 interface screenshot.
- Setup or onboarding observations.

### Stage 2: Repository Understanding

Objective: Understand how Code0 helps developers explore an unfamiliar codebase.

Example investigation:
- Identify important project directories.
- Understand the application structure.
- Locate relevant modules and classes.
- Ask Code0 to explain relationships between components.

Evidence to collect:
- Actual prompts.
- Actual Code0 responses.
- Source file references.

### Stage 3: Dependency Exploration

Objective: Understand how the product helps developers trace dependencies.

Investigation:
- Examine how `Depends()` is used in FastAPI.
- Trace dependency declarations to their execution.
- Identify related functions and modules.

Evidence to collect:
- Code0 response.
- Relevant file references.
- Any limitations encountered.

### Stage 4: Change Impact Exploration

Objective: Examine how Code0 helps developers understand possible effects of a code change.

Investigation:
- Select an important function or method.
- Ask Code0 to identify related components.
- Examine the potential effect on callers and dependent workflows.

Evidence to collect:
- Actual prompt and response.
- Relevant source references.
- Any gaps in the explanation.

### Stage 5: Overall Product Evaluation

Evaluate the experience using these dimensions:

| Dimension | Evaluation Focus |
|---|---|
| Onboarding | Ease of getting started |
| Repository understanding | Ability to understand unfamiliar projects |
| Code navigation | Ease of finding relevant components |
| Dependency tracing | Clarity of component relationships |
| Change impact | Helpfulness in understanding code changes |
| Response clarity | Quality and usefulness of explanations |
| Developer productivity | Potential reduction in investigation effort |

## 5. Practical Experiments

The following experiments are planned for the evaluation.

| Experiment | Objective | Status |
|---|---|---|
| Application creation and route registration | Trace application and route setup | Completed – response recorded |
| Dependency injection tracing | Trace `Depends()` from declaration to execution | Completed – response recorded |
| Change impact analysis – route registration | Identify downstream effects and relevant tests | Completed – response recorded; hypothetical change, not implemented |
| Test discovery | Identify dependency-related test coverage | Completed – test source inspected; tests not run |
| Repository structure exploration | Understand project organisation | Completed – response recorded |
| Additional change-impact analysis – dependency injection | Identify potential impact areas | Additional investigation recorded in Evidence/Experiment_3_Full_Response.md; distinguish from route-registration analysis |

## 6. Observations and Findings

This section must be updated using actual Code0 outputs.

For each experiment, record:

- What question was asked?
- What answer did Code0 provide?
- Were relevant source files identified?
- Was the answer understandable?
- Did the answer need manual verification?
- What could be improved?

### Observation Record 1

**Experiment:** Repository exploration

**Prompt used:** “Explain how a FastAPI application is created and how routes are registered. Trace the relevant implementation using actual source file paths and function or class names.”

**Observed result:** Code0 attempted indexed-repository lookup and reported that the repository was not indexed. It then used local tools to inspect the checkout and described the `FastAPI` → `APIRouter.get()` → `api_route()` → `add_api_route()` registration chain. See `Evidence/Experiment_1_Full_Response.md` and the complete interaction record in the assessment conversation.

**Potential product implication:** Repository exploration should help developers understand project structure without manually inspecting many files.

### Observation Record 2

**Experiment:** Dependency tracing

**Prompt used:** “Explain how a FastAPI application is created and how routes are registered. Trace the relevant implementation using actual source file paths and function or class names.”

**Observed result:** Code0 attempted indexed-repository lookup and reported that the repository was not indexed. It then used local tools to inspect the checkout and described the `FastAPI` → `APIRouter.get()` → `api_route()` → `add_api_route()` registration chain. See `Evidence/Experiment_1_Full_Response.md` and the complete interaction record in the assessment conversation.

**Potential product implication:** Developers benefit from clear explanations of how dependencies connect and execute.

### Observation Record 3

**Experiment:** Change impact analysis

**Prompt used:** “Explain how a FastAPI application is created and how routes are registered. Trace the relevant implementation using actual source file paths and function or class names.”

**Observed result:** Code0 attempted indexed-repository lookup and reported that the repository was not indexed. It then used local tools to inspect the checkout and described the `FastAPI` → `APIRouter.get()` → `api_route()` → `add_api_route()` registration chain. See `Evidence/Experiment_1_Full_Response.md` and the complete interaction record in the assessment conversation.

**Potential product implication:** Understanding affected components before changing code can reduce investigation effort.

## 7. Preliminary Product Opportunities

The following are hypotheses for further investigation, not confirmed product gaps:

1. Guided repository onboarding.
2. More visual dependency exploration.
3. Clearer change impact explanations.
4. Contextual test recommendations.
5. Persistent investigation summaries.
6. Better source-reference visibility.

Each opportunity should be checked against existing Code0 functionality before being presented as a product deficiency.

## 8. Overall Evaluation

The evaluation will consider whether Code0 helps developers:

- Understand unfamiliar repositories.
- Navigate interconnected source files.
- Investigate application execution.
- Understand dependencies.
- Prepare for code modifications.
- Reduce repetitive manual exploration.

The five investigations show that Code0 can help structure repository exploration and connect implementation files, call flows, and relevant tests. The repository-indexing attempt did not find an indexed repository, but local checkout tools were used for inspection. Test files were identified, not executed. No measured time savings or user study was conducted.

## 9. Conclusion

This product experience evaluation uses FastAPI as a practical repository for examining developer workflows.

The assessment aims to connect real developer tasks with product improvement opportunities. Its final conclusions will be based on observed Code0 behaviour, verified repository references, and documented evidence rather than assumptions.

---

**Evidence status:** Five written experiment records are included in `Evidence/`. Original screenshots are not included in the supplied ZIP. Source references and line numbers should be rechecked against the exact local checkout before final submission; recommended tests were not executed.
