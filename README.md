# Tipwise — Tip Calculator & Bill Splitter

A clean, live-updating tip calculator and bill splitter built with vanilla HTML, CSS, and JavaScript.
very simple
## How to Run

No build step, no dependencies.

**Option 1 — Just open it:**
```
Open index.html in any browser.
```

**Option 2 — Local server (recommended):**
```bash
npx serve .
# then open http://localhost:3000
```

**Option 3 — VS Code:**
Install the "Live Server" extension → right-click `index.html` → Open with Live Server.

## Features

- Live calculation as you type — no submit button
- Tip presets (5%, 10%, 15%, 20%) + custom input
- Inline validation with animated error messages
- Reset button
- Responsive: works on 360px phones and 1440px laptops
- Rounding: per-person amount is **ceiling rounded** to nearest paisa — the group never underpays

## Project Structure

tip-calculator/
├── index.html     # entire app (HTML + CSS + JS, single file)
├── README.md
└── ANSWERS.md

