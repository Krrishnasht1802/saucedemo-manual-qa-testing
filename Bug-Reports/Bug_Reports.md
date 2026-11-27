# Bug Reports: SauceDemo E-Commerce Testing

**QA Engineer:** Krishna Bala Shrestha  
**Test Date:** 13th November, 2026  
**Environment:** Google Chrome (Desktop) / `https://www.saucedemo.com/`  
**Total Bugs Logged:** 9 (`1 Critical`, `2 High`, `6 Medium`, `0 Low`)

---

## Defect Summary Index

| Bug ID | Test Case ID | Module | Summary | Severity | Priority | Status |
|---|---|---|---|---|---|---|
| BUG-001 | TC_PRD_002 | Products | All 6 product cards display identical dog image for `problem_user` | Medium | High | Open |
| BUG-002 | TC_PRD_002 | Products / UI | Icons, prices, and buttons are misaligned for `visual_user` | Medium | Medium | Open |
| BUG-003 | TC_PRD_006 | Products / Sorting | Product sort dropdown fails to reorder items for `problem_user` | Medium | Medium | Open |
| BUG-004 | TC_PRD_007 | Performance | Inventory page takes ~5 seconds to load for `performance_glitch_user` | Medium | Low | Open |
| BUG-005 | TC_CRT_007 | Shopping Cart | Adding/removing specific items fails with JS console errors for `error_user` | High | High | Open |
| BUG-006 | TC_CHK_005 | Checkout / Validation | Checkout fields accept whitespace-only, symbols, and invalid formats | Medium | Medium | Open |
| BUG-007 | TC_CHK_008 | Checkout | Last Name input and `Finish` button fail to complete order for `error_user` | Critical | High | Open |
| BUG-008 | TC_EDG_001 | Edge Cases / Checkout | System permits checking out with an empty cart ($0.00 order) | High | High | Open |
| BUG-009 | TC_EDG_002 | Navigation / Cart | `Reset App State` clears cart badge but leaves `Remove` buttons unchanged | Medium | Medium | Open |

---

## Detailed Bug Reports

### BUG-001: All product cards display identical dog image for `problem_user`
* **Related Test Case:** `TC_PRD_002`
* **Module:** Product Browsing
* **Severity:** Medium | **Priority:** High
* **Environment:** Google Chrome (Desktop)
* **Steps to Reproduce:**
  1. Open `https://www.saucedemo.com/`.
  2. Enter Username `problem_user` and Password `secret_sauce`.
  3. Click **Login** and inspect the 6 product cards on `/inventory.html`.
* **Expected Result:** Each product displays its own distinct product image matching its title and description.
* **Actual Result:** All 6 product cards display the exact same dog image (`sl-404.jpg`).
* **Screenshot:**
  ![BUG-001 Screenshot](./screenshots/BUG-001.png)

---

### BUG-002: Header icons and product elements are visually misaligned for `visual_user`
* **Related Test Case:** `TC_PRD_002`
* **Module:** Product Browsing / UI
* **Severity:** Medium | **Priority:** Medium
* **Environment:** Google Chrome (Desktop)
* **Steps to Reproduce:**
  1. Log in to `https://www.saucedemo.com/` using `visual_user` / `secret_sauce`.
  2. Inspect the top header bar, product price alignment, and action buttons on `/inventory.html` and `/cart.html`.
* **Expected Result:** All icons, text, prices, and buttons are properly aligned per the baseline UI (`standard_user`).
* **Actual Result:** The hamburger menu icon and shopping cart icon are tilted/misplaced, and action buttons/prices are misaligned.
* **Screenshot:**
  ![BUG-002 Screenshot](./screenshots/BUG-002.png)

---

### BUG-003: Product sorting dropdown fails to reorder items for `problem_user`
* **Related Test Case:** `TC_PRD_006`
* **Module:** Product Sorting
* **Severity:** Medium | **Priority:** Medium
* **Environment:** Google Chrome (Desktop)
* **Steps to Reproduce:**
  1. Log in as `problem_user` / `secret_sauce`.
  2. On `/inventory.html`, click the sort dropdown and select **Price (low to high)**.
  3. Select **Name (Z to A)**.
* **Expected Result:** The product list reorders dynamically to match the chosen sorting rule.
* **Actual Result:** The dropdown label updates, but the product list order remains completely unchanged.
* **Screenshot:**
  ![BUG-003 Screenshot](./screenshots/BUG-003.png)

---

### BUG-004: ~5-second page load delay during login for `performance_glitch_user`
* **Related Test Case:** `TC_PRD_007`
* **Module:** Performance
* **Severity:** Medium | **Priority:** Low
* **Environment:** Google Chrome (Desktop)
* **Steps to Reproduce:**
  1. Open Chrome DevTools (`F12`) -> **Network** tab.
  2. Log in with `performance_glitch_user` / `secret_sauce`.
  3. Measure the time from clicking **Login** until `/inventory.html` finishes rendering.
* **Expected Result:** Login and inventory page load within an acceptable threshold (<2 seconds).
* **Actual Result:** The login action freezes for approximately 5 seconds before `/inventory.html` loads.
* **Screenshot:**
  ![BUG-004 Screenshot](./screenshots/BUG-004.png)

---

### BUG-005: Adding/removing specific products fails with JavaScript console errors for `error_user`
* **Related Test Case:** `TC_CRT_007`
* **Module:** Shopping Cart
* **Severity:** High | **Priority:** High
* **Environment:** Google Chrome (Desktop)
* **Steps to Reproduce:**
  1. Open Chrome DevTools (`F12`) -> **Console** tab.
  2. Log in with `error_user` / `secret_sauce`.
  3. Click **Add to cart** on all 6 items one by one, then try clicking **Remove** on added items.
* **Expected Result:** All items can be added to and removed from the cart smoothly with zero console errors.
* **Actual Result:** Clicking **Add to cart** on *Sauce Labs Bolt T-Shirt*, *Sauce Labs Fleece Jacket*, and *Test.allTheThings() T-Shirt* fails to add them (throwing uncaught JavaScript errors in Console), and **Remove** buttons fail to remove previously added items.
* **Screenshot:**
  ![BUG-005 Screenshot](./screenshots/BUG-005.png)

---

### BUG-006: Checkout form accepts whitespace-only, symbols, and invalid data formats
* **Related Test Case:** `TC_CHK_005`
* **Module:** Checkout / Form Validation
* **Severity:** Medium | **Priority:** Medium
* **Environment:** Google Chrome (Desktop)
* **Steps to Reproduce:**
  1. Log in as `standard_user`, add 1 item to cart, and click **Cart** -> **Checkout**.
  2. Enter spaces only (`"   "`) or special symbols/numbers (`"@123#"`) in **First Name**, **Last Name**, and letters (`"ABCDE"`) in **Zip/Postal Code**.
  3. Click **Continue**.
* **Expected Result:** Validation rejects whitespace-only inputs and non-alphabetic/invalid name and postal formats with clear error messages.
* **Actual Result:** The system accepts spaces, symbols, and invalid formats and proceeds directly to `/checkout-step-two.html`.
* **Screenshot:**
  ![BUG-006 Screenshot](./screenshots/BUG-006.png)
---
  ![BUG-006 Screenshot](./screenshots/BUG-006.1.png)

---

### BUG-007: Last Name field rejects input and `Finish` button is unresponsive during checkout for `error_user`
* **Related Test Case:** `TC_CHK_008`
* **Module:** Checkout Process
* **Severity:** Critical | **Priority:** High
* **Environment:** Google Chrome (Desktop)
* **Steps to Reproduce:**
  1. Log in as `error_user` / `secret_sauce` and add *Sauce Labs Backpack* to cart.
  2. Navigate to **Cart** -> **Checkout**.
  3. Attempt to type into **First Name**, **Last Name**, and **Postal Code**, then click **Continue**.
  4. On `/checkout-step-two.html`, click **Finish** (keep DevTools Console open).
* **Expected Result:** All fields accept text input and clicking **Finish** completes the order on `/checkout-complete.html`.
* **Actual Result:** Typing in **Last Name** fails to populate the field (throws console error), and clicking **Finish** on the Overview page is unresponsive—blocking order completion entirely.
* **Screenshot:**
  ![BUG-007 Screenshot](./screenshots/BUG-007.png)

---

### BUG-008: System allows checking out with an empty cart ($0.00 order)
* **Related Test Case:** `TC_EDG_001`
* **Module:** Edge Cases / Checkout
* **Severity:** High | **Priority:** High
* **Environment:** Google Chrome (Desktop)
* **Steps to Reproduce:**
  1. Log in as `standard_user` with **0 items** in the cart.
  2. Click the **Shopping Cart** icon (`/cart.html`).
  3. Click the **Checkout** button, fill shipping details, click **Continue**, and click **Finish**.
* **Expected Result:** The **Checkout** button should be disabled when the cart is empty, or display an error such as *"Your cart is empty."*
* **Actual Result:** The **Checkout** button remains active on an empty cart and allows completing a `$0.00` order (`Thank you for your order!`).
* **Screenshot:**
  ![BUG-008 Screenshot](./screenshots/BUG-008.png)

---

### BUG-009: `Reset App State` clears cart badge but leaves product buttons stuck on `Remove`
* **Related Test Case:** `TC_EDG_002`
* **Module:** Navigation / Cart State
* **Severity:** Medium | **Priority:** Medium
* **Environment:** Google Chrome (Desktop)
* **Steps to Reproduce:**
  1. Log in as `standard_user` and add 2 products to the cart on `/inventory.html`.
  2. Open the top-left **Hamburger Menu** and click **Reset App State**.
  3. Close the menu and observe the product cards on `/inventory.html`.
* **Expected Result:** Both the cart badge and all product buttons reset to their initial state (**Add to cart**).
* **Actual Result:** The cart badge clears (cart empties), but the buttons on previously added products remain visually stuck showing **Remove**.
* **Screenshot:**
  ![BUG-009 Screenshot](./screenshots/BUG-009.png)
