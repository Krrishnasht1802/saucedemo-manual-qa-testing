# Test Execution Report: SauceDemo E-Commerce

**Project:** SauceDemo E-Commerce Manual Testing  
**QA Engineer:** Krishna Bala Shrestha  
**Execution Date:** 13th November, 2026  
**Environment:** Google Chrome (Desktop) & Mobile Viewport (`375x667`)  
**Reference Test Suite:** [SauceDemo_Test_Cases.csv](../02-Test-Cases/SauceDemo_Test_Cases.csv)

---

## 1. Overall Execution Summary

| Metric | Count | Percentage |
|---|---|---|
| **Total Test Cases Planned** | 36 | 100.0% |
| **Total Test Cases Executed** | 36 | 100.0% |
| **Passed** | 28 | **77.8%** |
| **Failed** | 8 | **22.2%** |
| **Blocked** | 0 | 0.0% |
| **Not Run** | 0 | 0.0% |
| **Total Defects Logged** | **9** | *(TC_PRD_002 logged 2 defects)* |

---

## 2. Execution Breakdown by Module

| Module | Total | Pass | Fail | Blocked | Pass Rate (%) | Bugs Logged |
|---|---|---|---|---|---|---|
| **Login & Authentication** (`SC_LOG`) | 9 | 9 | 0 | 0 | **100.0%** | 0 |
| **Product Browsing & Sorting** (`SC_PRD`) | 7 | 4 | 3 | 0 | **57.1%** | 4 (`BUG-001`, `BUG-002`, `BUG-003`, `BUG-004`) |
| **Shopping Cart Functionality** (`SC_CRT`) | 7 | 6 | 1 | 0 | **85.7%** | 1 (`BUG-005`) |
| **Checkout & Form Validation** (`SC_CHK`) | 8 | 6 | 2 | 0 | **75.0%** | 2 (`BUG-006`, `BUG-007`) |
| **Navigation & Edge Cases** (`SC_EDG`) | 5 | 3 | 2 | 0 | **60.0%** | 2 (`BUG-008`, `BUG-009`) |
| **Total** | **36** | **28** | **8** | **0** | **77.8%** | **9** |

---

## 3. Execution Breakdown by Priority

| Priority | Total | Pass | Fail | Pass Rate (%) |
|---|---|---|---|---|
| **P0 (Critical / Smoke)** | 9 | 9 | 0 | **100.0%** |
| **P1 (High)** | 19 | 14 | 5 | **73.7%** |
| **P2 (Medium / Edge)** | 8 | 5 | 3 | **62.5%** |
| **Total** | **36** | **28** | **8** | **77.8%** |

---

## 4. Defect Severity Breakdown

| Severity | Count | Percentage | Bug IDs |
|---|---|---|---|
| **Critical** | 1 | 11.1% | `BUG-007` |
| **High** | 2 | 22.2% | `BUG-005`, `BUG-008` |
| **Medium** | 6 | 66.7% | `BUG-001`, `BUG-002`, `BUG-003`, `BUG-004`, `BUG-006`, `BUG-009` |
| **Low** | 0 | 0.0% | — |
| **Total** | **9** | **100.0%** | |

---

## 5. Failed Test Cases Traceability

| Test Case ID | Priority | Bug ID(s) | Summary of Failure |
|---|---|---|---|
| `TC_PRD_002` | P1 | `BUG-001`, `BUG-002` | Broken/duplicate product images (`problem_user`); misaligned UI (`visual_user`) |
| `TC_PRD_006` | P2 | `BUG-003` | Product sort dropdown does not reorder items (`problem_user`) |
| `TC_PRD_007` | P2 | `BUG-004` | ~5-second login/inventory load delay (`performance_glitch_user`) |
| `TC_CRT_007` | P1 | `BUG-005` | Add/Remove actions fail on 3 items with JS console errors (`error_user`) |
| `TC_CHK_005` | P2 | `BUG-006` | Checkout accepts spaces-only, symbols, and invalid data formats |
| `TC_CHK_008` | P1 | `BUG-007` | Last Name input and `Finish` button fail to complete order (`error_user`) |
| `TC_EDG_001` | P1 | `BUG-008` | Empty-cart checkout allowed ($0.00 order completion) |
| `TC_EDG_002` | P1 | `BUG-009` | `Reset App State` does not reset `Remove` buttons on inventory page |

---

## 6. Final Assessment & Sign-Off
* **Core Strength:** `P0` smoke flows (`100%` pass) and `standard_user` happy-path checkout calculations work reliably.
* **Primary Risk Areas:** Error-handling personas (`error_user`), catalog integrity (`problem_user`), form validation (`BUG-006`), and state/cart edge cases (`BUG-008`, `BUG-009`).
* **Release Decision:** **NO-GO** — Fix `BUG-007` (Critical), `BUG-005` (High), and `BUG-008` (High) before scheduling regression testing.
