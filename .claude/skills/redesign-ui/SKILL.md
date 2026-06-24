---
name: redesign-ui
description: Redesign a Vue 3 application's UI into a modern SaaS-style interface with a vertical navigation sidebar on the left, consistent spacing, and a polished professional look. Replaces horizontal top nav bars with a collapsible left sidebar.
---

# Vue 3 SaaS UI Redesign

This skill transforms a Vue 3 application's layout from a top navigation bar into a modern SaaS-style interface with a **vertical left sidebar**, a clean topbar, consistent spacing, and a polished design system.

---

## Phase 1 — Explore Before Touching Anything

Before writing a single line, use the **Explore** subagent to understand the current app:

1. Read `client/src/App.vue` (or the main layout component) in full — note:
   - How the nav links are rendered (router-link, nav element, classes used)
   - What global styles exist (CSS variables, resets, shared classes)
   - How the `<router-view>` is placed
   - Any existing sticky/fixed positioning

2. Read `client/src/main.js` (or router file) — list all routes and their labels.

3. Read `client/src/components/FilterBar.vue` (if present) — understand how it attaches to the layout.

4. Skim 2–3 existing view files to note padding, card styles, and spacing conventions that must be preserved.

**Do not start writing until you have answers to all of the above.**

---

## Phase 2 — Design System to Apply

Use these tokens consistently throughout the redesign. Do not invent new values mid-implementation.

### Layout dimensions
| Token | Value | Purpose |
|---|---|---|
| `--sidebar-width` | `240px` | Expanded sidebar width |
| `--sidebar-collapsed-width` | `64px` | Icon-only collapsed sidebar |
| `--topbar-height` | `56px` | Thin topbar above content area |
| `--content-padding` | `1.5rem 2rem` | Main content area padding |

### Color palette (dark sidebar, light content)
| Token | Value | Usage |
|---|---|---|
| `--sidebar-bg` | `#0f172a` | Sidebar background |
| `--sidebar-text` | `#94a3b8` | Default nav item text |
| `--sidebar-text-active` | `#f8fafc` | Active nav item text |
| `--sidebar-active-bg` | `rgba(255,255,255,0.08)` | Active nav item bg |
| `--sidebar-hover-bg` | `rgba(255,255,255,0.05)` | Hover nav item bg |
| `--sidebar-border` | `rgba(255,255,255,0.06)` | Dividers inside sidebar |
| `--sidebar-accent` | `#3b82f6` | Active indicator bar |
| `--content-bg` | `#f8fafc` | Page background |
| `--topbar-bg` | `#ffffff` | Topbar background |
| `--topbar-border` | `#e2e8f0` | Topbar bottom border |

### Typography
- Font: inherit from existing app (do not change the font stack)
- Nav item font-size: `0.875rem`, font-weight: `500`
- Nav section label font-size: `0.688rem`, font-weight: `600`, letter-spacing: `0.08em`, uppercase, color: `#475569`
- Page title: keep existing `.page-header h2` styles

### Spacing scale
- Between sidebar nav items: `2px` gap
- Nav item padding: `0.625rem 1rem`
- Section label padding: `1.25rem 1rem 0.375rem`
- Sidebar logo area padding: `1.25rem 1rem`

---

## Phase 3 — Layout Structure to Implement

Replace the existing single-column (top nav → content) layout with:

```
┌─────────────────────────────────────────────────────────┐
│  SIDEBAR (240px, fixed, full height)                    │
│  ┌─────────────────────────────────────────────────┐   │
│  │ Logo / App Name                                  │   │
│  │─────────────────────────────────────────────────│   │
│  │ Nav items (router-links with icons + labels)     │   │
│  │   • Overview                                     │   │
│  │   • Inventory                                    │   │
│  │   • Orders                                       │   │
│  │   ...                                            │   │
│  │─────────────────────────────────────────────────│   │
│  │ Bottom: Language switcher + Profile menu         │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  MAIN AREA (flex: 1, margin-left: 240px)               │
│  ┌─────────────────────────────────────────────────┐   │
│  │ TOPBAR (56px, sticky, full-width of main area)  │   │
│  │   Left: Page title (dynamic from route)         │   │
│  │   Right: FilterBar (if present) + any actions   │   │
│  └─────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────┐   │
│  │ CONTENT (router-view, padding: 1.5rem 2rem)     │   │
│  └─────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

### App.vue shell template skeleton
```vue
<template>
  <div class="app-shell">
    <!-- Left sidebar -->
    <aside class="sidebar" :class="{ collapsed: sidebarCollapsed }">
      <div class="sidebar-logo">
        <span class="logo-icon"><!-- SVG or letter mark --></span>
        <span class="logo-text">{{ appName }}</span>
      </div>

      <nav class="sidebar-nav">
        <!-- Optional section label -->
        <span class="nav-section-label">Main</span>

        <router-link
          v-for="item in navItems"
          :key="item.path"
          :to="item.path"
          class="nav-item"
          :class="{ active: isActive(item.path) }"
        >
          <!-- Icon slot -->
          <span class="nav-icon" v-html="item.icon"></span>
          <span class="nav-label">{{ item.label }}</span>
        </router-link>
      </nav>

      <!-- Bottom sidebar area -->
      <div class="sidebar-footer">
        <LanguageSwitcher v-if="hasLanguageSwitcher" />
        <ProfileMenu v-if="hasProfileMenu" @show-profile-details="..." />
      </div>
    </aside>

    <!-- Main area -->
    <div class="main-area">
      <!-- Topbar -->
      <header class="topbar">
        <div class="topbar-left">
          <button class="sidebar-toggle" @click="sidebarCollapsed = !sidebarCollapsed">
            <!-- hamburger icon -->
          </button>
          <h1 class="page-title">{{ currentPageTitle }}</h1>
        </div>
        <div class="topbar-right">
          <!-- FilterBar or other controls go here -->
          <FilterBar v-if="hasFilterBar" />
        </div>
      </header>

      <!-- Page content -->
      <main class="content">
        <router-view />
      </main>
    </div>
  </div>
</template>
```

### Key CSS for the shell
```css
.app-shell {
  display: flex;
  min-height: 100vh;
  background: var(--content-bg);
}

.sidebar {
  width: var(--sidebar-width);
  min-height: 100vh;
  background: var(--sidebar-bg);
  display: flex;
  flex-direction: column;
  position: fixed;
  top: 0;
  left: 0;
  bottom: 0;
  z-index: 100;
  transition: width 0.2s ease;
  overflow: hidden;
}

.sidebar.collapsed {
  width: var(--sidebar-collapsed-width);
}

.sidebar.collapsed .nav-label,
.sidebar.collapsed .logo-text,
.sidebar.collapsed .nav-section-label {
  opacity: 0;
  pointer-events: none;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.625rem 1rem;
  color: var(--sidebar-text);
  text-decoration: none;
  font-size: 0.875rem;
  font-weight: 500;
  border-radius: 6px;
  margin: 1px 8px;
  transition: background 0.15s, color 0.15s;
  white-space: nowrap;
}

.nav-item:hover {
  background: var(--sidebar-hover-bg);
  color: var(--sidebar-text-active);
}

.nav-item.active {
  background: var(--sidebar-active-bg);
  color: var(--sidebar-text-active);
  position: relative;
}

/* Active left accent bar */
.nav-item.active::before {
  content: '';
  position: absolute;
  left: -8px;
  top: 4px;
  bottom: 4px;
  width: 3px;
  background: var(--sidebar-accent);
  border-radius: 0 2px 2px 0;
}

.main-area {
  margin-left: var(--sidebar-width);
  flex: 1;
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  transition: margin-left 0.2s ease;
}

.sidebar.collapsed ~ .main-area {
  margin-left: var(--sidebar-collapsed-width);
}

.topbar {
  height: var(--topbar-height);
  background: var(--topbar-bg);
  border-bottom: 1px solid var(--topbar-border);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 1.5rem;
  position: sticky;
  top: 0;
  z-index: 50;
}

.content {
  padding: var(--content-padding);
  flex: 1;
}
```

---

## Phase 4 — Nav Icons

Each nav item needs a small SVG icon (16×16 or 20×20). Use simple, recognisable icons from this set. Store them as inline SVG strings in the `navItems` array or as a separate `icons.js` utility:

| Route | Icon suggestion (heroicons outline style) |
|---|---|
| Overview / Dashboard | `<svg>` grid or home icon |
| Inventory | `<svg>` cube / box icon |
| Orders | `<svg>` clipboard / shopping bag icon |
| Finance / Spending | `<svg>` currency-dollar / chart-bar icon |
| Demand Forecast | `<svg>` trending-up / chart-line icon |
| Restocking | `<svg>` refresh / arrow-path icon |
| Reports | `<svg>` document-chart-bar / bar-chart icon |

Use `currentColor` for the icon fill/stroke so it inherits the nav item's text color automatically.

Example inline SVG icon (home):
```js
`<svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
  <path d="m3 9 9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/><polyline points="9 22 9 12 15 12 15 22"/>
</svg>`
```

---

## Phase 5 — FilterBar placement

If the app has a `FilterBar` component that was previously sticky below the top nav:
- Move it into the **topbar right slot** if the filters are compact (≤ 4 small dropdowns)
- OR keep it as a strip below the topbar inside `.content` before `<router-view>` if the filters need more space

Either way, **remove** the old `position: sticky` / `top: 70px` styles from FilterBar since stickiness is now handled by the topbar.

---

## Phase 6 — Active route detection

The sidebar needs to know the active route. Use one of these patterns depending on the router setup:

```js
// Option A — exact match for root, startsWith for nested
const isActive = (path) => {
  if (path === '/') return route.path === '/'
  return route.path.startsWith(path)
}

// Option B — use Vue Router's built-in active class
// router-link automatically adds .router-link-active and .router-link-exact-active
// Just style those classes instead of a custom isActive()
```

Prefer Option B (built-in) — set `active-class="active"` on each router-link and style `.nav-item.active`.

---

## Phase 7 — What NOT to change

- **View files** (`views/*.vue`) — do not touch page-level components. Only the shell (App.vue) and shared layout changes.
- **API layer** (`api.js`) — no changes needed.
- **Global badge, table, card styles** — preserve existing utility classes. Only replace top-nav and layout-wrapper CSS.
- **Component logic** — only visual/layout changes. No functional regressions.

---

## Phase 8 — Implementation steps (in order)

1. **Delegate to `vue-expert`** for all `.vue` file edits (CLAUDE.md mandates this).
2. Modify `App.vue` — replace the `<header class="top-nav">` block with the sidebar + topbar structure. Update the `<style>` block with the new CSS variables and layout rules. Remove old `.top-nav`, `.nav-container`, `.nav-tabs` rules.
3. If `FilterBar.vue` needs repositioning — update its CSS only (remove `position: sticky`, adjust padding).
4. Verify that the existing global styles (`.card`, `.badge`, `.table-container`, etc.) are still reachable in the new layout. They should be — they live in `App.vue`'s `<style>` block which is not scoped.

---

## Phase 9 — Verification checklist

After implementation, check all of the following using Playwright MCP tools (`mcp__playwright__*`) against `http://localhost:3000`:

- [ ] Sidebar renders on all pages, is not overlapped by content
- [ ] Active nav item highlights correctly when navigating
- [ ] Sidebar collapse toggle works (icon-only mode)
- [ ] FilterBar is accessible and functional in its new position
- [ ] All existing views still render correctly (no layout breakage)
- [ ] Content area does not go under the sidebar
- [ ] Page scrolls within `.content`, not the entire viewport
- [ ] No horizontal scroll introduced
- [ ] Profile menu and language switcher still work
- [ ] Responsive: on narrow viewports, sidebar can be hidden

---

## Common pitfalls

- **`position: fixed` sidebar + scrolling**: Make the `.main-area` scroll, not `body`. Set `overflow-y: auto` on `.content` or `.main-area`, not on `html/body`.
- **Z-index conflicts**: Sidebar at `z-index: 100`, topbar at `z-index: 50`, modals at `z-index: 200+`.
- **Transition flicker**: Add `overflow: hidden` to `.sidebar` to prevent icon labels from wrapping during the width transition.
- **FilterBar sticky position**: The old `top: 70px` offset (accounting for the old nav height) must be removed. In the new layout, stickiness within the content area is either handled by the topbar or removed entirely.
- **Router-link active class**: `vue-router` adds `.router-link-active` to parent routes and `.router-link-exact-active` to exact matches. Use `exact-active-class="active"` if you only want the exact match highlighted.
