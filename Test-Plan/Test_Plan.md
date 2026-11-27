# Test Plan: SauceDemo E-Commerce Web Application

**Document Version:** 1.0  
**Created By:** Krishna Bala Shrestha  
**Created Date:** 13th November, 2026  
**Peer Review By:** Self-Reviewed  
**Application Under Test (AUT):** SauceDemo (Swag Labs) — `https://www.saucedemo.com/`

---

## 1. Objective
Verify the functional correctness, form validation, UI consistency, session handling, and edge-case resilience of the SauceDemo e-commerce platform across all provided test user personas prior to release.

---

## 2. Scope of Testing

### In Scope
1. **User Authentication & Session Security:** Valid/invalid login, locked-out user restriction, mandatory field validation, password masking, logout, and unauthorized direct URL blocking (`/inventory.html`).
2. **Product Browsing, Details & Sorting:** Product card metadata (image, title, description, price), product detail navigation, and sorting (`Name A–Z`, `Name Z–A`, `Price low–high`, `Price high–low`).
3. **Shopping Cart Functionality:** Adding/removing single and multiple items, badge count synchronization, `Continue Shopping`, and cart persistence across page refresh.
4. **Checkout Process & Calculations:** End-to-end checkout (`Information` -> `Overview` -> `Complete`), 8% tax calculation accuracy, `Cancel` navigation, and `Back Home` cart reset.
5. **Form Validation & Edge Cases:** Empty-field errors, whitespace/symbol input handling, empty-cart checkout prevention, `Reset App State`, hamburger menu/footer links, and mobile viewport responsiveness (`375x667`).

### Out of Scope
* **User Registration & Keyword Search Bar:** SauceDemo v1 does not implement self-service account signup, password recovery, or a product search bar; these features are formally excluded from scope.
* **Real Payment Gateway Processing:** Checkout Step 2 does not process live credit card transactions.
* **Load, Stress & Penetration Testing:** Non-functional security/load testing beyond basic latency observation (`performance_glitch_user`) is out of scope.

---

## 3. Test Environment & Tools
* **Test URL:** `https://www.saucedemo.com/`
* **Browser / OS:** Google Chrome (Latest) on Desktop
* **Responsive Viewport:** Chrome DevTools Device Toolbar (`375x667` iPhone SE viewport)
* **Developer Tools:** Chrome DevTools (`F12` Console & Network tabs for capturing JavaScript/HTTP errors)
* **Test Management & Defect Tracking:** Excel / CSV (`SauceDemo_Test_Cases.xlsx`), Markdown Bug Reports, GitHub

### Test Accounts Used (Password: `secret_sauce`)
* `standard_user` — Baseline functional flows & edge cases
* `locked_out_user` — Account lockout validation
* `problem_user` — Catalog, sorting, and form defect verification
* `performance_glitch_user` — Page load latency evaluation
* `error_user` — Error handling & checkout resilience
* `visual_user` — UI layout and alignment inspection

---

## 4. Test Strategy & Types
* **Black-Box Functional Testing:** Equivalence partitioning and boundary/edge-case testing for login and checkout forms.
* **Negative Testing:** Invalid credentials, blank required fields, direct route access while logged out, and empty-cart checkout.
* **Exploratory & UI Testing:** Multi-persona visual inspection and responsive viewport verification.

---

## 5. Entry & Exit Criteria

### Entry Criteria
* Application URL (`https://www.saucedemo.com/`) is accessible and responsive.
* All 36 test cases are written, mapped to modules, and reviewed.
* Test accounts and browser environments are ready.

### Exit Criteria
* 100% of planned test cases (36/36) are executed.
* All Critical and High-severity defects are documented with reproducible steps and screenshot evidence.
* Test Execution Report and Testing Summary with Go/No-Go recommendation are completed.

---

## 6. Risks & Mitigation
* **Risk:** Test data resets on browser session clear (`localStorage`/cookies).  
  **Mitigation:** Execute multi-step cart/checkout scenarios within continuous sessions and re-verify persistence explicitly (`TC_CRT_006`).
* **Risk:** Intentional defects across special user personas could mask core bugs.  
  **Mitigation:** Clearly separate `standard_user` baseline results from persona-specific bugs in all reports.
