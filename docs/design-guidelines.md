# NukeViet CMS — Design Guidelines

## Overview

Design guidelines extracted from NukeViet 5 admin_future theme SCSS. Use these as the source of truth for all marketing materials and UI work.

## Color System

### Primary Colors
```
Blue (Primary):  #4285f4
Green (Success): #27ad57
Red (Danger):    #ee3232
Cyan (Info):     #17a2b8
```

### Neutral Scale
```
White:    #fff
Gray 100: #f9f9f9  (light bg)
Gray 200: #e5e5e5  (borders)
Gray 300: #d5d5d5  (disabled borders)
Gray 400: #ced4da  (input borders)
Gray 500: #adb5bd  (muted text)
Gray 600: #666     (body text)
Gray 700: #495057  (strong text)
Gray 800: #343a40  (headings)
Gray 900: #212529  (darkest text)
Main BG:  #eee     (page background)
```

## Typography

### Font Stack
```css
font-family: Roboto, system-ui, -apple-system, "Segoe UI", "Helvetica Neue",
  "Noto Sans", "Liberation Sans", Arial, sans-serif,
  "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji";
```

### Type Scale
| Level | Size | Pixels |
|-------|------|--------|
| Base | 0.8125rem | 13px |
| H6 | 0.8125rem | 13px |
| H5 | 1.125x base | 18px |
| H4 | 1.25x base | 20px |
| H3 | 1.375x base | 22px |
| H2 | 1.5x base | 24px |
| H1 | 1.625x base | 28px |

## Spacing & Layout

- **Spacer unit**: 1rem (16px)
- **Grid**: 24-column layout system (NukeViet custom)
- **Theme breakpoint**: 767.98px (mobile/desktop split)
- **Border width**: 1px
- **Border color**: #e5e5e5

## Border Radius

| Size | Value |
|------|-------|
| Default | 3px (0.1875rem) |
| Small | 2px (0.125rem) |
| Large | Used for cards/modals (variable) |

## Shadows

- Shadows enabled globally (`$enable-shadows: true`)
- Button box-shadow: none
- Focus ring: transparent (no visible focus ring outline)

## Component Patterns

### Buttons
- Primary: Blue (#4285f4) bg, white text
- Secondary (light mode): Light bg
- Secondary (dark mode): Secondary color bg
- Border radius: 3px

### Toasts/Notifications
| Type | Color |
|------|-------|
| Primary | #4285f4 |
| Success | #27ad57 |
| Error/Danger | #ee3232 |
| Info | #17a2b8 |
| Warning | Bootstrap warning |
| Light | #f9f9f9 |
| Dark | #212529 |

### Links
- Decoration: none
- Color: inherits primary blue

## Dark Mode

NukeViet 5 supports dark mode via `[data-bs-theme="dark"]` / `[data-theme="dark"]` attributes. Separate dark variables defined in `scss/admin_future/_variables-dark.scss`.

## Framework Dependencies

- Bootstrap 5.3.3 (customized)
- Font Awesome 6.5.1
- jQuery UI (datepicker, autocomplete)
- Select2 (dropdowns)
- Flatpickr (date/time picker)

## Source Files

| File | Purpose |
|------|---------|
| `scss/admin_future/_variables.scss` | Color/typography variables |
| `scss/admin_future/_variables-dark.scss` | Dark mode overrides |
| `scss/admin_future/_root.scss` | CSS custom properties |
| `scss/core/_variables.scss` | Core component variables |
| `scss/core/_root.scss` | Core CSS custom properties |
