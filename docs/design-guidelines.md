# Design Guidelines

## Visual Direction

**Aesthetic:** macOS-native feel, modern and refined. Reference apps: Supabase, Linear, Notion.

**Principles:**
- Clean, minimal, generous whitespace
- Subtle shadows and borders over heavy dividers
- Smooth micro-animations (150-300ms transitions)
- Muted color palette with purposeful accent colors
- Respect platform conventions (macOS window chrome, native scrollbars)

## Typography

### Rules
- **Never use all-caps text.** No `uppercase` Tailwind class anywhere in the app.
- **Never use `tracking-wide`** or any wide letter-spacing. Default tracking only.
- **Never use arbitrary font-size values** (e.g., `text-[13px]`). Use default Tailwind scale: `text-xs`, `text-sm`, `text-base`, `text-lg`, `text-xl`, etc.
- If font size adjustment is needed beyond Tailwind defaults, do it manually via theme config — not inline arbitrary values.
- Prefer `font-medium` (500) for labels, `font-normal` (400) for body, `font-semibold` (600) for headings.

### Font Stack
- System font stack (San Francisco on macOS): `font-sans` with Tailwind default
- Monospace for code/technical values: `font-mono`

## Color Palette

- **Background:** Neutral grays (`bg-gray-50`, `bg-white`, `bg-gray-900` for dark)
- **Text:** High contrast (`text-gray-900` light mode, `text-gray-100` dark mode)
- **Borders:** Subtle (`border-gray-200` light, `border-gray-800` dark)
- **Accent:** Define a single brand accent color in Tailwind theme config
- **Destructive:** Red for delete/danger actions only
- Support light and dark modes from the start

## Component Patterns

### Base UI + shadcn/ui
- Use Base UI (`@base-ui-components/react`) as headless primitive layer
- Style with Tailwind classes following shadcn/ui patterns
- Use `cn()` helper (clsx + tailwind-merge) for conditional classes
- Use `class-variance-authority` (CVA) for component variants

### Button Hierarchy
- **Primary:** Filled accent color, used for main CTA only
- **Secondary:** Subtle background, for common actions
- **Ghost:** No background, for toolbar/icon actions
- **Destructive:** Red, for delete/remove actions

### Spacing
- Use Tailwind spacing scale consistently (`p-2`, `p-3`, `p-4`, `gap-2`, `gap-3`)
- No arbitrary spacing values (e.g., `p-[7px]`)
- Generous padding in panels and cards (`p-4` minimum)

## Layout

- Sidebar + main content pattern (like Linear)
- Resizable panels where appropriate
- Consistent header heights across views
- Content max-width for readability in wide screens

## Tailwind Restrictions

**Banned classes:**
- `uppercase`, `lowercase`, `capitalize` — never transform case
- `tracking-wide`, `tracking-wider`, `tracking-widest` — no wide letter-spacing
- Arbitrary values for font-size (e.g., `text-[14px]`) — use scale only

**Preferred patterns:**
- Use `rounded-lg` or `rounded-xl` for cards/panels (not `rounded-sm`)
- Use `shadow-sm` or `shadow` — avoid `shadow-lg` or heavier
- Use `transition-colors` or `transition-all` with `duration-150` or `duration-200`
