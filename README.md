# AI-Assisted QA Automation Framework

A QA framework that takes a product from requirements review to release report, with AI agents doing the heavy work and a person approving the key decisions.

> This repository is an overview. The source code is private and can be shown on request.

## Tech stack
| Area | Tools |
|---|---|
| Web and API testing | Playwright, TypeScript |
| Mobile testing | WebdriverIO, Appium (Android emulator) |
| AI assistance | Claude Code, 9 specialised agents, one skill per QA phase |
| CI | GitHub Actions (web and API) |

## Highlights
- **10-phase QA workflow** from requirements review to release report.
- **Approval gates:** unresolved requirement gaps, UI findings and bug publishing each need a person's approval.
- **Traceability** from requirement to test case to result, stored as CSV and exported to Excel.
- **Risk-based depth:** high-risk requirements get valid, invalid, edge, API and end-to-end cases.
- **Flaky test tracking:** a case that passes only on retry is marked Flaky and its first failure is kept.
- **Maintainable design:** Page Objects, API clients and Screen Objects.
- **Run by tag or ID:** one command runs a module, a test type, a priority, a user type or a single case.

## Workflow
```mermaid
flowchart LR
  P0[0 New project] --> P1[1 Requirements review] --> P2[2 Design review] --> P3[3 Decisions]
  P3 --> P4[4 Planning and risk] --> P5[5 Test case design] --> P6[6 Automation]
  P6 --> P7[7 Execution] --> P8[8 Bug reporting] --> P9[9 Retest] --> P10[10 Release report]
```
Phase 0 is a one-time setup; phases 1 to 10 are the QA cycle.

## Current status
The framework ships with a demo Login module that targets public practice sites (Sauce Demo and Restful Booker). The mobile specs are a scaffold that needs a real APK.

## Sample report
Demo run of the web and API tests against the public practice sites: 29 of 29 passed (31 December 2026).

![Playwright HTML report showing 29 passed tests](report.png)
