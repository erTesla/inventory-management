---
name: frontend-design
description: Redesign the app layout from top navigation to a modern SaaS-style vertical sidebar. Use when asked to add a sidebar, change navigation to sidebar, or modernize the app layout.
---

# SaaS UI Redesign: Vertical Sidebar Layout

Transform the Factory Inventory Management app from a top navigation bar layout into a modern SaaS-style interface with a vertical sidebar, consistent spacing, and a polished professional look.

**Delegate all `.vue` file modifications to the `vue-expert` agent.**

## Design Tokens

```
Sidebar background:      #0f172a
Sidebar width:           240px (collapsed: 64px)
Nav text default:        rgba(255,255,255,0.5)
Nav text hover:          rgba(255,255,255,0.85)
Nav text active:         #ffffff
Active indicator:        3px solid #3b82f6 left border + rgba(59,130,246,0.12) bg
Hover bg:                rgba(255,255,255,0.06)
Dividers:                rgba(255,255,255,0.08)
Nav item padding:        0.5rem 0.75rem
Nav item border-radius:  6px
Nav item gap:            0.75rem
Logo font:               0.9375rem / 700 weight
Nav font:                0.8125rem / 500 weight
Section label font:      0.6875rem / 600 weight, uppercase, rgba(255,255,255,0.35)
Content area bg:         #f8fafc
Transition:              all 0.2s ease
```

## Layout Structure

```
+--------------------+------------------------------------------+
|                    |  FilterBar (sticky top: 0 inside main)   |
|     SIDEBAR        |------------------------------------------|
|     (fixed)        |                                          |
|                    |  <router-view />                         |
|  - Logo/Brand      |  (scrollable content area)               |
|  - Nav section     |                                          |
|    - Overview      |                                          |
|    - Inventory     |                                          |
|    - Orders        |                                          |
|    - Finance       |                                          |
|    - Demand        |                                          |
|    - Reports       |                                          |
|  - (spacer)        |                                          |
|  - Collapse toggle |                                          |
|  - Lang switcher   |                                          |
|  - User profile    |                                          |
+--------------------+------------------------------------------+
```

## Step 1: Modify `client/src/App.vue`

### Template Changes

Remove the entire `<header class="top-nav">...</header>` block. Replace with a sidebar `<aside>`. Move `<FilterBar />` inside `<main>`.

New template structure:

```vue
<template>
  <div class="app" :class="{ 'sidebar-collapsed': isSidebarCollapsed }">
    <aside class="sidebar">
      <div class="sidebar-logo">
        <div class="logo-icon">
          <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
            <rect x="1" y="1" width="8" height="8" rx="2" fill="#3b82f6"/>
            <rect x="11" y="1" width="8" height="8" rx="2" fill="#60a5fa" opacity="0.6"/>
            <rect x="1" y="11" width="8" height="8" rx="2" fill="#60a5fa" opacity="0.6"/>
            <rect x="11" y="11" width="8" height="8" rx="2" fill="#3b82f6"/>
          </svg>
        </div>
        <div class="logo-text" v-show="!isSidebarCollapsed">
          <span class="logo-name">Factory IMS</span>
          <span class="logo-subtitle">{{ t('nav.subtitle') || 'Inventory Management' }}</span>
        </div>
      </div>

      <nav class="sidebar-nav">
        <div class="nav-section-label" v-show="!isSidebarCollapsed">Menu</div>
        <router-link to="/" class="nav-item" :class="{ active: $route.path === '/' }" :title="isSidebarCollapsed ? t('nav.overview') : ''">
          <svg class="nav-icon" width="18" height="18" viewBox="0 0 18 18" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
            <rect x="1.5" y="1.5" width="6" height="6" rx="1"/>
            <rect x="10.5" y="1.5" width="6" height="6" rx="1"/>
            <rect x="1.5" y="10.5" width="6" height="6" rx="1"/>
            <rect x="10.5" y="10.5" width="6" height="6" rx="1"/>
          </svg>
          <span class="nav-label" v-show="!isSidebarCollapsed">{{ t('nav.overview') }}</span>
        </router-link>
        <router-link to="/inventory" class="nav-item" :class="{ active: $route.path === '/inventory' }" :title="isSidebarCollapsed ? t('nav.inventory') : ''">
          <svg class="nav-icon" width="18" height="18" viewBox="0 0 18 18" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
            <path d="M2.25 6.75L9 2.25l6.75 4.5v6.75L9 18 2.25 13.5z" fill="none"/>
            <path d="M9 9v9M2.25 6.75L9 11.25l6.75-4.5" fill="none"/>
          </svg>
          <span class="nav-label" v-show="!isSidebarCollapsed">{{ t('nav.inventory') }}</span>
        </router-link>
        <router-link to="/orders" class="nav-item" :class="{ active: $route.path === '/orders' }" :title="isSidebarCollapsed ? t('nav.orders') : ''">
          <svg class="nav-icon" width="18" height="18" viewBox="0 0 18 18" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
            <path d="M3 2.25h12a.75.75 0 01.75.75v12a.75.75 0 01-.75.75H3a.75.75 0 01-.75-.75V3a.75.75 0 01.75-.75z"/>
            <path d="M6 6.75h6M6 9.75h6M6 12.75h3"/>
          </svg>
          <span class="nav-label" v-show="!isSidebarCollapsed">{{ t('nav.orders') }}</span>
        </router-link>
        <router-link to="/spending" class="nav-item" :class="{ active: $route.path === '/spending' }" :title="isSidebarCollapsed ? t('nav.spending') : ''">
          <svg class="nav-icon" width="18" height="18" viewBox="0 0 18 18" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="9" cy="9" r="7.5"/>
            <path d="M9 4.5v9M11.25 6.75H7.875a1.125 1.125 0 000 2.25h2.25a1.125 1.125 0 010 2.25H6.75"/>
          </svg>
          <span class="nav-label" v-show="!isSidebarCollapsed">{{ t('nav.spending') }}</span>
        </router-link>
        <router-link to="/demand" class="nav-item" :class="{ active: $route.path === '/demand' }" :title="isSidebarCollapsed ? t('nav.demand') : ''">
          <svg class="nav-icon" width="18" height="18" viewBox="0 0 18 18" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
            <polyline points="2.25 12.75 6.75 8.25 10.5 12 15.75 5.25"/>
            <polyline points="11.25 5.25 15.75 5.25 15.75 9.75"/>
          </svg>
          <span class="nav-label" v-show="!isSidebarCollapsed">{{ t('nav.demand') }}</span>
        </router-link>
        <router-link to="/reports" class="nav-item" :class="{ active: $route.path === '/reports' }" :title="isSidebarCollapsed ? 'Reports' : ''">
          <svg class="nav-icon" width="18" height="18" viewBox="0 0 18 18" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
            <rect x="2.25" y="9" width="3" height="6.75" rx="0.5"/>
            <rect x="7.5" y="5.25" width="3" height="10.5" rx="0.5"/>
            <rect x="12.75" y="2.25" width="3" height="13.5" rx="0.5"/>
          </svg>
          <span class="nav-label" v-show="!isSidebarCollapsed">Reports</span>
        </router-link>
      </nav>

      <div class="sidebar-footer">
        <button class="collapse-toggle" @click="isSidebarCollapsed = !isSidebarCollapsed" :title="isSidebarCollapsed ? 'Expand sidebar' : 'Collapse sidebar'">
          <svg width="18" height="18" viewBox="0 0 18 18" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" :style="{ transform: isSidebarCollapsed ? 'rotate(180deg)' : '' }">
            <polyline points="11.25 3.75 5.25 9 11.25 14.25"/>
          </svg>
          <span class="nav-label" v-show="!isSidebarCollapsed">Collapse</span>
        </button>
        <div class="sidebar-divider"></div>
        <LanguageSwitcher />
        <ProfileMenu
          @show-profile-details="showProfileDetails = true"
          @show-tasks="showTasks = true"
        />
      </div>
    </aside>

    <main class="main-content">
      <FilterBar />
      <div class="content-area">
        <router-view />
      </div>
    </main>

    <!-- Modals stay the same -->
  </div>
</template>
```

### Script Changes

Add to the setup:
```javascript
const isSidebarCollapsed = ref(false)
```

Return `isSidebarCollapsed` from setup (or it's auto-exposed with `<script setup>`).

### Style Changes

Remove ALL these style blocks:
- `.top-nav`, `.nav-container`, `.nav-tabs`, `.nav-tabs a`, `.logo`, `.logo h1`, `.subtitle`
- `.nav-right` and related styles

Add these NEW styles (keep all existing global styles for `.page-header`, `.stats-grid`, `.card`, `.badge`, `table`, etc.):

```css
/* Sidebar Layout */
.app {
  display: flex;
  min-height: 100vh;
}

.sidebar {
  position: fixed;
  top: 0;
  left: 0;
  bottom: 0;
  width: 240px;
  background: #0f172a;
  display: flex;
  flex-direction: column;
  z-index: 100;
  transition: width 0.2s ease;
  overflow: hidden;
}

.sidebar-collapsed .sidebar {
  width: 64px;
}

/* Logo */
.sidebar-logo {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 1.25rem 1rem;
  border-bottom: 1px solid rgba(255,255,255,0.08);
}

.logo-icon {
  flex-shrink: 0;
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.logo-text {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.logo-name {
  font-size: 0.9375rem;
  font-weight: 700;
  color: #ffffff;
  white-space: nowrap;
}

.logo-subtitle {
  font-size: 0.6875rem;
  color: rgba(255,255,255,0.4);
  white-space: nowrap;
}

/* Navigation */
.sidebar-nav {
  flex: 1;
  padding: 0.75rem;
  overflow-y: auto;
}

.nav-section-label {
  font-size: 0.6875rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: rgba(255,255,255,0.35);
  padding: 0.5rem 0.75rem 0.375rem;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.5rem 0.75rem;
  border-radius: 6px;
  font-size: 0.8125rem;
  font-weight: 500;
  color: rgba(255,255,255,0.5);
  text-decoration: none;
  transition: all 0.15s ease;
  margin-bottom: 2px;
  border-left: 3px solid transparent;
  white-space: nowrap;
}

.nav-item:hover {
  color: rgba(255,255,255,0.85);
  background: rgba(255,255,255,0.06);
}

.nav-item.active {
  color: #ffffff;
  background: rgba(59,130,246,0.12);
  border-left-color: #3b82f6;
}

.nav-icon {
  flex-shrink: 0;
  width: 18px;
  height: 18px;
}

.nav-label {
  overflow: hidden;
  text-overflow: ellipsis;
}

/* Sidebar Footer */
.sidebar-footer {
  margin-top: auto;
  padding: 0.5rem 0.75rem 0.75rem;
  border-top: 1px solid rgba(255,255,255,0.08);
}

.sidebar-divider {
  height: 1px;
  background: rgba(255,255,255,0.08);
  margin: 0.5rem 0;
}

.collapse-toggle {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  width: 100%;
  padding: 0.5rem 0.75rem;
  border: none;
  background: none;
  color: rgba(255,255,255,0.4);
  font-size: 0.8125rem;
  font-weight: 500;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.15s ease;
  white-space: nowrap;
}

.collapse-toggle:hover {
  color: rgba(255,255,255,0.7);
  background: rgba(255,255,255,0.06);
}

.collapse-toggle svg {
  flex-shrink: 0;
  transition: transform 0.2s ease;
}

/* Main Content */
.main-content {
  margin-left: 240px;
  flex: 1;
  min-height: 100vh;
  background: #f8fafc;
  transition: margin-left 0.2s ease;
  max-width: none;
  width: calc(100% - 240px);
}

.sidebar-collapsed .main-content {
  margin-left: 64px;
  width: calc(100% - 64px);
}

.content-area {
  max-width: 1600px;
  margin: 0 auto;
  padding: 1.5rem 2rem;
}

/* Responsive */
@media (max-width: 1024px) {
  .sidebar { width: 64px; }
  .sidebar .logo-text,
  .sidebar .nav-label,
  .sidebar .nav-section-label { display: none !important; }
  .main-content { margin-left: 64px; width: calc(100% - 64px); }
}

@media (max-width: 768px) {
  .sidebar {
    transform: translateX(-100%);
    width: 240px;
    z-index: 200;
  }
  .sidebar.sidebar-open { transform: translateX(0); }
  .main-content { margin-left: 0; width: 100%; }
}
```

## Step 2: Modify `client/src/components/FilterBar.vue`

Change the sticky `top` value:
```css
/* Old */
.filters-bar {
  position: sticky;
  top: 70px;
}

/* New */
.filters-bar {
  position: sticky;
  top: 0;
}
```

Remove `max-width: 1600px; margin: 0 auto;` from `.filters-container` if present (the content-area parent handles max-width now).

## Step 3: Modify `client/src/components/ProfileMenu.vue`

Restyle for dark sidebar context:

**Button styling changes:**
```css
.profile-button {
  display: flex;
  align-items: center;
  gap: 0.625rem;
  padding: 0.5rem 0.75rem;
  background: transparent;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  width: 100%;
  transition: all 0.15s ease;
}

.profile-button:hover {
  background: rgba(255,255,255,0.06);
}

.profile-name {
  font-size: 0.8125rem;
  font-weight: 500;
  color: rgba(255,255,255,0.7);
}

.chevron { color: rgba(255,255,255,0.3); }
```

**Dropdown opens UPWARD:**
```css
.profile-dropdown-menu {
  position: absolute;
  bottom: calc(100% + 0.5rem);  /* Opens up instead of down */
  left: 0;                       /* Align to left of sidebar */
  right: auto;
  min-width: 280px;
  /* keep rest of dropdown styles the same */
}
```

## Step 4: Modify `client/src/components/LanguageSwitcher.vue`

Same dark-context treatment as ProfileMenu:

**Button:**
```css
.language-button {
  display: flex;
  align-items: center;
  gap: 0.625rem;
  padding: 0.5rem 0.75rem;
  background: transparent;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  width: 100%;
  color: rgba(255,255,255,0.5);
  transition: all 0.15s ease;
}

.language-button:hover {
  background: rgba(255,255,255,0.06);
  color: rgba(255,255,255,0.7);
}
```

**Dropdown opens upward:**
```css
.language-dropdown-menu {
  position: absolute;
  bottom: calc(100% + 0.5rem);
  left: 0;
  right: auto;
  min-width: 160px;
}
```

## Verification

After implementation, verify:
1. Sidebar renders on left with dark background
2. All 6 nav items work with correct routing and active states
3. Collapse toggle shrinks sidebar to 64px (icons only with tooltips)
4. FilterBar is sticky at top of content area
5. ProfileMenu dropdown opens upward from sidebar bottom
6. LanguageSwitcher dropdown opens upward
7. All modals (profile, tasks) still work
8. All views render correctly in the content area
9. Responsive: test at 1024px and 768px breakpoints
