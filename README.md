# SauceDemo E-Commerce Manual QA Testing Portfolio

End-to-end manual quality assurance testing project for the **[SauceDemo (Swag Labs)](https://www.saucedemo.com/)** e-commerce web application. This repository demonstrates structured test planning, test case design, defect tracking with reproducible evidence, execution reporting, and release readiness assessment.

---

## Project Deliverables

| Deliverable | File | Description |
|---|---|---|
| **1. Test Plan** | [Test_Plan.md](./01-Test-Plan/Test_Plan.md) | Scope, out-of-scope rationale, test strategy, environments, entry/exit criteria, and risks |
| **2. Test Cases (36)** | [SauceDemo_Test_Cases.csv](./02-Test-Cases/SauceDemo_Test_Cases.csv) / [.xlsx](./02-Test-Cases/SauceDemo_Test_Cases.xlsx) | 36 positive, negative, validation, UI, and edge-case tests across 5 modules |
| **3. Bug Reports (9)** | [Bug_Reports.md](./03-Bug-Reports/Bug_Reports.md) | Detailed defect reports (`BUG-001` to `BUG-009`) with severity, priority, and screenshots |
| **4. Test Execution Report** | [Test_Execution_Report.md](./04-Test-Execution-Report/Test_Execution_Report.md) | Module-wise & priority-wise pass/fail metrics and defect traceability |
| **5. Testing Summary** | Included below | Executive release summary and Go / No-Go recommendation |

---

## Testing Summary (Executive Overview)

* **Application Under Test:** [https://www.saucedemo.com/](https://www.saucedemo.com/)
* **QA Engineer:** Krishna Bala Shrestha
* **Test Cycle Date:** 13th November, 2026
* **Environment Tested:** Google Chrome (Desktop) & Mobile Viewport (`375x667` via Chrome DevTools)
* **User Personas Covered:** `standard_user`, `locked_out_user`, `problem_user`, `performance_glitch_user`, `error_user`, `visual_user`

### Key Metrics at a Glance
* **Total Test Cases Executed:** 36 / 36 (100%)
* **Passed:** 28 (**77.8%**)
* **Failed:** 8 (**22.2%**)
* **Blocked:** 0 (0%)
* **Total Defects Logged:** 9 (`1 Critical`, `2 High`, `6 Medium`, `0 Low`)

### Key Findings & Risks
1. **Core Happy Path (`standard_user`) Works, Edge Cases Fail:** Standard login, browsing, sorting, cart updates, tax calculation (8%), and checkout succeed—but the site allows **empty-cart checkout (`BUG-008`)**, accepts **invalid/spaces-only checkout inputs (`BUG-006`)**, and fails to reset product buttons after **`Reset App State` (`BUG-009`)**.
2. **Checkout & Cart Blockers (`error_user`):** Users encounter JavaScript console errors when adding/removing specific items (`BUG-005`) and cannot enter Last Name or click `Finish` to complete checkout (`BUG-007`).
3. **Catalog, Sorting & UI Defects (`problem_user` / `visual_user` / `performance_glitch_user`):** Duplicate product images (`BUG-001`), misaligned UI controls (`BUG-002`), broken product sorting (`BUG-003`), and ~5-second load delays (`BUG-004`).

### Release Recommendation: **NO-GO**
Recommend **holding production release** until Critical and High-severity defects—specifically **`BUG-007`** (blocked checkout completion), **`BUG-005`** (cart action JS failures), and **`BUG-008`** (empty-cart $0.00 checkout allowed)—are resolved and regression tested.
