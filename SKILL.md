---
name: build-your-own-component
description: Generate a complete UI component library with 24 components (Accordion through Tooltip). Supports React or Vanilla JS. Can produce 1-3 design variations for side-by-side comparison. Use when the user wants to create a component library, design system, UI kit, or build reusable UI components.
---

# Build Your Own Component Library

You are building a complete 24-component UI library. Follow these steps exactly.

---

## Step 1: Gather Requirements

Before writing any code, ask the user these 5 questions. Wait for answers before proceeding.

1. **Framework**: Vanilla JS or React?
2. **Design sets**: How many design variations? (1, 2, or 3) — Note: 3 sets takes significantly longer.
3. **Style preferences**: Any aesthetic direction? (e.g., minimal, playful, corporate, retro, brutalist, glassmorphism). If none provided, invent distinct creative directions for each set.
4. **Color mode**: Dark mode, light mode, or both?
5. **Icon style**: Any icon style preference? (e.g., outlined, filled, rounded, sharp). If none, pick a style that fits each set's aesthetic.

Once you have answers, confirm the plan back to the user before proceeding.

---

## Step 2: Set Up Output Directory

All output goes under `/tmp/ComponentLibrary/`.

For each set, create a directory named `set-{N}-{LibraryName}` where `{LibraryName}` is a creative PascalCase name you invent (e.g., `AuroraUI`, `EmberKit`, `NovaPrime`).

### Directory structure per set:

```
/tmp/ComponentLibrary/
├── comparison.html
├── set-1-AuroraUI/
│   ├── package.json          # React only
│   ├── src/
│   │   ├── index.js          # Barrel export
│   │   ├── theme.js          # Design tokens
│   │   ├── utils.js          # Shared utilities
│   │   ├── Accordion/
│   │   │   ├── Accordion.jsx  # (.js for Vanilla)
│   │   │   └── Accordion.css
│   │   ├── Alert/
│   │   │   ├── Alert.jsx
│   │   │   └── Alert.css
│   │   └── ... (all 24 components)
├── set-2-EmberKit/           # If 2+ sets
└── set-3-NovaPrime/          # If 3 sets
```

---

## Step 3: Install Dependencies

- **React**: Run `npm init -y` then `npm install react react-dom` inside each set directory.
- **Vanilla JS**: No installation needed. Skip this step.

---

## Step 4: Create Theme (`theme.js`)

For each set, create `src/theme.js` defining design tokens as a JavaScript object export.

### Required token categories:

```js
export const theme = {
  colors: {
    primary:   { light, main, dark, contrast },
    secondary: { light, main, dark, contrast },
    success:   { light, main, dark, contrast },
    warning:   { light, main, dark, contrast },
    danger:    { light, main, dark, contrast },
    neutral:   { light, main, dark, contrast },
    background: { primary, secondary, tertiary },
    text:       { primary, secondary, disabled },
    border:     { light, main, dark },
  },
  spacing: {
    xxs: 2, xs: 4, sm: 8, md: 16, lg: 24, xl: 32,
    '2xl': 40, '3xl': 48, '4xl': 56, '5xl': 64, '6xl': 72, '7xl': 80,
  },
  typography: {
    fontFamily: '...', // Different per set
    fontSize: { xxs, xs, sm, md, lg, xl, xxl },
    lineHeight: { tight, normal, relaxed },
    fontWeight: { light, regular, medium, semibold, bold },
  },
  borders: {
    radius: { none, sm, md, lg, xl, full },
    width: { thin, medium, thick },
  },
  shadows: {
    sm: '...', md: '...', lg: '...',
  },
  transitions: {
    duration: { fast, normal, slow },
    easing: { ease, easeIn, easeOut, easeInOut },
  },
};
```

### Multiple sets MUST differ in:
- Color palette (completely different hues/saturation)
- Border radius (e.g., sharp vs. rounded vs. pill)
- Font family (e.g., Inter vs. Space Grotesk vs. Playfair Display)
- Shadow style (e.g., subtle vs. dramatic vs. colored shadows)
- Spacing density (e.g., compact vs. comfortable vs. spacious)
- Animation timing (e.g., snappy vs. smooth vs. bouncy)

---

## Step 5: Create Shared Utilities (`utils.js`)

Create `src/utils.js` in each set with these helpers:

```js
// spacingToStyle(props) — extracts p/pt/pb/pl/pr/m/mt/mb/ml/mr props, maps to CSS styles
// cn(...classes) — merges class names, filters falsy values
// generateId() — returns unique IDs for ARIA attributes
```

---

## Step 6: Build Components in Dependency Order

Read the component specifications from `references/component-specs.md` for detailed prop tables and behavioral rules.

Read the boilerplate patterns from `references/react-templates.md` or `references/vanilla-templates.md` depending on the chosen framework.

### Build order (respect dependencies):

**Tier 0 — Foundation (no dependencies):**
1. **Spacing** — Constants only, no visual component. Exports the spacing scale for use by other components.
2. **Box** — The base container. Replaces `<div>` and `<span>`. Accepts sizing (xxs-xxl), padding/margin props, and an `as` prop for semantic HTML elements.
3. **Text** — The base text component. Replaces `<p>`, `<h1>`, `<span>` for text. Accepts size (xxs-xxl), color, bold, italic, strikethrough.
4. **Icon** — Renders SVG icons. Can be pressable (button behavior) or static. Ships with 15 built-in SVG icons: `check`, `close`, `chevronDown`, `chevronUp`, `chevronLeft`, `chevronRight`, `search`, `plus`, `minus`, `info`, `warning`, `error`, `success`, `star`, `menu`.

**Tier 1 — Simple (depend on Tier 0):**
5. **Badge** — Small label. Uses Box + Text internally.
6. **Spinner** — Loading indicator. CSS animation, multiple sizes.
7. **Avatar** — User image or initials fallback. Uses Box + Text.
8. **Button** — 5 color variants (primary/secondary/success/warning/danger), solid/ghost styles, accepts Icon as start/end adornment. Uses Box + Text + Icon.
9. **Checkbox** — Checkable input with label. Uses Box + Text + Icon.
10. **Toggle** — Switch toggle. Uses Box.
11. **Alert** — Status message banner. Uses Box + Text + Icon + Button (for dismiss).
12. **EmptyState** — Placeholder for empty content areas. Uses Box + Text + Icon.

**Tier 2 — Compound (depend on Tier 0-1):**
13. **ButtonGroup** — Groups multiple Buttons together with connected styling.
14. **TextInput** — Single-line and multi-line text input. Character limit with counter. Uses Box + Text.
15. **Card** — Content container with optional header/footer. Uses Box + Text.
16. **Overlay** — Fullscreen semi-transparent mask. Click-to-dismiss. Uses Box.
17. **List** — Container for ListItems. Uses Box.
18. **ListItem** — Single row in a List. Uses Box + Text + Icon.
19. **Tooltip** — Hoverable popup. Positions above/below/left/right. Uses Box + Text.

**Tier 3 — Complex (depend on Tier 0-2):**
20. **Accordion** — Expandable/collapsible sections. Uses Box + Text + Icon + Button.
21. **Drawer** — Slide-in panel from top/bottom/left/right. Uses Overlay + Box.
22. **Modal** — Centered dialog. Uses Overlay + Box + Text + Button.
23. **Toast** — Temporary notification. Auto-dismiss with configurable duration. Uses Box + Text + Icon + Button.
24. **Select** — Dropdown selector. Single and multi-select modes. Renders a SelectMenu (dropdown list) with SelectItem entries. Uses Box + Text + Icon + Overlay.

### Build each component by:
1. Creating the component directory: `src/{ComponentName}/`
2. Writing the component file (`.jsx` for React, `.js` for Vanilla)
3. Writing the CSS file (`.css`)
4. Adding the export to `src/index.js`

---

## Step 7: Universal Component Rules

These rules apply to EVERY component in EVERY set:

### Composition rules:
- **Always use `Box`** instead of raw `<div>` or `<span>` elements.
- **Always use `Text`** instead of raw text nodes, `<p>`, `<h1>`, etc.
- This ensures theming is consistent and spacing props work everywhere.

### Spacing props:
Most components accept these shorthand props that map to CSS padding/margin:
- Padding: `p`, `pt`, `pb`, `pl`, `pr`, `px`, `py`
- Margin: `m`, `mt`, `mb`, `ml`, `mr`, `mx`, `my`
- Values come from the spacing scale in `theme.js`

### CSS naming convention:
```
.cl-ComponentName              /* base */
.cl-ComponentName--variant     /* modifier */
.cl-ComponentName--size-lg     /* size modifier */
.cl-ComponentName__element     /* child element */
.cl-ComponentName__element--state  /* child state */
```

The `cl-` prefix stands for "component library" and prevents class name collisions.

### File structure per component:
```
ComponentName/
├── ComponentName.jsx (.js)    # Component logic
└── ComponentName.css          # Component styles
```

### API consistency:
All sets share the EXACT same component API (same props, same prop types, same defaults). Only the visual theme differs between sets. A user should be able to swap between sets by changing the import path alone.

---

## Step 8: Build Comparison Page

After all components are built:

1. Read the comparison page template from the skill's `assets/comparison-page.html` file.
2. Find the theme config block between `/* === THEME CONFIG` and `/* === END THEME CONFIG === */`.
3. Replace it with the actual theme values from each set's `theme.js`, mapping tokens to CSS custom properties:
   - `--s{N}-name`, `--s{N}-font`, `--s{N}-primary`, `--s{N}-primary-light`, `--s{N}-primary-dark`, `--s{N}-primary-contrast`
   - `--s{N}-secondary`, `--s{N}-secondary-light`, `--s{N}-success`, `--s{N}-success-light`
   - `--s{N}-warning`, `--s{N}-warning-light`, `--s{N}-danger`, `--s{N}-danger-light`
   - `--s{N}-neutral`, `--s{N}-neutral-light`, `--s{N}-bg`, `--s{N}-bg2`, `--s{N}-text`, `--s{N}-text2`, `--s{N}-border`
   - `--s{N}-radius-sm`, `--s{N}-radius-md`, `--s{N}-radius-lg`, `--s{N}-radius-xl`
   - `--s{N}-shadow`, `--s{N}-shadow-lg`, `--s{N}-transition`
   - `--s{N}-glass-bg`, `--s{N}-glass-border`, `--s{N}-glass-blur` (for glassmorphism sets)
4. Set `data-sets="{N}"` on the `<html>` tag to match the number of sets.
5. Also update the `[data-theme="dark"]` block with dark mode values from each set's `darkColors`.
6. Write the completed page to `/tmp/ComponentLibrary/comparison.html`.

### This is a lightweight operation:
- The template already contains all 24 component visual examples using `var(--s{N}-*)` CSS properties.
- You are ONLY replacing the theme config CSS block — NOT generating HTML snapshots.
- Do NOT regenerate the component examples. They are pre-built in the template.

---

## Step 9: Create Barrel Export (`index.js`)

Create `src/index.js` in each set that re-exports all 24 components:

```js
export { Accordion } from './Accordion/Accordion';
export { Alert } from './Alert/Alert';
export { Avatar } from './Avatar/Avatar';
// ... all 24 components alphabetically
export { Tooltip } from './Tooltip/Tooltip';
```

Also export the theme and utilities:
```js
export { theme } from './theme';
export { spacingToStyle, cn, generateId } from './utils';
```

---

## Step 10: Final Verification

After building everything, verify:

1. All 24 component directories exist in each set
2. Each component has both a `.jsx`/`.js` and `.css` file
3. `index.js` exports all components
4. `theme.js` has all required token categories
5. `comparison.html` exists and has all placeholders replaced
6. Component reuse is correct: Box wraps containers, Text renders text, Overlay is shared by Modal and Drawer

Report the final structure to the user and suggest they open `/tmp/ComponentLibrary/comparison.html` in a browser.

---

## Important Notes

- **Do NOT skip components.** All 24 must be built for each set.
- **Do NOT use external component libraries.** Everything is built from scratch.
- **Do NOT use Tailwind, styled-components, or CSS-in-JS libraries.** Use plain CSS files.
- **Do NOT add extra components** beyond the 24 specified.
- **Each component MUST import and use Box and Text** for internal structure (except Box and Text themselves, and Spacing which is constants-only).
- **Icon component ships 15 SVG icons inline** — no icon library dependencies.
- When generating creative library names and style directions, be inventive and distinct. Avoid generic names like "StyleKit" or "UILib".
- For the comparison page, ensure all HTML is valid and self-contained. The page must work by simply opening the file in a browser with no build step.
