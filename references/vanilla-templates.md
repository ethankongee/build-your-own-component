# Vanilla JS Templates

Boilerplate patterns for building components in plain JavaScript. Use these as the foundation for every component.

---

## Component File Template

```js
// src/{ComponentName}/{ComponentName}.js
import { Box } from '../Box/Box.js';
import { Text } from '../Text/Text.js';
import { spacingToStyle, cn } from '../utils.js';
import './ComponentName.css';

/**
 * ComponentName
 * @param {object} props
 * @param {string} [props.variant='default']
 * @param {string} [props.size='md']
 * @param {boolean} [props.disabled=false]
 * @param {string} [props.className]
 * @param {HTMLElement|string} [props.children]
 * @returns {HTMLElement}
 */
export function ComponentName(props = {}) {
  const {
    variant = 'default',
    size = 'md',
    disabled = false,
    className,
    children,
    // Spacing props
    p, pt, pb, pl, pr, px, py,
    m, mt, mb, ml, mr, mx, my,
    ...rest
  } = props;

  const spacingStyles = spacingToStyle({ p, pt, pb, pl, pr, px, py, m, mt, mb, ml, mr, mx, my });

  const el = Box({
    className: cn(
      'cl-ComponentName',
      `cl-ComponentName--${variant}`,
      `cl-ComponentName--size-${size}`,
      disabled && 'cl-ComponentName--disabled',
      className
    ),
    style: spacingStyles,
    children: typeof children === 'string' ? Text({ children }) : children,
    ...rest,
  });

  return el;
}
```

---

## CSS File Template

```css
/* src/{ComponentName}/{ComponentName}.css */

.cl-ComponentName {
  display: inline-flex;
  align-items: center;
  font-family: var(--cl-font-family);
  transition: all var(--cl-transition-normal) var(--cl-transition-ease);
}

/* Variants */
.cl-ComponentName--primary { }
.cl-ComponentName--secondary { }

/* Sizes */
.cl-ComponentName--size-sm { }
.cl-ComponentName--size-md { }
.cl-ComponentName--size-lg { }

/* States */
.cl-ComponentName--disabled {
  opacity: 0.5;
  cursor: not-allowed;
  pointer-events: none;
}

/* Child elements */
.cl-ComponentName__icon { }
.cl-ComponentName__label { }
```

---

## Box Implementation Pattern (Vanilla)

The Box component creates DOM elements and applies props:

```js
// src/Box/Box.js
export function Box(props = {}) {
  const {
    as = 'div',
    className,
    style = {},
    children,
    onClick,
    ...rest
  } = props;

  const el = document.createElement(as);

  if (className) el.className = className;

  // Apply styles
  Object.assign(el.style, style);

  // Apply data attributes and aria props
  for (const [key, value] of Object.entries(rest)) {
    if (key.startsWith('aria') || key.startsWith('data-') || key === 'role' || key === 'tabIndex' || key === 'id') {
      const attrName = key.replace(/([A-Z])/g, '-$1').toLowerCase();
      el.setAttribute(attrName, value);
    }
  }

  // Event listeners
  if (onClick) el.addEventListener('click', onClick);

  // Append children
  if (children != null) {
    if (typeof children === 'string') {
      el.textContent = children;
    } else if (children instanceof HTMLElement) {
      el.appendChild(children);
    } else if (Array.isArray(children)) {
      children.forEach(child => {
        if (child instanceof HTMLElement) el.appendChild(child);
        else if (typeof child === 'string') el.appendChild(document.createTextNode(child));
      });
    }
  }

  return el;
}
```

---

## CSS Injection Pattern

Load CSS files by injecting `<style>` or `<link>` tags:

```js
// At the top of each component file, inject CSS once
const STYLE_ID = 'cl-component-name-styles';
if (!document.getElementById(STYLE_ID)) {
  const link = document.createElement('link');
  link.id = STYLE_ID;
  link.rel = 'stylesheet';
  link.href = new URL('./ComponentName.css', import.meta.url).href;
  document.head.appendChild(link);
}
```

Alternative: inline styles in a `<style>` tag (better for portability):

```js
function injectStyles(id, css) {
  if (document.getElementById(id)) return;
  const style = document.createElement('style');
  style.id = id;
  style.textContent = css;
  document.head.appendChild(style);
}
```

---

## Event Handling Pattern

```js
// Simple event delegation
export function ComponentName(props = {}) {
  const el = Box({ className: 'cl-ComponentName' });

  // Internal state
  let isOpen = false;

  const toggle = () => {
    isOpen = !isOpen;
    el.classList.toggle('cl-ComponentName--open', isOpen);
    props.onChange?.(isOpen);
  };

  el.addEventListener('click', toggle);

  // Cleanup method
  el.destroy = () => {
    el.removeEventListener('click', toggle);
    el.remove();
  };

  return el;
}
```

---

## Mount / Unmount Lifecycle

```js
// Mounting
const component = ComponentName({ variant: 'primary' });
document.getElementById('root').appendChild(component);

// Updating (re-render pattern)
function update(container, Component, newProps) {
  const newEl = Component(newProps);
  container.replaceChildren(newEl);
  return newEl;
}

// Unmounting
component.destroy?.();  // Clean up event listeners
component.remove();      // Remove from DOM
```

---

## Utils Template (utils.js)

```js
// src/utils.js

/**
 * Extract spacing props and convert to inline style object.
 */
export function spacingToStyle({ p, pt, pb, pl, pr, px, py, m, mt, mb, ml, mr, mx, my }) {
  const style = {};

  if (p !== undefined) style.padding = `${p}px`;
  if (px !== undefined) { style.paddingLeft = `${px}px`; style.paddingRight = `${px}px`; }
  if (py !== undefined) { style.paddingTop = `${py}px`; style.paddingBottom = `${py}px`; }
  if (pt !== undefined) style.paddingTop = `${pt}px`;
  if (pb !== undefined) style.paddingBottom = `${pb}px`;
  if (pl !== undefined) style.paddingLeft = `${pl}px`;
  if (pr !== undefined) style.paddingRight = `${pr}px`;

  if (m !== undefined) style.margin = `${m}px`;
  if (mx !== undefined) { style.marginLeft = `${mx}px`; style.marginRight = `${mx}px`; }
  if (my !== undefined) { style.marginTop = `${my}px`; style.marginBottom = `${my}px`; }
  if (mt !== undefined) style.marginTop = `${mt}px`;
  if (mb !== undefined) style.marginBottom = `${mb}px`;
  if (ml !== undefined) style.marginLeft = `${ml}px`;
  if (mr !== undefined) style.marginRight = `${mr}px`;

  return style;
}

/**
 * Merge class names, filtering out falsy values.
 */
export function cn(...classes) {
  return classes.filter(Boolean).join(' ');
}

/**
 * Generate a unique ID for ARIA attributes.
 */
let idCounter = 0;
export function generateId(prefix = 'cl') {
  return `${prefix}-${++idCounter}-${Math.random().toString(36).slice(2, 7)}`;
}
```

---

## Barrel Export Template (index.js)

```js
// src/index.js
export { theme } from './theme.js';
export { spacingToStyle, cn, generateId } from './utils.js';

export { Accordion } from './Accordion/Accordion.js';
export { Alert } from './Alert/Alert.js';
export { Avatar } from './Avatar/Avatar.js';
export { Badge } from './Badge/Badge.js';
export { Box } from './Box/Box.js';
export { Button } from './Button/Button.js';
export { ButtonGroup } from './ButtonGroup/ButtonGroup.js';
export { Card } from './Card/Card.js';
export { Checkbox } from './Checkbox/Checkbox.js';
export { Drawer } from './Drawer/Drawer.js';
export { EmptyState } from './EmptyState/EmptyState.js';
export { Icon } from './Icon/Icon.js';
export { List } from './List/List.js';
export { ListItem } from './ListItem/ListItem.js';
export { Modal } from './Modal/Modal.js';
export { Overlay } from './Overlay/Overlay.js';
export { Select } from './Select/Select.js';
export { SPACING } from './Spacing/Spacing.js';
export { Spinner } from './Spinner/Spinner.js';
export { Text } from './Text/Text.js';
export { TextInput } from './TextInput/TextInput.js';
export { Toast } from './Toast/Toast.js';
export { Toggle } from './Toggle/Toggle.js';
export { Tooltip } from './Tooltip/Tooltip.js';
```

---

## Theme CSS Variables Injection

```js
// In theme.js
export function injectThemeVars(theme) {
  const root = document.documentElement;
  root.style.setProperty('--cl-font-family', theme.typography.fontFamily);
  root.style.setProperty('--cl-color-primary', theme.colors.primary.main);
  root.style.setProperty('--cl-color-primary-light', theme.colors.primary.light);
  root.style.setProperty('--cl-color-primary-dark', theme.colors.primary.dark);
  root.style.setProperty('--cl-color-primary-contrast', theme.colors.primary.contrast);
  // ... all other tokens
  root.style.setProperty('--cl-shadow-sm', theme.shadows.sm);
  root.style.setProperty('--cl-shadow-md', theme.shadows.md);
  root.style.setProperty('--cl-shadow-lg', theme.shadows.lg);
  root.style.setProperty('--cl-radius-sm', theme.borders.radius.sm);
  root.style.setProperty('--cl-radius-md', theme.borders.radius.md);
  root.style.setProperty('--cl-transition-normal', theme.transitions.duration.normal);
  root.style.setProperty('--cl-transition-ease', theme.transitions.easing.ease);
}
```
