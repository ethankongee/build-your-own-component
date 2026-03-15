# React Templates

Boilerplate patterns for building components in React. Use these as the foundation for every component.

---

## Component File Template

```jsx
// src/{ComponentName}/{ComponentName}.jsx
import React from 'react';
import './ComponentName.css';
import { Box } from '../Box/Box';
import { Text } from '../Text/Text';
import { spacingToStyle, cn } from '../utils';

export function ComponentName({
  variant = 'default',
  size = 'md',
  disabled = false,
  className,
  children,
  // Spacing props
  p, pt, pb, pl, pr, px, py,
  m, mt, mb, ml, mr, mx, my,
  ...props
}) {
  const spacingStyle = spacingToStyle({ p, pt, pb, pl, pr, px, py, m, mt, mb, ml, mr, mx, my });

  return (
    <Box
      className={cn(
        'cl-ComponentName',
        `cl-ComponentName--${variant}`,
        `cl-ComponentName--size-${size}`,
        disabled && 'cl-ComponentName--disabled',
        className
      )}
      style={spacingStyle}
      {...props}
    >
      <Text>{children}</Text>
    </Box>
  );
}
```

---

## CSS File Template

```css
/* src/{ComponentName}/{ComponentName}.css */

.cl-ComponentName {
  /* Base styles using theme tokens */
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

## Hooks Patterns

### State with controlled/uncontrolled support

```jsx
function useControllable(controlledValue, defaultValue, onChange) {
  const [internalValue, setInternalValue] = React.useState(defaultValue);
  const isControlled = controlledValue !== undefined;
  const value = isControlled ? controlledValue : internalValue;

  const setValue = React.useCallback((next) => {
    if (!isControlled) setInternalValue(next);
    onChange?.(next);
  }, [isControlled, onChange]);

  return [value, setValue];
}
```

### Click outside detection

```jsx
function useClickOutside(ref, handler) {
  React.useEffect(() => {
    const listener = (e) => {
      if (!ref.current || ref.current.contains(e.target)) return;
      handler(e);
    };
    document.addEventListener('mousedown', listener);
    document.addEventListener('touchstart', listener);
    return () => {
      document.removeEventListener('mousedown', listener);
      document.removeEventListener('touchstart', listener);
    };
  }, [ref, handler]);
}
```

### Keyboard handler

```jsx
function useKeydown(key, handler, active = true) {
  React.useEffect(() => {
    if (!active) return;
    const listener = (e) => {
      if (e.key === key) handler(e);
    };
    document.addEventListener('keydown', listener);
    return () => document.removeEventListener('keydown', listener);
  }, [key, handler, active]);
}
```

---

## Barrel Export Template (index.js)

```js
// src/index.js
export { theme } from './theme';
export { spacingToStyle, cn, generateId } from './utils';

export { Accordion } from './Accordion/Accordion';
export { Alert } from './Alert/Alert';
export { Avatar } from './Avatar/Avatar';
export { Badge } from './Badge/Badge';
export { Box } from './Box/Box';
export { Button } from './Button/Button';
export { ButtonGroup } from './ButtonGroup/ButtonGroup';
export { Card } from './Card/Card';
export { Checkbox } from './Checkbox/Checkbox';
export { Drawer } from './Drawer/Drawer';
export { EmptyState } from './EmptyState/EmptyState';
export { Icon } from './Icon/Icon';
export { List } from './List/List';
export { ListItem } from './ListItem/ListItem';
export { Modal } from './Modal/Modal';
export { Overlay } from './Overlay/Overlay';
export { Select } from './Select/Select';
export { SPACING } from './Spacing/Spacing';
export { Spinner } from './Spinner/Spinner';
export { Text } from './Text/Text';
export { TextInput } from './TextInput/TextInput';
export { Toast } from './Toast/Toast';
export { Toggle } from './Toggle/Toggle';
export { Tooltip } from './Tooltip/Tooltip';
```

---

## Utils Template (utils.js)

```js
// src/utils.js

/**
 * Extract spacing props and convert to CSS style object.
 */
export function spacingToStyle({ p, pt, pb, pl, pr, px, py, m, mt, mb, ml, mr, mx, my }) {
  const style = {};

  // Padding
  if (p !== undefined) style.padding = `${p}px`;
  if (px !== undefined) { style.paddingLeft = `${px}px`; style.paddingRight = `${px}px`; }
  if (py !== undefined) { style.paddingTop = `${py}px`; style.paddingBottom = `${py}px`; }
  if (pt !== undefined) style.paddingTop = `${pt}px`;
  if (pb !== undefined) style.paddingBottom = `${pb}px`;
  if (pl !== undefined) style.paddingLeft = `${pl}px`;
  if (pr !== undefined) style.paddingRight = `${pr}px`;

  // Margin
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

## Theme CSS Variables Pattern

Each set's `theme.js` should also inject CSS custom properties for use in `.css` files:

```js
// In theme.js — call this once at app init
export function injectThemeVars(theme) {
  const root = document.documentElement;
  root.style.setProperty('--cl-font-family', theme.typography.fontFamily);
  root.style.setProperty('--cl-color-primary', theme.colors.primary.main);
  root.style.setProperty('--cl-color-primary-light', theme.colors.primary.light);
  root.style.setProperty('--cl-color-primary-dark', theme.colors.primary.dark);
  root.style.setProperty('--cl-color-primary-contrast', theme.colors.primary.contrast);
  // ... repeat for all tokens
  root.style.setProperty('--cl-shadow-sm', theme.shadows.sm);
  root.style.setProperty('--cl-shadow-md', theme.shadows.md);
  root.style.setProperty('--cl-shadow-lg', theme.shadows.lg);
  root.style.setProperty('--cl-radius-sm', theme.borders.radius.sm);
  root.style.setProperty('--cl-radius-md', theme.borders.radius.md);
  root.style.setProperty('--cl-transition-normal', theme.transitions.duration.normal);
  root.style.setProperty('--cl-transition-ease', theme.transitions.easing.ease);
}
```
