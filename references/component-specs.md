# Component Specifications

Complete prop tables and behavioral rules for all 24 components. This is the **single source of truth** — all design sets must implement the exact same API.

---

## Tier 0 — Foundation

### 1. Spacing

Constants-only module. No visual component rendered.

```
Export: SPACING object
```

| Token | Value (px) | Usage |
|-------|-----------|-------|
| `xxs` | 2 | Micro spacing, icon gaps |
| `xs` | 4 | Tight internal padding |
| `sm` | 8 | Small gaps, compact padding |
| `md` | 16 | Default padding, standard gaps |
| `lg` | 24 | Section spacing |
| `xl` | 32 | Large section spacing |
| `2xl` | 40 | Component group spacing |
| `3xl` | 48 | Page section spacing |
| `4xl` | 56 | Large layout spacing |
| `5xl` | 64 | Hero section spacing |
| `6xl` | 72 | Major section breaks |
| `7xl` | 80 | Maximum spacing token |

**Rules:**
- All spacing props across all components reference these values.
- Spacing is consumed as pixel values in CSS.

---

### 2. Box

Base container component. Replaces all `<div>` and `<span>` usage.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `as` | `string` | `'div'` | HTML element to render (`div`, `span`, `section`, `article`, `nav`, `aside`, `header`, `footer`, `main`) |
| `size` | `'xxs' \| 'xs' \| 'sm' \| 'md' \| 'lg' \| 'xl' \| 'xxl'` | — | Predefined size preset (sets width/height) |
| `display` | `'block' \| 'inline' \| 'flex' \| 'inline-flex' \| 'grid' \| 'none'` | — | CSS display property |
| `flexDirection` | `'row' \| 'column'` | — | Flex direction |
| `alignItems` | `string` | — | Flex align-items |
| `justifyContent` | `string` | — | Flex justify-content |
| `gap` | `number` | — | Gap between children (spacing value) |
| `p` | `number` | — | Padding (all sides) |
| `pt` | `number` | — | Padding top |
| `pb` | `number` | — | Padding bottom |
| `pl` | `number` | — | Padding left |
| `pr` | `number` | — | Padding right |
| `px` | `number` | — | Padding horizontal (left + right) |
| `py` | `number` | — | Padding vertical (top + bottom) |
| `m` | `number` | — | Margin (all sides) |
| `mt` | `number` | — | Margin top |
| `mb` | `number` | — | Margin bottom |
| `ml` | `number` | — | Margin left |
| `mr` | `number` | — | Margin right |
| `mx` | `number` | — | Margin horizontal |
| `my` | `number` | — | Margin vertical |
| `className` | `string` | — | Additional CSS classes |
| `style` | `object` | — | Inline styles |
| `children` | `node` | — | Child content |
| `onClick` | `function` | — | Click handler |

**Size presets:**
| Size | Width | Height |
|------|-------|--------|
| `xxs` | 24px | 24px |
| `xs` | 32px | 32px |
| `sm` | 48px | 48px |
| `md` | 64px | 64px |
| `lg` | 96px | 96px |
| `xl` | 128px | 128px |
| `xxl` | 192px | 192px |

**Rules:**
- Spacing prop values map through the SPACING scale (e.g., `p={16}` → `padding: 16px`).
- Specific props (pt, pb, etc.) override general props (p, px, py).
- All other components should use Box internally instead of raw HTML elements.

---

### 3. Text

Base text component. Replaces all `<p>`, `<h1>`–`<h6>`, `<span>` for text content.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `as` | `string` | `'span'` | HTML element (`span`, `p`, `h1`–`h6`, `label`, `small`, `strong`, `em`) |
| `size` | `'xxs' \| 'xs' \| 'sm' \| 'md' \| 'lg' \| 'xl' \| 'xxl'` | `'md'` | Font size |
| `color` | `string` | `'primary'` | Text color (theme token key or CSS value) |
| `weight` | `'light' \| 'regular' \| 'medium' \| 'semibold' \| 'bold'` | — | Font weight override |
| `bold` | `boolean` | `false` | Shorthand for `weight="bold"` |
| `italic` | `boolean` | `false` | Italic style |
| `strikethrough` | `boolean` | `false` | Line-through decoration |
| `underline` | `boolean` | `false` | Underline decoration |
| `align` | `'left' \| 'center' \| 'right'` | `'left'` | Text alignment |
| `truncate` | `boolean` | `false` | Single-line truncation with ellipsis |
| `lineClamp` | `number` | — | Multi-line truncation |
| `className` | `string` | — | Additional CSS classes |
| `children` | `node` | — | Text content |

**Size mapping** (from theme.typography.fontSize):
| Size | Typical px | Use case |
|------|-----------|----------|
| `xxs` | 10 | Fine print |
| `xs` | 12 | Captions, labels |
| `sm` | 14 | Secondary text |
| `md` | 16 | Body text |
| `lg` | 20 | Subheadings |
| `xl` | 24 | Headings |
| `xxl` | 32 | Display text |

**Rules:**
- Color prop resolves against `theme.colors.text` first, then falls back to `theme.colors[color].main`, then raw CSS value.
- All other components must use Text for text rendering — no raw text nodes.

---

### 4. Icon

SVG icon component. Can be static or pressable (button-like).

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `name` | `string` | — | **Required.** One of the 15 built-in icon names |
| `size` | `'sm' \| 'md' \| 'lg' \| 'xl'` | `'md'` | Icon size |
| `color` | `string` | `'currentColor'` | SVG fill/stroke color |
| `pressable` | `boolean` | `false` | Wrap in a button element with hover/focus styles |
| `onClick` | `function` | — | Click handler (only when pressable) |
| `ariaLabel` | `string` | — | Accessibility label (required when pressable) |
| `className` | `string` | — | Additional CSS classes |

**Built-in icons** (15 total):
`check`, `close`, `chevronDown`, `chevronUp`, `chevronLeft`, `chevronRight`, `search`, `plus`, `minus`, `info`, `warning`, `error`, `success`, `star`, `menu`

**Size mapping:**
| Size | Pixels |
|------|--------|
| `sm` | 16×16 |
| `md` | 20×20 |
| `lg` | 24×24 |
| `xl` | 32×32 |

**Rules:**
- All SVG paths are embedded inline — no external icon library.
- When `pressable`, render as `<button>` with `aria-label`, focus ring, and hover state.
- When static, render as `<span>` with `aria-hidden="true"`.
- SVG icons should use `stroke` style (outlined) by default; theme can override to `fill` style.

---

## Tier 1 — Simple

### 5. Badge

Small labeling element for status, counts, or categories.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `variant` | `'primary' \| 'secondary' \| 'success' \| 'warning' \| 'danger'` | `'primary'` | Color variant |
| `size` | `'sm' \| 'md'` | `'md'` | Badge size |
| `pill` | `boolean` | `false` | Fully rounded (border-radius: 9999px) |
| `outlined` | `boolean` | `false` | Outlined style instead of filled |
| `children` | `node` | — | Badge content |

**Rules:**
- Uses Box as container, Text for content.
- Filled: background is variant light color, text is variant dark color.
- Outlined: transparent background, border and text are variant main color.

---

### 6. Spinner

Animated loading indicator.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `size` | `'sm' \| 'md' \| 'lg'` | `'md'` | Spinner size |
| `color` | `string` | `'primary'` | Spinner color (theme key or CSS value) |
| `thickness` | `number` | `2` | Border thickness in px |
| `speed` | `'slow' \| 'normal' \| 'fast'` | `'normal'` | Animation speed |
| `label` | `string` | `'Loading'` | Screen reader text |

**Size mapping:**
| Size | Pixels |
|------|--------|
| `sm` | 16×16 |
| `md` | 24×24 |
| `lg` | 40×40 |

**Rules:**
- Pure CSS animation using `@keyframes spin` (rotate 360deg).
- Uses a circular border with one side transparent for the spinning effect.
- Always includes `role="status"` and visually hidden label for accessibility.

---

### 7. Avatar

User image or initials fallback.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `src` | `string` | — | Image URL |
| `name` | `string` | — | User name (used for initials when no src) |
| `size` | `'sm' \| 'md' \| 'lg' \| 'xl'` | `'md'` | Avatar size |
| `shape` | `'circle' \| 'square'` | `'circle'` | Avatar shape |
| `color` | `string` | — | Background color for initials (auto-generated from name if omitted) |

**Size mapping:**
| Size | Pixels | Font size |
|------|--------|-----------|
| `sm` | 32×32 | 12px |
| `md` | 40×40 | 16px |
| `lg` | 56×56 | 20px |
| `xl` | 72×72 | 28px |

**Rules:**
- If `src` provided, render `<img>` inside Box. On image load error, fall back to initials.
- Initials: take first letter of first and last word in `name`. Display centered in Box using Text.
- Auto-color: deterministically hash the `name` string to pick a color from theme palette.

---

### 8. Button

Versatile button with variants, sizes, icons, and loading state.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `variant` | `'primary' \| 'secondary' \| 'success' \| 'warning' \| 'danger'` | `'primary'` | Color variant |
| `appearance` | `'solid' \| 'ghost'` | `'solid'` | Fill style |
| `size` | `'sm' \| 'md' \| 'lg'` | `'md'` | Button size |
| `startIcon` | `string` | — | Icon name rendered before label |
| `endIcon` | `string` | — | Icon name rendered after label |
| `disabled` | `boolean` | `false` | Disabled state |
| `loading` | `boolean` | `false` | Show Spinner, disable interactions |
| `fullWidth` | `boolean` | `false` | Width 100% |
| `onClick` | `function` | — | Click handler |
| `type` | `'button' \| 'submit' \| 'reset'` | `'button'` | HTML button type |
| `children` | `node` | — | Button label |

**Size mapping:**
| Size | Height | Padding | Font size |
|------|--------|---------|-----------|
| `sm` | 32px | 8px 12px | 13px |
| `md` | 40px | 10px 16px | 14px |
| `lg` | 48px | 12px 24px | 16px |

**Rules:**
- Solid: background is variant main, text is variant contrast.
- Ghost: transparent background, text and border are variant main. On hover, light variant background.
- Loading: replace label with Spinner, add `aria-busy="true"`, prevent clicks.
- Disabled: 50% opacity, `cursor: not-allowed`, no hover effects.
- Uses Box as container, Text for label, Icon for icons, Spinner for loading.

---

### 9. Checkbox

Checkable input with label support.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `checked` | `boolean` | `false` | Checked state |
| `defaultChecked` | `boolean` | `false` | Initial checked state (uncontrolled) |
| `indeterminate` | `boolean` | `false` | Indeterminate state |
| `label` | `string` | — | Label text |
| `disabled` | `boolean` | `false` | Disabled state |
| `error` | `boolean` | `false` | Error state (red border) |
| `onChange` | `function` | — | Change callback: `(checked: boolean) => void` |
| `size` | `'sm' \| 'md'` | `'md'` | Checkbox size |

**Rules:**
- Custom-styled checkbox using hidden native `<input type="checkbox">` + styled Box.
- Check icon (Icon component with `check` name) appears when checked.
- Minus icon appears when indeterminate.
- Label is rendered with Text, clicking label toggles the checkbox.
- Focus ring on keyboard focus (`:focus-visible`).

---

### 10. Toggle

Switch/toggle input.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `checked` | `boolean` | `false` | On/off state |
| `label` | `string` | — | Label text |
| `disabled` | `boolean` | `false` | Disabled state |
| `size` | `'sm' \| 'md' \| 'lg'` | `'md'` | Toggle size |
| `onChange` | `function` | — | Change callback: `(checked: boolean) => void` |
| `onLabel` | `string` | — | Label shown when on |
| `offLabel` | `string` | — | Label shown when off |

**Size mapping:**
| Size | Track W | Track H | Thumb |
|------|---------|---------|-------|
| `sm` | 36px | 20px | 16px |
| `md` | 44px | 24px | 20px |
| `lg` | 52px | 28px | 24px |

**Rules:**
- Uses Box for track and thumb.
- Thumb slides left/right with CSS transition.
- On state: track uses primary color, thumb slides to right.
- Off state: track uses neutral light, thumb stays left.
- Uses `role="switch"` and `aria-checked` for accessibility.

---

### 11. Alert

Status message banner for info/success/warning/danger.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `variant` | `'info' \| 'success' \| 'warning' \| 'danger'` | `'info'` | Alert type |
| `title` | `string` | — | Alert heading text |
| `children` | `node` | — | Alert body content |
| `dismissible` | `boolean` | `false` | Show dismiss button |
| `onDismiss` | `function` | — | Dismiss callback |
| `icon` | `boolean \| string` | `true` | Show variant icon (or custom icon name) |

**Variant → Icon mapping:**
| Variant | Default icon |
|---------|------------|
| `info` | `info` |
| `success` | `success` |
| `warning` | `warning` |
| `danger` | `error` |

**Rules:**
- Uses Box as container, Icon for status icon, Text for title and body, Button (ghost) with Icon (close) for dismiss.
- Background: variant light color. Border-left: 4px solid variant main color.
- `role="alert"` for danger/warning, `role="status"` for info/success.

---

### 12. EmptyState

Placeholder for empty content areas.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `icon` | `string` | — | Icon name to display |
| `title` | `string` | — | Main message |
| `description` | `string` | — | Supporting text |
| `action` | `node` | — | CTA element (typically a Button) |
| `size` | `'sm' \| 'md' \| 'lg'` | `'md'` | Overall size |

**Rules:**
- Centered layout using Box with `flexDirection="column"` and `alignItems="center"`.
- Icon rendered large (xl size) in muted color.
- Title using Text (lg, bold). Description using Text (sm, secondary color).
- Action slot renders below description with top margin.

---

## Tier 2 — Compound

### 13. ButtonGroup

Groups multiple Buttons with connected styling.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `orientation` | `'horizontal' \| 'vertical'` | `'horizontal'` | Layout direction |
| `attached` | `boolean` | `true` | Merge borders between buttons |
| `size` | `'sm' \| 'md' \| 'lg'` | — | Override size for all child buttons |
| `variant` | `string` | — | Override variant for all child buttons |
| `children` | `node` | — | Button children |

**Rules:**
- Uses Box with `display="flex"` and `flexDirection` based on orientation.
- When `attached`: remove border-radius on inner edges, collapse borders between buttons.
- Passes `size` and `variant` to children via context (React) or data attributes (Vanilla).

---

### 14. TextInput

Text input with label, error, and character counter.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `value` | `string` | — | Input value |
| `defaultValue` | `string` | — | Initial value (uncontrolled) |
| `placeholder` | `string` | — | Placeholder text |
| `label` | `string` | — | Input label (rendered above) |
| `helperText` | `string` | — | Helper text (rendered below) |
| `error` | `string` | — | Error message (replaces helperText, red styling) |
| `multiline` | `boolean` | `false` | Render as `<textarea>` |
| `rows` | `number` | `3` | Textarea rows (multiline only) |
| `maxLength` | `number` | — | Character limit |
| `showCount` | `boolean` | `false` | Show character counter |
| `disabled` | `boolean` | `false` | Disabled state |
| `readOnly` | `boolean` | `false` | Read-only state |
| `startIcon` | `string` | — | Icon inside input (leading) |
| `endIcon` | `string` | — | Icon inside input (trailing) |
| `onChange` | `function` | — | Change callback: `(value: string) => void` |
| `onFocus` | `function` | — | Focus callback |
| `onBlur` | `function` | — | Blur callback |

**Rules:**
- Label rendered with Text above the input.
- Uses Box as wrapper around the native input/textarea.
- Character counter: `{current}/{max}` rendered with Text (xs size) below input.
- Error state: red border, red error message replaces helper text.
- Focus state: primary-colored border/ring.
- Icons positioned absolutely inside the input with padding offset.

---

### 15. Card

Content container with optional header and footer.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `variant` | `'elevated' \| 'outlined' \| 'filled'` | `'elevated'` | Card style |
| `header` | `node` | — | Header content |
| `footer` | `node` | — | Footer content |
| `hoverable` | `boolean` | `false` | Scale/shadow on hover |
| `clickable` | `boolean` | `false` | Cursor pointer, full-card click |
| `onClick` | `function` | — | Click handler |
| `p` | `number` | `16` | Body padding |
| `children` | `node` | — | Card body |

**Variant styles:**
| Variant | Background | Border | Shadow |
|---------|-----------|--------|--------|
| `elevated` | bg primary | none | shadow md |
| `outlined` | bg primary | 1px border light | none |
| `filled` | bg secondary | none | none |

**Rules:**
- Uses Box as container. Header and footer are Box with border separators.
- Hoverable: `transform: translateY(-2px)` + shadow lg on hover.
- All spacing uses theme spacing tokens.

---

### 16. Overlay

Fullscreen semi-transparent backdrop.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `visible` | `boolean` | `false` | Whether overlay is shown |
| `onClick` | `function` | — | Click handler (dismiss) |
| `opacity` | `number` | `0.5` | Background opacity |
| `blur` | `boolean` | `false` | Apply backdrop-filter blur |
| `zIndex` | `number` | `1000` | CSS z-index |
| `children` | `node` | — | Content rendered on top of overlay |

**Rules:**
- Uses Box with `position: fixed`, `inset: 0`.
- Background: black with specified opacity.
- Fade in/out using CSS opacity transition.
- Prevents body scroll when visible (`overflow: hidden` on body).
- Shared by Modal and Drawer components.

---

### 17. List

Container for ListItem components.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `dividers` | `boolean` | `true` | Show border between items |
| `dense` | `boolean` | `false` | Compact spacing |
| `bordered` | `boolean` | `false` | Outer border around list |
| `children` | `node` | — | ListItem children |

**Rules:**
- Uses Box as container.
- Dividers are 1px borders between children (not on first/last).
- Dense reduces ListItem padding.
- Bordered adds outer border and border-radius.

---

### 18. ListItem

Single row within a List.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `primary` | `string` | — | Primary text |
| `secondary` | `string` | — | Secondary/description text |
| `startIcon` | `string` | — | Leading icon name |
| `endIcon` | `string` | — | Trailing icon name |
| `startContent` | `node` | — | Custom leading content (e.g., Avatar) |
| `endContent` | `node` | — | Custom trailing content (e.g., Badge) |
| `selected` | `boolean` | `false` | Selected state |
| `disabled` | `boolean` | `false` | Disabled state |
| `onClick` | `function` | — | Click handler (makes it interactive) |

**Rules:**
- Uses Box with `display="flex"` and `alignItems="center"`.
- Primary text with Text (md), secondary with Text (sm, secondary color) below.
- Icons use Icon component, positioned at start/end.
- Clickable items get hover background and cursor pointer.
- Selected: primary light background.

---

### 19. Tooltip

Hoverable informational popup.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `content` | `string` | — | Tooltip text |
| `position` | `'top' \| 'bottom' \| 'left' \| 'right'` | `'top'` | Position relative to trigger |
| `delay` | `number` | `200` | Show delay in ms |
| `children` | `node` | — | Trigger element |

**Rules:**
- Wrapper Box around children with `position: relative`.
- Tooltip popup: Box with Text, `position: absolute`, positioned based on `position` prop.
- Show on mouseenter/focus after delay, hide on mouseleave/blur.
- Small arrow/caret pointing to trigger.
- Background: neutral dark, text: white. High z-index.
- `role="tooltip"`, connected via `aria-describedby`.

---

## Tier 3 — Complex

### 20. Accordion

Expandable/collapsible content sections.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `items` | `Array<{title: string, content: node}>` | — | **Required.** Accordion items |
| `allowMultiple` | `boolean` | `false` | Allow multiple panels open |
| `defaultExpanded` | `number[]` | `[]` | Initially expanded item indices |
| `onChange` | `function` | — | Callback: `(expandedIndices: number[]) => void` |
| `variant` | `'default' \| 'bordered' \| 'separated'` | `'default'` | Visual style |

**Variant styles:**
| Variant | Description |
|---------|-------------|
| `default` | Divider lines between items |
| `bordered` | Outer border around entire accordion |
| `separated` | Each item is a separate card with gap between |

**Rules:**
- Each item header is Box + Text + Icon (chevronDown/chevronUp).
- Content panel slides open/closed with CSS `max-height` transition.
- Header is clickable (entire row).
- When `allowMultiple=false`, opening one closes others.
- Uses `aria-expanded`, `aria-controls`, and `role="region"`.

---

### 21. Drawer

Slide-in panel from any edge.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `open` | `boolean` | `false` | Whether drawer is shown |
| `position` | `'top' \| 'bottom' \| 'left' \| 'right'` | `'right'` | Slide-in edge |
| `title` | `string` | — | Drawer heading |
| `onClose` | `function` | — | Close callback |
| `size` | `'sm' \| 'md' \| 'lg' \| 'full'` | `'md'` | Drawer width/height |
| `showOverlay` | `boolean` | `true` | Show Overlay behind drawer |
| `closeOnOverlay` | `boolean` | `true` | Close when overlay clicked |
| `children` | `node` | — | Drawer content |

**Size mapping (for left/right):**
| Size | Width |
|------|-------|
| `sm` | 320px |
| `md` | 420px |
| `lg` | 560px |
| `full` | 100vw |

**Rules:**
- Uses Overlay component when `showOverlay` is true.
- Drawer panel is Box with `position: fixed` on the specified edge.
- Slides in with CSS `transform: translate` transition.
- Header: Box with Text (title) and Icon button (close).
- Prevents body scroll when open.
- Escape key closes drawer.
- Focus trap within drawer when open.

---

### 22. Modal

Centered dialog overlay.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `open` | `boolean` | `false` | Whether modal is shown |
| `title` | `string` | — | Modal heading |
| `onClose` | `function` | — | Close callback |
| `size` | `'sm' \| 'md' \| 'lg'` | `'md'` | Modal width |
| `closeOnOverlay` | `boolean` | `true` | Close when overlay clicked |
| `closeOnEscape` | `boolean` | `true` | Close on Escape key |
| `footer` | `node` | — | Footer content (typically buttons) |
| `children` | `node` | — | Modal body |

**Size mapping:**
| Size | Max-width |
|------|-----------|
| `sm` | 400px |
| `md` | 560px |
| `lg` | 720px |

**Rules:**
- Uses Overlay component as backdrop.
- Modal panel: Box centered with `margin: auto`, max-width per size.
- Header: Box with Text (title) and pressable Icon (close).
- Body: Box with overflow-y auto.
- Footer: Box with right-aligned content.
- Scale-in animation from 95% to 100%.
- Focus trap within modal.
- `role="dialog"`, `aria-modal="true"`, `aria-labelledby` pointing to title.

---

### 23. Toast

Temporary notification that auto-dismisses.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `variant` | `'info' \| 'success' \| 'warning' \| 'danger'` | `'info'` | Toast type |
| `message` | `string` | — | Toast message |
| `title` | `string` | — | Optional title |
| `duration` | `number` | `5000` | Auto-dismiss in ms (0 = no auto-dismiss) |
| `position` | `'top-right' \| 'top-left' \| 'bottom-right' \| 'bottom-left' \| 'top-center' \| 'bottom-center'` | `'top-right'` | Screen position |
| `dismissible` | `boolean` | `true` | Show close button |
| `onDismiss` | `function` | — | Dismiss callback |
| `icon` | `boolean` | `true` | Show variant icon |

**Rules:**
- Fixed position container at specified corner.
- Slide-in animation from the nearest edge.
- Auto-dismiss: starts a timer, removes toast after `duration` ms.
- Progress bar showing remaining time (optional visual).
- Multiple toasts stack vertically.
- Uses Box, Text, Icon, and Button (for dismiss).
- Variant styling matches Alert (same icon mapping and colors).
- `role="alert"` with `aria-live="polite"`.

---

### 24. Select

Dropdown selector with single and multi-select modes.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `options` | `Array<{label: string, value: string, disabled?: boolean}>` | — | **Required.** Options |
| `value` | `string \| string[]` | — | Selected value(s) |
| `defaultValue` | `string \| string[]` | — | Initial value (uncontrolled) |
| `multiple` | `boolean` | `false` | Multi-select mode |
| `placeholder` | `string` | `'Select...'` | Placeholder text |
| `label` | `string` | — | Label above select |
| `error` | `string` | — | Error message |
| `disabled` | `boolean` | `false` | Disabled state |
| `searchable` | `boolean` | `false` | Enable type-to-search filtering |
| `onChange` | `function` | — | Change callback: `(value: string \| string[]) => void` |
| `onOpen` | `function` | — | Open callback |
| `onClose` | `function` | — | Close callback |

**Sub-components:**
- **SelectMenu**: The dropdown panel. Uses Box, positioned absolutely below trigger.
- **SelectItem**: Individual option row. Uses Box + Text + Icon (check for selected).

**Rules:**
- Trigger: Box styled like TextInput, showing selected value(s) or placeholder.
- Chevron icon (chevronDown) on the right, rotates when open.
- Dropdown: positioned below trigger, full width, max-height with scroll.
- Selected items show check icon.
- Multi-select: selected items shown as Badges in the trigger area.
- Searchable: TextInput at top of dropdown for filtering.
- Click outside or Escape to close.
- Keyboard navigation: arrow keys, Enter to select, type to search.
- Uses `role="listbox"`, `role="option"`, `aria-selected`.

---

## Universal Spacing Props

These props are supported by Box and passed through by most wrapper components:

| Prop | CSS Property |
|------|-------------|
| `p` | `padding` |
| `pt` | `padding-top` |
| `pb` | `padding-bottom` |
| `pl` | `padding-left` |
| `pr` | `padding-right` |
| `px` | `padding-left` + `padding-right` |
| `py` | `padding-top` + `padding-bottom` |
| `m` | `margin` |
| `mt` | `margin-top` |
| `mb` | `margin-bottom` |
| `ml` | `margin-left` |
| `mr` | `margin-right` |
| `mx` | `margin-left` + `margin-right` |
| `my` | `margin-top` + `margin-bottom` |

**Resolution order** (most specific wins):
1. `pt`, `pb`, `pl`, `pr` (individual)
2. `px`, `py` (axis)
3. `p` (all)
Same for margin.

---

## CSS Class Convention

All components use the `cl-` prefix:

```
.cl-{ComponentName}                    → base styles
.cl-{ComponentName}--{variant}         → variant modifier
.cl-{ComponentName}--size-{size}       → size modifier
.cl-{ComponentName}--{state}           → state (disabled, active, checked)
.cl-{ComponentName}__{element}         → child element
.cl-{ComponentName}__{element}--{mod}  → child element modifier
```

Examples:
```css
.cl-Button { }
.cl-Button--primary { }
.cl-Button--ghost { }
.cl-Button--size-lg { }
.cl-Button--disabled { }
.cl-Button__icon { }
.cl-Button__label { }
.cl-Button__spinner { }
```
