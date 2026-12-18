# Assignment No. 3 – Bug Reporting

## Intern & Program Details
- **Name:** Amna Mazhar
- **Program:** 10Pearls Shine Internship — SQA (Manual + Automation)
- **Assignment:** Assignment No. 3 – Bug Reporting & Release Notes
- **Test Date:** December 18, 2026

---

## Project Overview
This repository contains the manual bug reporting deliverable completed as part of the 10Pearls Shine SQA Internship. Exploratory testing was performed across **5 web applications** to identify functional, validation, UI/visual, and usability defects. All findings are documented using an industry-standard bug report format alongside a structured Release Notes summary.

### Applications Tested
1. **TutorialsNinja Demo** — `https://tutorialsninja.com/demo`
2. **Buggy Cars Rating** — `https://buggy.justtestit.org`
3. **OrangeHRM Demo** — `https://opensource-demo.orangehrmlive.com`
4. **ParaBank** — `https://parabank.parasoft.com/parabank`
5. **OpenCart Demo** — `https://demo.opencart.com/`

---

## Repository Contents
- `Amna_Mazhar_Assignment3.xlsx` — Complete Excel workbook containing three tabs:
  - **Bug Reports:** Detailed log of all 29 defects (`BUG-001` to `BUG-029`) including Bug ID, Application, Module, Bug Type, Title/Summary, Description, Steps to Reproduce, Expected Result, Actual Result, Severity, Priority, Environment, Status, and Reported Date.
  - **Release Notes:** Automated summary tables (`COUNTIF` formulas), severity distribution chart, high/critical defect highlights, quality observations, and release recommendation.
  - **Website Summary:** Application-wise breakdown of total and severity-level defect counts across all 5 tested websites.

---

## Bug Summary (29 Total Defects)

### By Severity
| Severity | Count | Share |
| :--- | :---: | :---: |
| **Critical** | 1 | 3.4% |
| **High** | 5 | 17.2% |
| **Medium** | 10 | 34.5% |
| **Low** | 13 | 44.8% |
| **Total** | **29** | **100.0%** |

### By Bug Type
| Bug Type | Count | Share |
| :--- | :---: | :---: |
| **Functional** | 10 | 34.5% |
| **Validation** | 7 | 24.1% |
| **UI / Visual** | 6 | 20.7% |
| **Usability** | 6 | 20.7% |
| **Total** | **29** | **100.0%** |

---

## Key Critical & High Severity Issues
- **BUG-020 (Critical — ParaBank):** Transfer Funds allows submitting negative dollar amounts (e.g., `-100`), reversing funds between accounts.
- **BUG-002 (High — TutorialsNinja Demo):** False green *Success* banner displayed when adding quantity `-1` to the cart while the cart remains empty.
- **BUG-011 (High — Buggy Cars Rating):** Logout button does not end the session; the session token remains active in browser storage.
- **BUG-012 (High — Buggy Cars Rating):** Pagination page 2 repeats the exact same 5 car rows from page 1.
- **BUG-022 (High — ParaBank):** Bill Pay lacks proper inline validation for alphabetic Amount input, triggering a generic error page.
- **BUG-027 (High — OpenCart Demo):** Out-of-stock products can still be added directly to the shopping cart from product listing cards.

---

## Test Environment
- **OS:** Windows 11 Pro
- **Browsers:** Google Chrome (Latest), Microsoft Edge, Mozilla Firefox
- **Viewports:** Desktop (`1280px` / `1024px`) and Mobile (`375px`)
- **Tools Used:** Microsoft Excel, GitHub

---

## Release Recommendation
Basic navigation and login workflows function reliably across the tested demo sites. However, due to the **Critical** negative-amount fund transfer defect (`BUG-020`), **High** severity defects affecting cart integrity, logout security, pagination, and input validation (`BUG-002`, `BUG-011`, `BUG-012`, `BUG-022`, `BUG-027`), and potential input sanitization risks (`BUG-010`), these modules are **not recommended for production release** until the identified issues are fixed and re-tested. Low-severity UI, typo, accessibility, and usability defects can be scheduled for a follow-up maintenance patch.
