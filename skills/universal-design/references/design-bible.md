# Design bible mode

Load this when the user asks for a design bible, design system document, brand guideline, style guide, brand kit, visual reference or token documentation for a product. It produces one self-contained HTML file that is the definitive visual and interaction reference for building the product.

Every rule in SKILL.md applies to the bible itself. The bible is a designed page, not an exception: if it shows slop, every screen built from it will too.

**Core principle: show, never describe.** Every token, state, error and screen is rendered as a real component with real content. A table that says "hover: darker" is a failure; a rendered hover button is the spec.

## 1. Read the brief

Extract these. State every assumption at the top of your reply.

| Signal | Extract | If missing |
|---|---|---|
| Product name | Name, plus a 2 to 3 letter token prefix (`--mm-`) | Invent one from context |
| Surfaces | Which of: consumer mobile app, web app, marketing site, admin or partner portal, dashboard | Infer from the product. Never assume a portal |
| Audience | Who, age range, technical level, usage scene | Infer from product type |
| Market and locale | Country, language, currency, date format, language mixing | Infer from any geographic signal |
| Existing brand | Logo, colors, typefaces already in use | None: derive from the direction |
| Competitors | Named products to stand apart from | Skip |

**Brief quality:**
- *Rich* (name, surfaces, audience, a color or mood signal): generate, assumptions on top.
- *Medium* (name and surface): fill gaps from the product type, list every assumption.
- *Sparse* (a name or a vague line): ask exactly three questions (surfaces, audience, one mood or color signal), then generate. Never more than three.

**Cultural specificity:** when the brief signals a market (Philippines, Vietnam, Thailand, Indonesia and so on), carry it everywhere: names, places, currency (`₱1,250`, `125.000 ₫`), date formats, and real language mixing in copy (Taglish, Vietnamese with English loanwords) where the audience actually talks that way. A market-specific bible beats a generic "global" one.

## 2. Set the direction first

Run SKILL.md section 3 (character, world, moment, signature, plan) before any HTML. The direction decides the palette tint, accent, typefaces and the hero of the bible itself. Never pick colors from personality adjectives alone.

Then run the default check: if the plan matches what you would produce for any similar product, revise it.

## 3. Sections

Number the sections. A reference document is navigated by number, so here the numbering carries information.

**Always included:**

1. **Identity.** Wordmark in the display face (no single accented letter), the mark on light, dark and brand grounds, the signature detail from the direction, voice pillars (3 do, 3 avoid) with real example sentences.
2. **Color.** Light and dark themes side by side. Primitives (the ramp) and semantic aliases listed separately. Each swatch: color block, alias name, value, contrast against its usual ground, usage. The error color shown next to the brand primary with the reason they differ.
3. **Typography.** One or two families. A type scale of 5 to 7 levels, each rendered in real product copy with family, size, weight, line-height and tracking. Copy rules for this product (tone, casing, numbers, language mixing).
4. **Components.** Buttons (primary, secondary, ghost, destructive; sm, md, lg), inputs (text, select, date, textarea), chips and status badges, cards, toasts (success, info, warning, error), dialog, navigation for each surface the product has. Real product content in every one.
5. **States.** The state grid (section 5 below).
6. **Motion.** Tokens, the gate, and the component mapping (section 6 below).
7. **Spacing and layout.** Each spacing token as a proportional bar with its usage, plus at least two anatomy diagrams (a card and one screen) labelled with the tokens that apply where.
8. **Accessibility.** Contrast table, focus ring on at least three component types, touch target audit, screen reader patterns (section 7 below).
9. **Errors and edge states.** Section 8 below.
10. **Responsive.** Breakpoints and a behavior matrix written for this product (section 9 below).
11. **Handoff.** Section 10 below.

**Included only when the product has it:**

- **Mobile screens:** 4 to 6 real screens in device frames (onboarding, home or feed, detail, search, profile), each with real content, status bar and bottom navigation showing its active state.
- **Web app or dashboard screens:** a full-width app shell at real proportions (SKILL.md 4.6), not a shrunken window.
- **Portal or admin:** only when the brief has a second audience (partners, merchants, staff). Its accent differs from the consumer accent and the two never cross.
- **User flows:** 3 key journeys (onboarding, the core task, an admin or partner workflow if one exists), as step nodes with decision gates. Line icons or step numbers in the nodes, never emoji.
- **Tiers or categories:** only when the product actually ranks things (membership levels, deal tiers).
- **Marketing hero:** only when the product has a public site. Built to SKILL.md 4.6 and 4.8.

The bible's own top section is a short, quiet header: product name, one line on what it is, the direction's character words and a section index. No gradient hero, no blurred sticky nav as decoration (a plain sticky index is fine).

## 4. Tokens

Two tiers, from SKILL.md section 5. Primitives are the ramp and accent steps; components use only semantic aliases.

```css
:root {
  /* Primitives: one neutral ramp of one hue, 10 steps, plus accent steps */
  --mm-gray-50: oklch(...); /* ... */ --mm-gray-950: oklch(...);
  --mm-accent-500: oklch(...); --mm-accent-600: oklch(...);

  /* Semantic aliases (shadcn vocabulary) */
  --background: var(--mm-gray-50);
  --foreground: var(--mm-gray-950);
  --card: ...; --muted: ...; --muted-foreground: ...;
  --primary: var(--mm-accent-600); --primary-hover: var(--mm-accent-500);
  --primary-foreground: ...;
  --secondary: ...; --accent: ...; --border: ...; --ring: ...;
  --destructive: ...;          /* the error color, distinct from brand */
  --destructive-text: ...;     /* darker, for inline error text */
  --success: ...; --warning: ...; --info: ...;   /* only those the product shows */
  --outline-image: oklch(0 0 0 / 0.1);

  /* Spacing, base 4 */
  --space-1: 4px; --space-2: 8px; --space-3: 12px; --space-4: 16px;
  --space-5: 20px; --space-6: 24px; --space-8: 32px; --space-10: 40px;
  --space-12: 48px; --space-16: 64px; --space-20: 80px;

  /* Radius: three values plus pill */
  --radius-sm: 6px; --radius-md: 10px; --radius-lg: 16px; --radius-full: 999px;

  /* Shadows: neutral, offset and blur, two or three levels */
  --shadow-sm: 0 1px 2px oklch(0 0 0 / 0.06), 0 1px 1px oklch(0 0 0 / 0.04);
  --shadow-md: 0 4px 12px oklch(0 0 0 / 0.08), 0 1px 3px oklch(0 0 0 / 0.06);
  --shadow-lg: 0 12px 32px oklch(0 0 0 / 0.12), 0 2px 6px oklch(0 0 0 / 0.06);

  /* Motion (values from SKILL.md 4.9) */
  --ease-out: cubic-bezier(0.23, 1, 0.32, 1);
  --ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);
  --ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);
  --dur-press: 140ms; --dur-fast: 180ms; --dur-base: 220ms; --dur-panel: 320ms;

  /* Z-index layers */
  --z-dropdown: 10; --z-sticky: 50; --z-overlay: 150; --z-modal: 200;
  --z-toast: 300; --z-tooltip: 400;
}
[data-theme="dark"] { /* aliases flip, primitives stay */ }
```

Rules:
- Values above are placeholders for the shape. Derive the real ones from the direction.
- No colored brand shadow. No composed `transition: all` tokens. No `--ease-in`, no overshooting spring curve for UI.
- **Error color must read apart from the brand primary at a squint.** Red brand: error goes burnt orange (`#D84315` family). Orange brand: error goes true red (`#C62828`). Blue or green brand: a standard red is fine. Show them side by side.
- Breakpoints are documented as values (480, 768, 1024, 1280), not as custom properties, because `var()` does not work inside `@media`.

## 5. The state grid

The most important section. Render every interactive component in every state as a visible element, side by side with a label above each.

Force states with mirror classes, because `:hover` cannot be shown statically:

```css
.btn:hover, .btn.is-hover { background: var(--primary-hover); }
.btn:focus-visible, .btn.is-focus {
  outline: 2px solid var(--ring); outline-offset: 2px;
}
.btn:active, .btn.is-active { transform: scale(0.97); }
.btn:disabled, .btn.is-disabled {
  background: var(--muted); color: var(--muted-foreground); cursor: not-allowed;
}
.btn.is-loading { color: transparent; position: relative; }
.btn.is-loading::after { /* CSS spinner, centered, in the original text color */ }
```

- **Focus ring:** a solid 2px outline with 2px offset, in a color that reaches 3:1 against both the component and the page. A translucent glow ring at 10 to 30% opacity fails (about 1.2 to 1.6:1). On dark or colored grounds use the light variant.
- **Disabled:** muted fill and muted text that stay readable. No 0.4 opacity, no grayscale filter. Show the reason as visible helper text, and do not use `pointer-events: none` where a tooltip must explain.
- **Loading:** label hidden but width kept, spinner centered, control still announced as busy (`aria-busy="true"`).

Grids required:
1. Each button variant: default, hover, focus, active, disabled, loading
2. Text input: default, focus, filled, error, disabled
3. Select and checkbox or switch: default, focus, checked, disabled
4. Card: default, hover (linked cards only), selected
5. Chip: default, hover, selected, disabled
6. Navigation item for each surface: default, hover, current (`aria-current="page"`)

## 6. Motion

- Each duration token as a proportional bar, each easing as its cubic-bezier with a one-line "use for".
- The frequency gate from SKILL.md 4.9, filled in for this product (which actions are 100+ a day and never animate).
- A mapping table rendered in HTML:

| Motion | Duration | Easing | Component | Trigger |
|---|---|---|---|---|
| Press scale 0.97 | `--dur-press` | `--ease-out` | Buttons, tappable cards | `:active` |
| Fade and rise 8px | `--dur-base` | `--ease-out` | Menus, popovers (from trigger) | Open |
| Fade and scale 0.95 to 1 | `--dur-base` | `--ease-out` | Dialogs (centered) | Open |
| Slide from edge | `--dur-panel` | `--ease-drawer` | Drawers, bottom sheets | Open |
| Slide in from bottom | `--dur-base` | `--ease-out` | Toasts | Appear, exits the same way |
| Shimmer | 1500ms linear | n/a | Skeletons | While loading |
| Spin | 700ms linear | n/a | Spinners | During a request |
| Live dot pulse | 2000ms | ease | Live status only | While genuinely live |

- Rules shown as cards: name the properties (never `transition: all`), transform and opacity only, transitions for anything that can retrigger, hover motion gated to `(hover: hover) and (pointer: fine)`, and the reduced-motion variant (opacity and color kept, movement dropped).
- One live demo: the press scale on a real button and a skeleton shimmer. No scroll-triggered section fades.

## 7. Accessibility

**Contrast table.** For every text and background pair the design actually uses, in light and dark:

| Foreground | Background | Ratio | AA text 4.5 | AA large and UI 3.0 | AAA 7.0 |

Calculate real ratios; never copy example numbers. Relative luminance uses linearized sRGB:
- channel `c = v/255`, linear = `c/12.92` if `c <= 0.04045`, else `((c+0.055)/1.055)^2.4`
- `L = 0.2126 R + 0.7152 G + 0.0722 B`
- ratio = `(L_light + 0.05) / (L_dark + 0.05)`

Flatten any alpha against its real ground before computing. Mark 4.45:1 as a fail for body text; rounding up to "about 4.5" is how bibles ship broken grays. Run the numbers in code when a shell is available.

**Also render:**
- The focus ring on at least three component types, on light and dark.
- A touch target audit: each control's rendered size against 44x44, violations flagged.
- Screen reader patterns as cards: decorative icons `aria-hidden="true"`, icon buttons `aria-label`, `aria-current="page"` on navigation, `aria-live="polite"` on toasts, landmarks (`nav`, `main`, `header`, `footer`), and color never the only signal (every status has an icon or text).

## 8. Errors and edge states

Render each one:
1. **Field validation:** default, error and disabled inputs side by side. Error text under the field, tied with `aria-describedby`, with an icon and the destructive-text color.
2. **Empty states** (one per surface that has lists): what the space is for, plus the first action. Line icon, not emoji.
3. **Loading:** a skeleton that mirrors the real layout, next to the loaded version.
4. **Connection and timeout:** "Can't connect. Check your connection and try again" with Retry; a slow-load card with Retry and Cancel.
5. **Toasts:** error beside success and info. The error toast uses the error color in its icon and a full hairline border, not a side stripe.
6. **Destructive confirmation:** "Delete this campaign?" with the consequence ("Its analytics are deleted too. This can't be undone") and action buttons ("Keep campaign" / "Delete campaign"). Only for irreversible actions; show an undo toast for the reversible ones.
7. **Error copy guide:** 3 to 4 before and after pairs in the product's voice ("Invalid input" becomes "This doesn't look like an email address").

## 9. Responsive

- A breakpoint bar with labelled markers (480, 768, 1024, 1280).
- A behavior matrix written for this product: name the real navigation, the real card types, the real screens. "3-4 up grid" is a placeholder, "Deal cards: 1 column, 2 at 768, 3 at 1024" is a spec.
- When there is an app shell or portal: sidebar to icon rail (56px) at tablet, hidden behind a menu button at mobile; data tables scroll horizontally inside a wrapper, never truncate; KPI cards 1 column, 2x2, then 4 across; charts at least 200px tall on mobile.
- The bible itself works at 390 and 320 with no sideways scroll.

## 10. Handoff

- The full token block as CSS custom properties, light and dark.
- The same tokens as W3C Design Tokens JSON (`$value`, `$type`), grouped by color, dimension, shadow, duration, cubicBezier.
- A Tailwind v4 `@theme` block when the product uses Tailwind.
- Implementation cards: component naming convention, icon spec (one set, `stroke="currentColor"`, stroke 1.5 or 2, 20 or 24 viewBox), font loading (`preconnect`, `display=swap`, self-host for production), z-index layers only, no raw color in components.
- An asset checklist: fonts, icon set, token files, state specs, error palette, contrast results, touch target results.

## 11. Output format

- One HTML file, embedded CSS, no JavaScript needed (a tiny theme toggle is allowed). Google Fonts or self-hosted fonts are the only external dependency.
- Length follows the product. A small product's bible is shorter than a marketplace's. No line target.
- Deliver it as an artifact when the session can publish one, otherwise as a file.

## 12. Before delivering

Run SKILL.md section 6 and section 7 on the bible itself, then this list:

- [ ] Direction written; the template test passes (another product's name would not fit)
- [ ] Every always-included section present; conditional sections only where the product has them
- [ ] Light and dark themes, aliases flipping over one ramp
- [ ] State grids for every interactive component, focus ring at 3:1 or better
- [ ] Disabled readable, loading keeps width and announces busy
- [ ] Contrast ratios computed, not copied; every failure marked as a failure
- [ ] Error color distinct from brand, shown side by side
- [ ] Seven error and edge states rendered
- [ ] Responsive matrix names this product's real elements
- [ ] CSS, DTCG JSON and (if Tailwind) `@theme` exports
- [ ] No lorem ipsum: real names, places, prices and dates for the market
- [ ] No emoji as icons, no gradient hero, no colored shadows, no `transition: all`, no side-stripe toasts
