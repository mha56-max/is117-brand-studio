# Review 3 — Build — T-shirt

**Course:** IS117 Brand Studio  
**Project:** Clean Cut  
**Repository:** [mha56-max/is117-brand-studio](https://github.com/mha56-max/is117-brand-studio)  
**Status:** Build record and test plan. Complete the clearly marked live-build, order, and classmate-test evidence after running both versions.

## 1. Goal

I am comparing two storefront designs for the same fictional white T-shirt. Both versions should use the same product information, price, size choices, quantity behavior, and order data. The purpose is to see whether the design changes how easily someone understands the product and completes the demo purchase.

**Shopper:** A college student who wants a simple white T-shirt for everyday outfits. This audience is a working hypothesis, not validated customer research.

**Brand promise:** “A plain white tee, made simple to choose.”

**Shared product data for both versions**

| Field | Shared value |
|---|---|
| Product | Plain white T-shirt |
| Price | $28 USD (fictional demo price) |
| Sizes | S, M, L, XL |
| Quantity | Shopper can choose a positive whole number |
| Product facts | White T-shirt only; no unsupported claims about fabric, fit, sustainability, or delivery |
| Checkout | Demonstration only; no real payment or purchase |

## 2. The two versions

### Version A — Clean Cut Modernist

**Live link:** `ADD THE PUBLISHED VERSION A URL HERE`

This is the selected Clean Cut direction. It uses a restrained layout, clear hierarchy, generous spacing, and calm, direct copy. The goal is to make the product, price, size, quantity, and next action easy to find without extra distractions.

**Why I would launch it:** It matches the brand promise and Sage archetype. A shopper can focus on the product and make a choice without having to interpret a busy page.

### Version B — Postmodernist comparison

**Live link:** `ADD THE PUBLISHED VERSION B URL HERE`

This version should use a more expressive visual arrangement, such as stronger contrast, layered shapes, playful labels, or a less conventional layout. It must keep the same product, copy meaning, price, size choices, quantity controls, and purchase flow as Version A.

**Why compare it:** It helps me check whether a more expressive presentation makes the same product more memorable or whether it makes the shopping steps harder to follow.

### Fair-comparison rule

Only the visual presentation should change. The product data, price, form validation, quantity rules, order behavior, and order-history behavior should stay the same. Otherwise, I would not know whether a difference came from the design or from a different feature.

## 3. What the repository currently contains

The repository is [mha56-max/is117-brand-studio](https://github.com/mha56-max/is117-brand-studio), with `main` as its default branch.

I inspected the existing source files while preparing this record:

- `public/index.html` contains the Clean Cut product page, a $28 fictional demo price, size choices S/M/L/XL, and a demo-bag section.
- `public/shop.js` validates that a size is selected, adds the selected size to an in-memory bag, updates the bag count, and lets the visitor empty the bag.
- The current bag resets when the page reloads. It does not yet support a quantity input, a calculated order total, a demo checkout, or saved order history.
- `public/styleguide.html` is the live style-guide page.
- `public/studio.html` is the project overview page.
- `package.json` includes formatting, lint, server tests, Playwright browser tests, and a combined `npm run check` command.

The current source is a useful starting point, but it is **not yet evidence that both Build A/B versions or the complete demo-order flow are finished**. I will only mark a feature complete after I implement and test it.

## 4. Shared purchase behavior to build and check

Both versions should support the same steps:

1. Open the storefront and understand that the product and price are fictional classroom-demo information.
2. Select a size.
3. Enter a quantity.
4. Add the item to the demo bag.
5. See the selected size, quantity, unit price, and calculated total.
6. Try an invalid entry and receive a clear explanation.
7. Continue to a demo confirmation without entering real personal or payment information.
8. See a generated demo reference and total.
9. Reload the page in the same browser and find the same demo order in order history.

### Calculation

For the one-product demo:

`Line total = $28 × quantity`

If the quantity is 2, the demo total should be $56. This is an example calculation, not a completed order.

### Invalid-entry checks

| Test | Expected result |
|---|---|
| No size selected | Do not add the item; explain that a size is required |
| Quantity left blank | Do not continue; explain that quantity is required |
| Quantity is 0 | Reject it because quantity must be at least 1 |
| Quantity is negative | Reject it |
| Quantity contains letters or a decimal | Reject it; accept only a positive whole number |
| Valid size and quantity | Show the selected size, quantity, and correct total |

The error should be visible and understandable, not only shown through color. Keyboard users should be able to reach the controls and understand the error message.

## 5. Demo order and browser storage

The order flow is for a class demonstration only. It must not ask for or store a real name, email, phone number, home address, password, or payment information.

After a valid demo order, the page should show:

- A generated demo reference
- Product name
- Selected size
- Quantity
- Fictional unit price
- Calculated total
- Date/time of the demo

The order history should use browser storage, such as `localStorage`, so the same order can still be found after reloading the page in the same browser. The page should clearly label the information as a fictional demo order and provide a way to clear the local demo history.

**Order test evidence — fill in after testing**

| Evidence | Actual result |
|---|---|
| Demo reference | `ADD THE REFERENCE SHOWN BY YOUR TEST ORDER` |
| Demo total | `ADD THE TOTAL SHOWN BY YOUR TEST ORDER` |
| Size and quantity | `ADD THE SIZE AND QUANTITY USED` |
| Before reload | `RECORD WHAT THE CONFIRMATION SHOWED` |
| After reload | `RECORD WHETHER THE SAME REFERENCE AND TOTAL APPEARED IN HISTORY` |
| Browser used | `RECORD THE BROWSER` |

Do not use a made-up reference or claim that reload persistence works until you have tested it.

## 6. Same-purchase test in both versions

Use the same test values in A and B so the comparison is fair. For example, choose size M and quantity 2. Both versions should show a $56 demo total.

| Check | Version A | Version B |
|---|---|---|
| Product and price are clear | `NOT TESTED YET` | `NOT TESTED YET` |
| Size can be selected | `NOT TESTED YET` | `NOT TESTED YET` |
| Quantity can be entered | `NOT TESTED YET` | `NOT TESTED YET` |
| Correct total is shown | `NOT TESTED YET` | `NOT TESTED YET` |
| Invalid entry is explained | `NOT TESTED YET` | `NOT TESTED YET` |
| Demo confirmation appears | `NOT TESTED YET` | `NOT TESTED YET` |
| Order survives reload | `NOT TESTED YET` | `NOT TESTED YET` |
| Keyboard use is understandable | `NOT TESTED YET` | `NOT TESTED YET` |
| Narrow/mobile view is usable | `NOT TESTED YET` | `NOT TESTED YET` |

## 7. Classmate usability test

Ask one classmate to try the same purchase in both versions without coaching. Give the same task for each version:

> “Please choose a size, order two of the white T-shirt in this demo, and tell me when you think you are finished.”

Do not explain where to click while they are testing. Observe first, then ask what felt clear or confusing.

**Classmate test record — complete after the test**

- Date:
- Classmate identifier (first name or initials only, if they agree):
- Task given:
- Version A: where they hesitated:
- Version A: what they completed successfully:
- Version B: where they hesitated:
- Version B: what they completed successfully:
- Which version they preferred:
- Their reason:
- One change I would make based on the observation:

Do not invent peer feedback. If a classmate is not available yet, record that the test is pending and ask Professor Williams how to document the outstanding requirement.

## 8. My launch decision

**Current planned choice: Version A — Clean Cut Modernist.**

I expect A to be the stronger launch direction because it matches the brand promise, calm/clear/honest voice, and Sage archetype. Its simpler hierarchy should help the shopper find the product details and purchase controls.

I will confirm or revise this decision after both versions have the same working features and I have observed the classmate's uncoached test. If Version B leads to fewer hesitations, I should take that evidence seriously rather than choosing A only because it was my first preference.

**Final decision after testing:** `ADD YOUR FINAL CHOICE AND THE EVIDENCE THAT SUPPORTS IT`.

## 9. Checks and AI assistance

The repository has a prepared check command:

```bash
npm run check
```

It runs formatting checks, linting, server tests, and Playwright browser tests. A successful automated test only supports the behavior it actually checks; it does not replace my own browser inspection or the classmate test.

**Record actual results here after running the checks:**

- `npm run check`: `NOT RUN FOR THIS BUILD YET`
- Browser and viewport checked:
- Keyboard observations:
- Mobile/narrow-screen observations:
- Invalid-entry result:
- Reload/order-history result:

**How AI helped:** AI helped me organize the comparison, plan the shared purchase flow, think through invalid-input cases, and prepare a checklist for the tests. I am responsible for checking the actual code, running the tests, observing the browser, and deciding which design to keep. I should not report an AI suggestion as a test result.

## 10. GitHub feedback and revisions

Review any GitHub issue or pull-request feedback and decide whether each item should be fixed now, investigated, saved for later, or declined. Explain the reason. If a reviewer needs to retry a change, ask them to do so before closing the related issue or pull request.

| Feedback / issue | My decision | Reason | Commit or PR link | Retry requested? |
|---|---|---|---|---|
| `ADD REAL FEEDBACK OR WRITE “NO FEEDBACK RECEIVED YET”` | `FIX / INVESTIGATE / SAVE FOR LATER / DECLINE` | `EXPLAIN` | `LINK` | `YES / NO / N/A` |

If I am waiting for a reviewer, I will record when I asked and contact Professor Williams rather than claiming the review is complete.

## 11. Project links and setup

- Repository: https://github.com/mha56-max/is117-brand-studio
- Main branch: https://github.com/mha56-max/is117-brand-studio/tree/main
- Current storefront source: https://github.com/mha56-max/is117-brand-studio/blob/main/public/index.html
- Current shop behavior: https://github.com/mha56-max/is117-brand-studio/blob/main/public/shop.js
- Style guide source: https://github.com/mha56-max/is117-brand-studio/blob/main/public/styleguide.html
- Project overview: https://github.com/mha56-max/is117-brand-studio/blob/main/public/studio.html

The repository README explains setup. In the project folder, install dependencies with `npm ci`, run the prepared checks with `npm run check`, and start the local development server with `npm run dev`. Publishing to GitHub Pages is a separate step; a local page is not a live published version.

## 12. Final submission link

After both versions are published and the project record is updated, paste one direct link to this Build A/B section in the existing project record:

`ADD THE DIRECT LINK TO THIS BUILD A/B SECTION HERE`

The final record should keep both live version links, repository/setup information, actual check results, demo order reference and total, classmate observations, and the final launch decision together.
