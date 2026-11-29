# SaaS MVP UI Patterns

## Pattern Selection Guide

| Brief contains... | Use pattern |
|---|---|
| "dashboard", "overview", "home" | App Dashboard |
| "pricing", "plans", "upgrade" | Pricing Page |
| "onboarding", "setup", "get started" | Onboarding Flow |
| "settings", "account", "profile" | Settings Screen |
| "table", "list", "records", "manage" | Data Table View |
| "login", "sign up", "auth" | Auth Screen |
| "landing", "marketing", "hero" | Marketing Landing |
| "empty", "no data", "first time" | Empty State |

---

## App Dashboard

**Layout**: Sidebar nav (240px) + main content area
**Zones**:
- Top: KPI metric cards (3–4 across, prominent numbers)
- Middle: Primary chart or activity feed (60% width) + secondary panel (40%)
- Bottom: Recent items table or quick-action list

**Rules**:
- KPI cards: large number, label, delta vs. previous period (color-coded)
- Sidebar: product logo, nav links with active state, user avatar at bottom
- Use card surfaces to separate content zones, not just whitespace

---

## Pricing Page

**Layout**: Centered column, max-width 960px
**Structure**:
- Headline + subheadline (benefit-focused, not feature-focused)
- Toggle: Monthly / Annual (with savings badge)
- 3-column plan cards: Free | Pro | Enterprise
- Recommended plan has visual lift (border, background, badge)
- Feature comparison table below the cards

**Rules**:
- Price: large, dominant. Billing period: small, muted
- CTA per card: different label per tier ("Start free" / "Start trial" / "Contact sales")
- Feature rows: checkmark / dash / custom value, never just text

---

## Onboarding Flow

**Layout**: Centered card, progress indicator at top
**Structure**:
- Step indicator (dots or numbered steps, current highlighted)
- Illustration or icon (contextual to the step)
- Heading (action-oriented: "Connect your first project")
- Form or action area
- Primary CTA + "Skip for now" link

**Rules**:
- Max 5 steps. Each step = one decision or one input group
- Never ask for info you could collect later
- Final step = a success state that says what is ready and what to do next (one small celebration moment is fine here, never confetti on every step)

---

## Data Table View

**Layout**: Full-width with toolbar above table
**Toolbar**: Search input + filter chips + bulk actions (hidden until rows selected) + "New [item]" button (right-aligned)
**Table**:
- Sticky header row
- Checkbox column (first)
- Status column always uses badge (color + label)
- Actions column (last): "..." overflow menu or icon buttons
- Pagination or infinite scroll at bottom

**Rules**:
- Row hover: subtle background shift
- Sortable columns: show sort icon on hover, active sort highlighted
- Empty state: illustration + explanation + primary CTA inside the table area
- Skeleton loaders for initial load, not spinners

---

## Settings Screen

**Layout**: Two columns: settings nav (left, 220px) + form content (right)
**Nav sections**: Account, Team, Billing, Integrations, Notifications, Security
**Form areas**:
- Grouped by concern (not one long scrolling form)
- Each group has heading + optional description
- Save button per section (not one global save)
- Destructive actions (delete account) at the bottom, visually separated, danger-styled

---

## Auth Screen

**Layout**: Split-screen (50/50) or centered card
**Left side (split)**: Brand illustration, testimonial quote, or product screenshot
**Right side / Card**:
- Logo
- Heading that names the action ("Log in to [Product]" / "Create your account")
- Social auth buttons (Google, GitHub) if applicable, above the divider
- Email + password fields
- Primary CTA
- Toggle link: "Don't have an account? Sign up"

**Rules**:
- Never ask for more than email + password on sign-up; defer name, company, etc. to onboarding
- Show/hide password toggle on password field
- "Forgot password?" link below password field, right-aligned

---

## Empty State

Three variants based on context:

**First-time empty** (user has never added data):
- Illustration (friendly, contextual)
- "You haven't added any [X] yet"
- Primary CTA: "Add your first [X]"

**Filtered empty** (search/filter returned nothing):
- Icon (search or filter icon)
- "No [X] match your filters"
- Link: "Clear filters"

**Error empty** (data failed to load):
- Error icon
- "Something went wrong loading [X]"
- Button: "Try again"
