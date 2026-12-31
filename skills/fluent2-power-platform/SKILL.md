---
name: fluent2-power-platform
description: Build and style Power Platform React applications (Power Apps Code Apps, Power Pages SPAs, PCF controls, Generative Pages) and standalone Fluent 2 HTML mockups using Microsoft Fluent 2 / Fluent UI React v9 (@fluentui/react-components), Griffel makeStyles, design tokens, and clean layout/interaction defaults. Optionally uses the Fluent UI MCP server (fluent-agent) and Inspo MCP when available. Triggers on "fluent 2", "fluent ui", "fluentui", "@fluentui/react-components", "fluent v9", "FluentProvider", "makeStyles", "Griffel", "fluent theme", or styling UIs for Power Platform / Dataverse.
---

# Fluent 2 (Fluent UI React v9) for Power Platform

Build clean, accessible, theme-aware UIs for Power Platform using **Fluent UI React v9** (`@fluentui/react-components` + `@fluentui/react-icons`) and **Griffel** (`makeStyles`), or Fluent 2 design tokens for standalone HTML/CSS mockups.

> **Attribution:** Derived and trimmed from Scott Durow's [`ui-fluentui-react`](https://github.com/scottdurow/power-platform-full-stack-skills/blob/main/skills/ui-fluentui-react/SKILL.md) skill in [`scottdurow/power-platform-full-stack-skills`](https://github.com/scottdurow/power-platform-full-stack-skills). Credit to **Scott Durow** for the original Fluent UI v9 Power Platform patterns, Griffel rules, and lessons-learned checklist. This version removes mandatory state/routing scaffold opinions (`zustand`, React Query, forced AppShell), adds Power Platform surface-specific rules, encodes clean Fluent 2 layout/interaction defaults, and optionally integrates MCP servers when configured.

> **Version rule:** Target **Fluent UI React v9 (`@fluentui/react-components`) only**. Never use v8 (`@fluentui/react`) or v0 (`@fluentui/react-northstar`) APIs.

---

## Layout & Interaction Principles

Apply these defaults when designing new screens, apps, or mockups (unless the host surface or user explicitly requires otherwise):

- **Skip redundant top header bars:** Do not add a decorative top app/suite bar when the browser or host chrome already frames the window. Let content start cleanly near the top edge.
- **Partition into viewport-fitted pages:** Avoid stacking every feature onto one long vertically scrolling page. Split distinct workflows (e.g., primary workspace, visual analytics, calendar/schedule) into dedicated pages navigated via a slim left navigation rail (`NavDrawer` / icon rail) so each view fits comfortably in a single viewport.
- **Hide preferences in a context menu:** Tuck secondary controls such as Light/Dark theme toggles, language selection, and user profile inside a `Menu` or `Popover` anchored to a compact bottom-rail avatar or overflow button—never spend permanent header space on them.
- **Avoid repetitive 4-KPI-card rows:** Do not default to the generic four-card stat strip at the top of a page. Prefer compact, integrated summary patterns—such as a single horizontal segmented distribution/progress bar with inline figures and clickable filter chips.
- **No noisy explainer copy:** Omit instructional micro-copy (e.g., *"Click any cell to edit"*, *"Click a chart to filter"*) from the main canvas. Rely on clear visual affordances, hover states, and tooltips instead.
- **Summon entry/creation forms in a right-side `OverlayDrawer`:** Keep the main workspace uncluttered by placing create/add forms inside a Fluent 2 right-side `OverlayDrawer`, summoned by a clear, prominent accent (`appearance="primary"`) CTA button.
- **Interactive diagrams as filters with subtle motion:** Give chart segments, bars, and legends subtle `ease-in-out` hover pop/emphasis transitions and floating tooltips that show the metric alongside a filter hint (e.g., *"Click to filter"* / *"Click to clear filter"*). Clicking a diagram element should toggle filtering/highlighting across related views.
- **Actionable snackbars/toasts with Undo:** Keep mutation feedback toasts (`<Toaster>` / snackbar) visible long enough to react (~5–6 seconds, pausing on hover) and include an inline **Undo** action for reversible additions, edits, and deletions.

---

## Optional MCP Tools (When Available)

This skill works standalone with **no MCP servers required**. If either of the optional MCP servers below is configured in your environment, use them as follows:

### 1. Fluent UI MCP (`fluent-agent` — `https://chat.fluentui.dev/mcp/server/`, optional)
When available, use `fluent-agent` as the live reference for exact Fluent 2 / v9 details instead of guessing from memory:
- **Component APIs & props:** Verify v9 component names, slots, events, and composition (especially `DataGrid`, `OverlayDrawer`/`InlineDrawer`, `Combobox`, `Dialog`, `Menu`, `Popover`, `Toolbar`).
- **Icons (`@fluentui/react-icons`):** Search for exact icon names, `Regular` vs `Filled` variants, and sized exports (`Add16Regular`, `Add24Regular`).
- **Design tokens:** Look up exact semantic token names (`tokens.color*`, `tokens.spacing*`, `tokens.fontSize*`, `tokens.shadow*`, `tokens.borderRadius*`).
- **Accessibility & theming:** Confirm ARIA patterns, keyboard behavior, and `createLightTheme` / `createDarkTheme` customization.

*(Optional; uses Microsoft Entra ID OAuth on first connection.)*

### 2. Design Inspiration MCP (`inspo` — `https://inspomcp.dev/api/mcp`, optional)
Optional free, no-auth archive of real production websites (screenshots, palettes, macrostructures, reference components) for visual layout inspiration before writing UI.

- **When to call `inspo`:**
  - Designing a new dashboard, landing page, portal screen, or overview layout where the visual structure is open-ended.
  - Redesigning an existing screen to improve visual hierarchy, spacing rhythm, or information density.
  - The user asks for design references or names an aesthetic direction.
- **When NOT to call `inspo`:**
  - Routine CRUD, bug fixes, tests, or screens that follow an already-established layout in the repo.
  - PCF controls that must mirror native Model-Driven App chrome.
- **Golden rule (Inspo + Fluent 2):** Take **layout macrostructure, visual hierarchy, section rhythm, and composition** from Inspo — then **implement strictly in Fluent 2 components, Griffel `makeStyles`, and `tokens.*`**. Never copy raw Tailwind classes, hardcoded hex colors, or non-Fluent fonts from Inspo over Fluent 2 tokens. (If matching a customer's brand accent from `get_design_system`, map it into a Fluent 2 `BrandVariants` theme via `createLightTheme` / `createDarkTheme`.)
- **Budget-friendly tool flow:**
  1. Start with `recommend` (give it a short brief) to get a macrostructure pick, 5 real exemplars, and matching reference components.
  2. Optionally refine with `search_screens`, `find_examples_for_macrostructure`, or `find_components` (use `get_filters` to see valid filter values).
  3. Inspect 2–3 top picks with `get_screen`, or grab a structural skeleton via `find_reference_components` → `get_reference_jsx`, then translate cleanly to Fluent 2 TSX.

---

## Power Platform Surface Rules

Apply the rules for the host surface you are building on:

| Surface | Host Constraints & Fluent 2 Setup |
|---|---|
| **Power Apps Code Apps** | Runs inside an iframe where the host controls the URL. Always use `HashRouter` (never `BrowserRouter`). Use `100%` height/width (not `100vh`/`100vw`). Wrap root in `<FluentProvider theme={webLightTheme} style={{ height: '100%' }}>`. If using TanStack Query, set `refetchOnWindowFocus: false` to avoid spurious iframe focus refetches. |
| **Power Pages SPAs** | Standard `@fluentui/react-components` + Griffel setup. `inspo` (if configured) is especially valuable here for public/portal layouts while keeping Fluent 2 accessibility and theming. |
| **PCF Controls** | Do **not** add app shells, routers, or duplicate bundled Fluent themes. Declare `<platform-library name="React" ... />` and `<platform-library name="Fluent" version="9.x" />` in `ControlManifest.Input.xml`, and pass `context.fluentDesignLanguage?.tokenTheme ?? webLightTheme` to `<FluentProvider>` so the control inherits the host MDA theme. |
| **Model-Driven Generative Pages** | Respect the generative page host runtime constraints (`RuntimeTypes.ts`, supported imports) first; apply Fluent 2 tokens, Griffel, and accessibility rules within that boundary. |

---

## Core Fluent 2 Setup

### Packages
- `@fluentui/react-components` — core v9 components, hooks, `makeStyles`, `mergeClasses`, `tokens`
- `@fluentui/react-icons` — Fluent System Icons (`{Name}{Size?}{Regular|Filled}`)
- `@fluentui/react-datepicker-compat` / `@fluentui/react-timepicker-compat` — compat packages when date/time pickers are needed

### Root `FluentProvider` & Height Chain
Every Fluent v9 tree must be wrapped in `<FluentProvider>`. For full-height app layouts (Code Apps / SPAs), preserve the height chain:
```tsx
// Ensure html, body, #root all have height: 100%
<FluentProvider theme={isDark ? webDarkTheme : webLightTheme} style={{ height: "100%" }}>
  <App />
</FluentProvider>
```
- Default to `webLightTheme` for business/enterprise apps (use `teamsLightTheme` / `teamsDarkTheme` inside Teams).
- For brand customization, extend `webLightTheme` / `webDarkTheme` or generate via `createLightTheme(brandVariants)` / `createDarkTheme(brandVariants)` — never hardcode hex colors inside components.
- For standalone apps (Code Apps / Power Pages), prefer supporting a light/dark toggle initialized from `prefers-color-scheme` and persisted in `localStorage`.

---

## Griffel (`makeStyles`) & Layout Rules

Call `makeStyles()` at module level and combine classes with `mergeClasses()`:
```tsx
import { makeStyles, mergeClasses, tokens } from "@fluentui/react-components";

const useStyles = makeStyles({
  root: {
    display: "flex",
    flexDirection: "column",
    gap: tokens.spacingVerticalM,
    padding: tokens.spacingHorizontalL,
  },
});
```

- **Tokens only:** Always use `tokens.*` for colors, spacing (`spacingVerticalXS`–`XXL`, `spacingHorizontalXS`–`XXL`), typography (`fontSizeBase200`–`600`, `lineHeightBase*`, `fontWeight*`), radii (`borderRadius*`), and shadows (`shadow*`).
- **No inline styles:** Use `makeStyles` everywhere. **Only exception:** `<Divider style={{ flexGrow: 0 }} />` inside flex containers (overrides Fluent's internal `flexGrow: 1` default) and `style={{ height: "100%" }}` on `<FluentProvider>`.
- **Safe `mergeClasses()`:** Never concatenate Griffel classes with template strings (`` `${styles.a} ${styles.b}` ``). Pass each class separately (`mergeClasses(styles.base, cond && styles.active, className)`) with consumer `className` last. Treat `mergeClasses()` console warnings as bugs.
- **Griffel longhand properties:**
  - Always use longhand transitions (`transitionProperty`, `transitionDuration`, `transitionTimingFunction`) — shorthand `transition` can fail to animate in Griffel.
  - Under strict TypeScript, prefer longhand border properties (`borderTopWidth`, `borderTopStyle`, `borderTopColor`, etc.) if `borderWidth`/`borderColor` shorthands fail type-checking.
- **Flex & scroll hygiene:**
  - Put `flexShrink: 0` on fixed headers, toolbars, left navs, and footers.
  - Put `minWidth: 0` on main flex content areas and `minHeight: 0` on flex scroll containers.
  - Place pagination **outside** (as a sibling of) the `DataGrid` scroll container.
- **CSS Grid spans:** For cells covered by a multi-row/column span, render `<div style={{ visibility: "hidden" }} />` rather than returning `null` so subsequent cells don't shift left.

---

## Component & Dataverse Patterns

- **Buttons:** `"primary"` (one main CTA per section), `"secondary"` (cancel/back), `"subtle"` (row/icon actions), `"outline"` (secondary CTA), `"transparent"` (inline/nav). Always put `aria-label` on icon-only buttons.
- **Forms:** Wrap every input in `<Field label="..." validationState="..." validationMessage="...">`. Read values from Fluent's second callback arg: `(_, data) => data.value` (not `e.target.value`).
- **Option sets / status badges:** Map Dataverse choice values to a typed `Record<number, { label: string; color: BadgeProps["color"] }>` config instead of scattered `switch` statements.
- **Async UI completeness:** Every data-driven view should handle **loading** (`<Spinner>` or theme-aware loading overlay), **error** (`<MessageBar intent="error">`), **empty** (`<MessageBar intent="info">` or empty state), **disabled during mutation**, **delete confirmation** (`<Dialog>` naming the specific record), and **toast feedback** (`<Toaster>` + `useToastController`).
- **Accessibility:** Use `useId()` for unique IDs; give clickable cards `role="button"`, `tabIndex={0}`, and Enter/Space handlers; give scrollable regions (`overflow: auto`) `tabIndex={0}`, `role="region"`, and `aria-label`.

---

## High-Signal v9 Gotchas (Avoid These Mistakes)

| Avoid (Legacy / Bug-Prone) | Use Instead (Fluent 2 / v9) |
|---|---|
| v8 `Stack`, `DetailsList`, `Modal`, `Panel` | CSS Flex/Grid (`makeStyles`), `DataGrid`, `Dialog` + `DialogSurface`, `OverlayDrawer` / `InlineDrawer` |
| `DrawerOverlay` / `DrawerInline` | `OverlayDrawer` / `InlineDrawer` (exact v9 export names) |
| `onCheckedValueChange` on `<MenuList>` | Put `onCheckedValueChange` on `<Menu>` |
| Controlled `displayValue` on `SpinButton` | Plain `<Input>` with number/currency formatting & parsing |
| Uncontrolled `DataGrid` sort or `compare: () => 0` | Controlled `sortState`, `onSortChange` using callback's `sortDirection`, stable `getRowId`, 2-arg `compare: (a, b) => 0` for server-side sort, reset page to 1 on sort/filter change |
| Sticky `DataGrid` headers without cell background | Set explicit token `backgroundColor` on each sticky header cell; set `overflowX: "auto"` on resizable-column containers; use `<TableCellLayout truncate>` |
| `BrowserRouter` in Power Apps Code Apps | `HashRouter` |
| `100vh` / `100vw` in iframe-hosted apps | `100%` / `100%` with full height chain |
| Hardcoded back routes (`navigate("/list")`) | Pass `{ state: { from } }` and return to caller route |
