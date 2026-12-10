# Review 2 — Plan: T-shirt

**Course:** FA26-IS117007  
**Project:** Clean Cut  
**Assignment:** Review 2 — Plan — T-shirt

> This is the project planning record. Features and peer feedback marked as planned or pending are not being claimed as complete.

## 1. Shopper, promise, and two store directions

**Primary shopper:** A college student who wants one good basic white T-shirt for everyday outfits and values a simple shopping experience.

**Secondary audience to consider:** A gift buyer who needs clear sizing information before choosing.

These are audience hypotheses, not validated customer research.

**Brand promise:** Clean Cut — “A plain white tee, made simple to choose.”

The brand voice is calm, clear, and honest. The Sage archetype supports a grounded, trustworthy experience without hype.

### Design A — Modernist (chosen)

- Clean grid, generous spacing, restrained black-and-white palette, clear typography, and a focused product image.
- The shopper can find product information, size choices, and the next action without distractions.
- This direction fits the brand promise and the needs of a busy student.
- I chose it because the uncluttered layout feels comfortable and makes the decision feel manageable.

### Design B — Postmodernist (comparison)

- More expressive layout, playful shapes, varied scale, and a more energetic composition.
- It would show the same shirt, product information, headline, supporting copy, and main action as Design A.
- It provides a useful contrast, but extra visual elements could distract from the product and size selection.

**Decision:** Continue with Design A. It best supports the goal of making a basic shirt simple to choose.

### Two honest persuasion ideas

1. **Commitment and consistency:** The shopper chooses a size before adding the shirt to the demo bag. This is a clear, voluntary next step.
2. **Liking:** Calm, friendly wording such as “Choose your size” and “Add to the bag” makes the page approachable without pressure.

I will not use fake reviews, false scarcity, unsupported product claims, or misleading urgency.

### Tools and why

- **HTML** for page structure and accessible form controls.
- **CSS** for shared colors, typography, spacing, and responsive layouts.
- **JavaScript** for size selection, demo bag behavior, and the planned demo checkout.
- **GitHub and GitHub Pages** for version control and publishing the class prototype.
- **Browser tools and project checks** for testing behavior and layout.

The current project uses HTML, CSS, and JavaScript. I can explain React ideas using this site without claiming the current site is built with React.

## 2. User stories and acceptance checks

| User story | Why it matters | How I will tell it works |
|---|---|---|
| As a college student, I want to understand the shirt and see its price so I can decide whether to continue. | The shopper needs clear product information. | Product name, image, fictional demo price, and demo notice are visible and readable on desktop and phone. |
| As a shopper, I want to select a size before adding the shirt so the bag reflects my choice. | The shopper should control the selected option. | Selecting S, M, L, or XL and adding the shirt shows that size and updates the bag count. Submitting without a size shows a clear error. |
| As a shopper, I want to review the item and total so I can confirm what I selected. | A review step prevents confusion. | The bag shows the selected size, quantity, and correct calculated demo total. |
| As a shopper, I want to complete a clearly labeled demo checkout so I can see an order confirmation without making a real purchase. | The class project can demonstrate an order flow safely. | The demo creates a confirmation with a reference number and total. No payment is processed and no real order is placed. |
| As a shopper, I want to reload the page and still see the same demo confirmation. | The confirmation should remain consistent. | After reload, the same reference number, item details, and total appear. A clear-demo option removes the saved record. |

## 3. Demo checkout and JavaScript storage plan

**Current status:** The storefront has a size selector and temporary demo bag. The current bag resets when the page reloads. There is no persistent checkout yet.

**Planned flow:**

1. Shopper selects a size.
2. JavaScript adds that size to the demo bag.
3. Shopper reviews the item and demo total.
4. Shopper chooses “Continue to demo checkout.”
5. JavaScript creates a unique demo reference and saves the order object in browser local storage.
6. The confirmation screen displays the saved reference and total.
7. On reload, JavaScript reads the same saved object and restores the same confirmation.

The saved demo object will contain only:
- A generated reference, such as CC-DEMO-10482.
- Fictional product name, selected size, quantity, and demo unit price.
- Calculated demo total.
- Creation timestamp.

JavaScript will save the reference and total together under a storage key such as cleancut-demo-order. On page load, it will read and parse that saved object. It will not generate a new reference each time the page reloads. The confirmation will display the saved total so it remains tied to the same reference.

**Privacy boundary:** The prototype will not request or store a real name, email, phone number, home address, payment details, password, or account information. It will clearly state that the order is fictional and no real purchase takes place. A reset option will remove the demo record from that browser.

## 4. React documentary connection

The documentary explains that a component is a reusable part of a page and state is information that can change.

On Clean Cut, the header, product information, size selector, and demo bag are separate sections with different responsibilities. In a React version, these could become reusable components such as SiteHeader, ProductDetails, SizeSelector, and DemoBag.

State is information that changes as a shopper interacts. The selected size changes when the shopper chooses S, M, L, or XL. The bag count and selected item change when the shopper adds the shirt. In the current HTML and JavaScript version, JavaScript updates these values directly; in React, state could manage those changes and trigger the page to update.

## 5. AI review, accessibility, privacy, and measurement

### AI review process

I will ask AI to review one decision at a time: shopper and promise, visual directions, user stories, then demo checkout and testing. I will read each suggestion, compare it with my research and decisions, and revise or reject suggestions that do not fit Clean Cut. I will clarify the plan and acceptance checks before asking for code. After code is proposed, I will inspect it, run the project checks, and test the actual site. I will disclose AI help and distinguish my decisions from AI suggestions.

### Keyboard check

- Use Tab and Shift+Tab through navigation, size choices, bag actions, and checkout.
- Confirm the focus indicator is visible.
- Use Space or Enter to select a size and activate buttons.
- Check that validation and confirmation messages are understandable.

### Phone check

- Test at a narrow mobile viewport.
- Confirm there is no horizontal scrolling.
- Check that the product image, text, size choices, buttons, bag, and confirmation remain readable and usable.
- Test the full demo flow on the narrow layout.

### Protecting private data

This is a fictional class storefront. It will not collect real contact details, addresses, payment details, passwords, or accounts. Browser storage will contain only the generated demo reference, fictional item details, demo total, and timestamp. No real order is placed.

### Measurement plan

**What I would measure:** How many visitors successfully complete the demo checkout after selecting a size.

**Possible tool:** A privacy-conscious event counter or a privacy-focused analytics tool such as Plausible, configured without personal data. Analytics have not been installed or enabled. For a class test, I can also record successful completions manually during usability testing.

## 6. Classmate feedback and revision

**Status: Pending.** I still need to ask a classmate to explain one user story in their own words and describe how they would test it.

I will ask:
1. What is the shopper trying to do?
2. What result would prove the story works?
3. Is the demo checkout clearly different from a real purchase?
4. Is the acceptance check specific enough to test?

| Actual peer feedback | Decision | Revision or reason |
|---|---|---|
| Add the classmate's actual comment after the review. | Pending | Do not mark complete until the review happens. |

After the review, I will record the actual feedback, decide what to revise or keep, and link any related GitHub issue or pull request. I will ask the reviewer to retry a changed item before closing the issue.

## 7. Current project links and status

- **Personal repository:** https://github.com/mha56-max/is117-brand-studio
- **Research:** [RESEARCH.md](RESEARCH.md)
- **Brand decisions:** [SPEC.md](SPEC.md)
- **AI learning record:** [LEARNING.md](LEARNING.md)
- **Storefront source:** [public/index.html](public/index.html)
- **Style guide source:** [public/styleguide.html](public/styleguide.html)

**Already documented:** Clean Cut brand direction, modernist choice, honest persuasion ideas, keyboard and narrow-screen observations, and 10 passing end-to-end tests from the earlier checkpoint.

**Still planned:** The persistent demo checkout and saved confirmation, and the classmate review. These will only be marked complete after implementation and testing.

## 8. Final plan decision

I will continue with the modernist Clean Cut direction because its simple layout, calm voice, and clear size selection support the promise: **“A plain white tee, made simple to choose.”** My next development step is the demo checkout, using fictional data and checking that the same reference and total appear after a reload.
