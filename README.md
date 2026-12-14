# SauceDemo Manual Testing Project

Manual testing of the **SauceDemo (Swag Labs)** e-commerce web application: test planning, test case design, execution, defect reporting and test summary reporting.

**Application under test:** https://www.saucedemo.com
**Tester:** Supriya Prakash Tuppad
**Type of testing:** Functional, Integration, Regression, Usability, Responsive (mobile-view) and Cross-browser testing

---

## Project Scope

| Module | What was tested |
|---|---|
| Login | Valid / invalid credentials, empty fields, locked-out user, case sensitivity, direct URL access |
| Inventory | Product listing, sorting (name and price), product images and details |
| Cart | Add / remove items, badge count, persistence, empty-cart checkout |
| Checkout | Field validation, boundary values, price and 8% tax calculation, order confirmation |
| Navigation & Session | Menu, logout, browser Back after logout, reset app state, footer links |
| Compatibility | Mobile (375x667) and tablet (768x1024) views, orientation change, Chrome / Firefox / Edge |

## Deliverables

All deliverables are in one workbook: [`docs/SauceDemo_Manual_Testing_Project.xlsx`](docs/SauceDemo_Manual_Testing_Project.xlsx)

| Sheet | Description |
|---|---|
| Project Overview | Project details, environment and process |
| Test Plan | Objective, scope, approach, entry/exit criteria, risks, severity and priority definitions |
| Requirements | 14 requirements derived from the application's behaviour |
| Test Cases | 62 test cases with steps, test data, expected and actual results |
| RTM | Requirement Traceability Matrix mapping requirements to test cases |
| Defect Log | Defects with severity, priority, steps to reproduce and status |
| Test Summary | Pass / fail counts, module-wise results and defect summary |

## Test Design Techniques Used

- Equivalence Partitioning
- Boundary Value Analysis
- Decision Table (login credential combinations)
- State Transition (cart and login states)
- Error Guessing

## Test Execution Summary

> Fill this table from the **Test Summary** sheet after you finish execution.

| Total test cases | Passed | Failed | Blocked | Pass % |
|---|---|---|---|---|
| 62 | [ ] | [ ] | [ ] | [ ] |

| Severity | Defects |
|---|---|
| Critical | [ ] |
| High | [ ] |
| Medium | [ ] |
| Low | [ ] |

## Key Defects Found

> Replace with the defects you reproduced yourself. Add a screenshot from `screenshots/defects/` for each.

| ID | Title | Severity | Screenshot |
|---|---|---|---|
| DEF_001 | [title] | [severity] | [link to screenshot] |
| DEF_002 | [title] | [severity] | [link to screenshot] |

## Environment

- OS: [Windows / macOS]
- Browsers: Chrome, Firefox, Edge (latest versions)
- Device emulation: Chrome DevTools (iPhone SE, iPad)
- Tools: Microsoft Excel, Chrome DevTools, Git and GitHub

## Repository Structure

```
SauceDemo-Manual-Testing/
├── README.md
├── docs/
│   └── SauceDemo_Manual_Testing_Project.xlsx
└── screenshots/
    ├── defects/       # evidence for each defect
    └── execution/     # sample test execution screenshots
```

## What I Learned

- Deriving requirements from application behaviour and mapping them to test cases with an RTM
- Designing positive, negative and boundary test cases using standard techniques
- Writing clear defect reports with severity, priority and reproducible steps
- Preparing a test summary report from execution results
