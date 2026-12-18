# User Flows and Wireframes

## 1. Introduction

This document presents the proposed user flows and conceptual wireframes for the Guided Repository Onboarding Assistant.

The feature is designed to help developers understand an unfamiliar code repository through a structured onboarding experience.

**Important:** These wireframes represent a proposed feature. They do not claim that this functionality already exists in Code0.

## 2. Target User

**Primary user:** Developer joining an unfamiliar project.

**User needs:**
- Understand the purpose of the repository.
- Identify important files and directories.
- Discover the application's entry point.
- Understand the major execution flow.
- Find relevant tests and documentation.
- Ask follow-up questions with repository context.

## 3. Main User Flow

### Flow 1: Start Repository Onboarding

1. Developer opens a repository in VS Code.
2. Developer opens the Code0 extension.
3. Developer selects the proposed Repository Onboarding Assistant.
4. The assistant checks whether repository context is available.
5. The assistant analyses the repository structure.
6. It generates a structured onboarding summary.
7. Developer explores the suggested files and asks follow-up questions.

### Flowchart

```mermaid
flowchart TD
    A([Start]) --> B[Open project in VS Code]
    B --> C[Open Code0]
    C --> D[Select Repository Onboarding]
    D --> E{Repository context available?}
    E -->|Yes| F[Analyse repository]
    E -->|No| G[Show indexing or local access guidance]
    G --> H[Retry after context is available]
    H --> E
    F --> I[Identify important files]
    I --> J[Generate onboarding summary]
    J --> K[Explore architecture and execution flow]
    K --> L[Ask follow-up questions]
    L --> M([Complete])
```

## 4. Detailed User Journey

| Step | User action | Assistant response |
|---|---|---|
| 1 | Opens a repository | Recognises the repository context |
| 2 | Starts onboarding | Begins repository analysis |
| 3 | Requests project overview | Explains repository purpose |
| 4 | Explores file structure | Identifies important files and directories |
| 5 | Requests execution flow | Explains how major components interact |
| 6 | Requests testing guidance | Identifies relevant tests |
| 7 | Asks follow-up questions | Continues with repository context |

## 5. Conceptual Wireframe 1: Onboarding Start Screen

```text
+------------------------------------------------------+
| CODE0 - REPOSITORY ONBOARDING                         |
+------------------------------------------------------+
|                                                      |
|  Welcome to your project!                            |
|                                                      |
|  Repository: FastAPI                                 |
|  Language: Python                                    |
|                                                      |
|  Understand your repository step by step.            |
|                                                      |
|  [ Start Repository Analysis ]                       |
|                                                      |
|  What would you like to understand?                  |
|                                                      |
|  [ Project Overview          ]                       |
|  [ Important Files           ]                       |
|  [ Application Entry Points  ]                       |
|  [ Execution Flow            ]                       |
|  [ Testing Structure         ]                       |
|                                                      |
+------------------------------------------------------+
```

## 6. Conceptual Wireframe 2: Repository Analysis Results

```text
+------------------------------------------------------+
| CODE0 - REPOSITORY OVERVIEW                           |
+------------------------------------------------------+
| Repository: FastAPI                                  |
|                                                      |
| PROJECT OVERVIEW                                     |
| A Python framework for building APIs.                |
|                                                      |
| IMPORTANT COMPONENTS                                 |
|                                                      |
| 1. fastapi/                                          |
|    Main source package                               |
|                                                      |
| 2. tests/                                            |
|    Test cases and validation                         |
|                                                      |
| 3. docs/                                             |
|    Documentation                                     |
|                                                      |
| SUGGESTED NEXT STEPS                                 |
|                                                      |
| [ Explore Application Flow ]                         |
| [ Understand Dependencies ]                          |
| [ Discover Tests ]                                   |
|                                                      |
| Ask a follow-up question:                            |
| +--------------------------------------------------+ |
| | How does route registration work?                | |
| +--------------------------------------------------+ |
|                                                      |
|                         [ Ask Code0 ]                |
+------------------------------------------------------+
```

## 7. Alternative User Flow: Repository Context Unavailable

A developer may open a repository that is not yet indexed or whose context is unavailable.

The proposed assistant should:

1. Clearly explain that indexed repository context is unavailable.
2. Avoid repeatedly retrying the same unsuccessful indexed lookup.
3. Explain the available local repository inspection path, if supported.
4. Allow the developer to retry after repository context becomes available.
5. Clearly distinguish indexed analysis from local source inspection.

This flow is informed by the repository-indexing situation observed during the first Code0 experiment.

## 8. Expected Benefits

- Reduces the effort required to understand unfamiliar repositories.
- Helps new developers identify important source files.
- Provides a structured starting point for code exploration.
- Makes it easier to discover execution flows and tests.
- Supports faster project onboarding.

## 9. Success Metrics

| Metric | What it measures |
|---|---|
| Time to first useful answer | Time taken to understand the basic repository structure |
| Onboarding completion rate | Percentage of users completing the onboarding flow |
| Follow-up question rate | Whether users can continue exploring with context |
| Source reference usefulness | Whether suggested files help users investigate the repository |
| User satisfaction | Developer feedback on onboarding quality |

These are proposed metrics; no measured results are available yet.

## 10. Conclusion

The proposed Guided Repository Onboarding Assistant provides a structured way for developers to understand unfamiliar repositories.

The user flows and wireframes demonstrate how repository analysis, source exploration, and contextual follow-up questions could be combined into one onboarding experience.

The design should be validated with developers before implementation.