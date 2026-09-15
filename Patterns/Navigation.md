# Navigation Pattern

## Purpose

Navigation helps users understand where they are, where they can go, and how to return to important areas.

## Core rule

Navigation must be consistent across Open Door Design projects. Users should not need to relearn basic page movement when switching applications.

## Required page structure

Every full page should include a skip link where repeated navigation exists. The standard page landmark model is intentionally sparse:

- Header or banner
- Primary navigation
- Main content
- Footer

Ordinary content sections inside Main are organized with headings, not additional named regions. Extra landmarks are reserved for distinct interactive or functional objects that users benefit from reaching directly, such as carousels, video players, audio players, and comparable application components. See `../Standards/Landmark Navigation Standards.md`.

## Skip link

Every page with repeated navigation must include a skip link as the first focusable control.

```html
<a class="odd-skip-link" href="#main">Skip to main content</a>
```

## Primary navigation

Use native links for navigation.

Use buttons only for actions that change the current page state, such as opening a menu.

## Navigation color standard

Primary navigation must be treated as a structural system, not as ordinary body link styling.

Rules:

- Do not style navigation with blue links.
- Do not allow navigation to inherit browser-default blue link styling.
- Use high-contrast dark neutral text for default navigation links unless a specific approved pattern is documented.
- Use Open Door Green for current page treatment, hover treatment, or brand emphasis.
- Current page treatment must not rely on color alone. Use `aria-current="page"` and a visible change such as background, border, underline, font weight, or shape.
- Navigation focus indicators must remain highly visible against the default, hover, and current-page states.

## Current page

Indicate the current page visually and programmatically.

```html
<a href="/standards/" aria-current="page">Standards</a>
```

## Link text

Links must describe their destination.

Good:

- Accessibility Standards
- Download Project Template
- Review Button Pattern

Avoid:

- Click here
- Learn more
- More
- Read this

## Keyboard behavior

- Tab moves through links and controls in DOM order.
- Focus order must match visual and reading order.
- Menus must not create keyboard traps.
- Escape closes expanded menus when JavaScript menus are used.
- Focus returns to the menu button after a menu closes.

## Screen reader behavior

Navigation regions should have useful names when more than one navigation area exists.

Examples:

```html
<nav aria-label="Primary">
<nav aria-label="Footer">
<nav aria-label="Lesson">
```

## Mobile behavior

- Navigation must work without hover.
- Collapsed navigation must use a real button.
- The menu button must expose expanded and collapsed state.
- Menu items must remain reachable at 320 CSS pixels.

## Reflow behavior

Navigation should wrap or collapse before it causes horizontal scrolling. Do not use fixed-width navigation bars.
