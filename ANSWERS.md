# ANSWERS.md



## 1. How to Run

No installation required.

**Simplest:** Double-click `index.html` — opens directly in any browser.

**With a local server:**
```bash
npx serve .
```
Then visit `http://localhost:3000`.

Alternatively, use VS Code's Live Server extension (right-click `index.html` → Open with Live Server).

No deployed URL for this submission. Project built by Ahmed.

---

## 2. Stack & Design Choices

**Stack:** Vanilla HTML, CSS, and JavaScript — no frameworks, no build tools. For a single-screen calculator with no routing or complex state, a framework would add overhead without benefit. Every interaction here is a direct DOM update triggered by an input event, which vanilla JS handles cleanly.

**Visual Decision 1 — Two-column layout with results on the right**

The inputs (bill, tip, people) are on the left and the results panel is on the right, always visible. I chose this over a stacked top-to-bottom layout because the user's eye naturally moves left-to-right: enter a value, immediately see the result update on the right without scrolling. The result panel stays in the viewport at all times on desktop, so the feedback loop is instant. On mobile (under 600px), the layout stacks vertically and the results panel moves *above* the inputs so the user sees the output first and then adjusts below.

**Visual Decision 2 — Ceiling rounding highlighted in the per-person card**

The per-person card is visually distinct (gold accent color, larger font) from the other two result cards (tip amount, grand total). I made this the hero number because it's the *only* number people actually care about when splitting — the rest are context. The small "Amounts rounded up to nearest paisa" note sits directly below this card, so the rounding policy is explained next to the number it affects, not buried in a tooltip or docs.
I chose Rs as the currency because I am based in Pakistan.
I chose a dark theme because it is easier on the eyes during long use.

---

## 3. Responsive & Accessibility

**Responsive behavior:**

On a 360px phone: the two-column grid collapses to a single column. The results panel reorders to appear above the input fields (via `order: -1`) so the user sees the live output without scrolling past all the inputs. Font sizes use `clamp()` so the heading scales between 2rem and 3rem. The preset tip buttons stay in a 4-column grid because they're short labels (5%, 10%, etc.) and remain readable even at small widths.

On a 1440px laptop: the two-column layout uses `max-width: 760px` so it doesn't stretch uncomfortably wide. Content stays centered and compact.

**Accessibility — what I handled:**

Error messages use `role="alert"` so screen readers announce them when they appear. Each input has an associated `<label>` with `for`/`id` pairing. Tab order follows the natural DOM order (bill → tip presets → custom tip → people → reset). The preset buttons are real `<button>` elements (not divs), so they're keyboard-focusable and activatable with Enter/Space by default.

**Accessibility — what I knowingly skipped:**

I didn't add a `:focus-visible` ring on the preset buttons beyond the browser default. A proper implementation would use a visible custom focus ring (e.g., `outline: 2px solid var(--accent); outline-offset: 2px`) so keyboard users can clearly see which preset is focused. I skipped this because styling focus states across the dark theme consistently would take more time, and it wasn't the primary evaluation criterion here.

---

## 4. AI Usage

I used Claude AI to help me build the initial structure of this app.

The AI first used Math.round() for the per-person calculation. 
I changed it to Math.ceil() because if 3 people split Rs 100, 
rounding gives Rs 33.33 x 3 = Rs 99.99, which means the bill 
is underpaid by 1 paisa. Ceiling rounding fixes this — each 
person pays a tiny bit more so the total is always covered.

I also changed the error messages — the AI was showing errors 
on page load even before the user typed anything. I fixed it 
so errors only show after the user has interacted with a field.

---

## 5. Honest Gap

The error message for the people field just says "At least 1 
person required" even when someone types 2.5 (a decimal). 
It should say "Please enter a whole number" in that case. 
With more time I would add separate validation for decimals 
and show a more specific message.
