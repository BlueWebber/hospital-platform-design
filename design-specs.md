# Medical Cave · Design specs

Version 0.2 · 2 Dec 2026 · Companion to `ui-flows.html` · Based on SRS v0.1 (27 Nov 2026) · Visual language taken from `Medical_Cave_-_Home.html`

This file defines the visual language for the Medical Cave platform: colour (light and dark themes), type, spacing, glass surfaces, layout, components and content rules. The look comes from the Medical Cave home page (`Medical_Cave_-_Home.html`) and is extended here to the signed-in app. `ui-flows.html` shows it in use with the same token values. Its frames are compressed to 400 px, so use the sizes below as the real ones. The Light / Dark switch at the top right of that page shows every frame in either theme.

**What changed in v0.2:** the teal / IBM Plex system of v0.1 was replaced with the Medical Cave home-page style. Changes: navy and ice-blue palette, Inter (Latin) with Cairo (Arabic), 800-weight uppercase headings on public pages, pill buttons with the green arrow, the red emergency gradient, and glass panels. Component behaviour, flows, accessibility rules and copy are unchanged.

---

## 1. Design principles

1. **One brand, two jobs.** Public pages use the full home-page look: hero type, glass, gradients and the green arrow. The signed-in app uses the same colours, type and shapes more quietly, because people use it during emergencies and on busy wards.
2. **State is always explicit.** Every request, account, amendment and resource change shows its state as a chip with an icon and a text label, never colour alone.
3. **Privacy is visible.** Anywhere medical data opens, the UI says it is logged and that the patient is notified (FR-REC-05, FR-EMG-06).
4. **Read-only looks read-only.** Patient and emergency views show no edit controls, and carry a lock "Read-only" chip.
5. **Emergency is one click away and visually distinct.** The red emergency gradient is used only for emergency entry points, the emergency shell and destructive confirmations (FR-EMG, NFR-USE-01).
6. **Glass is for layers, not for data.** Translucent glass marks things that float: nav bars, the search form over the hero photo, dialogs, toasts and cards on gradient grounds. Tables, record entries and the emergency summary sit on solid surfaces (§4.4).

---

## 2. Colour

### 2.1 Core palette (from the home page; the same in both themes)

| Token | Hex | Name / use |
| --- | --- | --- |
| `c1` | `#021024` | Midnight: dark-theme page, footer, toast (light theme), text on light fills |
| `c2` | `#052659` | Navy: **light-theme primary fill**, dark-theme raised ground |
| `c3` | `#5483B3` | Steel blue: focus ring, progress fills, active markers |
| `c4` | `#7DA0CA` | Haze blue: dark-theme accent text, flow arrows (dark) |
| `c5` | `#C1E8FF` | Ice: **dark-theme primary fill**, light-theme selected tint |
| `go` | `#8DF0A4` | Mint: the arrow circle on CTAs, "go" chips; text on it is always `c1` |
| `emergency` | `linear-gradient(135deg, #D4202F, #7A0C18)` | Emergency buttons, emergency app bar, destructive confirm; shadow `0 6px 16px rgba(143,23,48,.35)` |

Page ground (as on the home page): `linear-gradient(180deg, bg-2, bg 40%)` with `bg-2` at the top. Light: `#CFE8FA → #E9F4FC`. Dark: `#052659 → #021024`.

### 2.2 Brand roles

The primary **swaps between themes**, as on the home page: navy with white text in light, ice with midnight text in dark.

| Role | CSS var | Light | Dark | Use |
| --- | --- | --- | --- | --- |
| Primary fill | `--p600` | `#052659` | `#C1E8FF` | Primary buttons, selected segment, active nav item, step badges, logo mark |
| Text on primary | `--onP` | `#FFFFFF` | `#021024` | Labels and icons on the primary fill |
| Accent text | `--p700` | `#3F6FA3` | `#8DB4DE` | Links, the accent word in headings, wire labels, active tabs' marker |
| Accent mid | `--p500` | `#5483B3` | `#7DA0CA` | Focus border, selected-card border, stepper done, unread dot |
| Tint strong | `--p100` | `#C1E8FF` | `#1C3A64` | Selection highlight, chip borders on brand tint |
| Tint | `--p50` | `#EAF4FC` | `#12284A` | Selected card / row, "New" entry, brand chip fill |

### 2.3 Neutrals and surfaces

| Role | CSS var | Light | Dark | Use |
| --- | --- | --- | --- | --- |
| Text strong | `--ink900` | `#021024` | `#E8F5FF` | Headings, values |
| Text body | `--ink700` | `#22405F` | `#C9DCEE` | Body copy |
| Text secondary | `--ink500` | `#42607F` | `#A9C4DE` | Labels, meta lines, captions, inactive icons (home page "muted") |
| Text faint | `--ink400` | `#7DA0CA` | `#6F8DB0` | Decorative only, never for text people read |
| Input border | `--lineS` | `#6A8DB5` | `#5E7FA6` | Field, checkbox and radio outlines (3:1) |
| Divider strong | `--line2` | `#C6D5E5` | `#2C4468` | Secondary-button border, frame border |
| Divider | `--line` | `#DCE6F0` | `#213656` | Card borders, table rules, glass edges |
| Surface | `--surface` | `#FFFFFF` | `#10213C` | Screens, solid cards, tables |
| Subtle | `--subtle` | `#F4F9FD` | `#132746` | App top bar, side rail, table header |
| Field | `--field` | `#F1F7FD` | `#061529` | Input fill (home-page inputs are filled, not white) |
| Canvas | `--canvas` | `#E4EEF8` | `#0A1A33` | Disabled input, neutral chip, stock-bar track |
| Glass | `--glass` | `rgba(255,255,255,.75)` | `rgba(193,232,255,.09)` | Glass cards and bars (§4.4) |
| Glass strong | `--glassStrong` | `rgba(255,255,255,.82)` | `rgba(16,33,60,.80)` | Frosted floating layers: dialogs, theme switch |
| Glass highlight | `--glassHi` | `inset 0 1px 0 rgba(255,255,255,.7)` | `inset 0 1px 0 rgba(193,232,255,.08)` | 1 px light top edge on every glass surface |
| Tile gradient | `--tile1 → --tile2` | `#FFFFFF → #BFE2FA` | `#0B2A5C → #052659` | Radial "stage" behind product images and icons, patient strip, neutral empty-state ring |

### 2.4 Semantic

Each semantic colour has a **text**, **tint** and **border** value; chips and banners use all three. Long banner copy uses the darker **ink** value.

| Meaning | Light text / tint / border / ink | Dark text / tint / border / ink | Used for |
| --- | --- | --- | --- |
| Success | `#17733F` / `#E2F9E8` / `#8DF0A4` / `#0F4F2A` | `#8DF0A4` / `#0D2E22` / `#1F5A3A` / `#CBF5D7` | Approved, Active, saved toasts. Tuned to the home page's mint |
| Warning | `#8A5300` / `#FCF1DC` / `#EBC27A` / `#5E3A00` | `#F2BC5C` / `#33260E` / `#6E521C` / `#F8DFB2` | Pending (any), "change pending", approval-needed notices |
| Danger | `#C21F2E` / `#FDECEE` / `#F4B7BE` / `#7E1420` | `#FF8E9A` / `#3A1420` / `#7A2836` / `#FFD2D8` | Rejected, errors, allergies |
| Info | `#0B6696` / `#E2F3FC` / `#A6D6F0` / `#0B4466` | `#7CC8F2` / `#0B2A44` / `#1E557A` / `#CDEBFB` | Sent, record-viewed notifications, neutral notices |

Info is a **sky blue**, kept clearly brighter and more cyan than the navy brand so "Sent" never reads as a brand chip.

Danger *fills* (count badge, solid danger) are `#C21F2E` with white text in both themes; emergency surfaces use the `emergency` gradient (§2.1).

### 2.5 Resource-type colours

Resources are identified by colour **and** icon.

| Type | Light text / tint | Dark text / tint | Icon |
| --- | --- | --- | --- |
| Blood | `#B4162E` (crimson) / `#FCE8EB` | `#FF8DA0` / `#3A1322` | droplet |
| ICU bed | `#0B7480` (teal) / `#DFF3F4` | `#5FD3DC` / `#0B3036` | bed |
| Incubator / NICU | `#7A3FA8` (violet) / `#F2E9F8` | `#CFA2F2` / `#2B1A3C` | baby |

ICU moved from indigo (v0.1) to **teal**: indigo sat too close to the new navy brand. Blood is crimson on a pink tint and always carries the droplet icon, so it never reads as an error banner.

### 2.6 Status → colour mapping

| Object | State | Chip |
| --- | --- | --- |
| Request | Sent | Info |
| Request | Approved by requesting hospital | Brand tint (`--p50` fill, `--p100` border, `--p700` text) |
| Request | Approved | Success + check icon |
| Request | Rejected | Danger + x icon, with "hold released" in detail views |
| Account (employee / hospital) | Pending, Pending hospital, Pending admin | Warning + clock icon |
| Account | Active | Success |
| Account | Rejected | Danger |
| Amendment | Pending / Approved / Rejected | Warning / Success / Danger |
| Resource change | Pending | Warning, label "Change pending" |
| Resource | Quantity 0 | Neutral, label "Not in search" (row text in `ink-500`) |
| Record | Read-only | Neutral + lock icon |
| Marketing label ("About us", "New") | – | `go` chip: solid mint, `c1` text (home page only) |

### 2.7 Contrast (WCAG 2.2 AA, measured)

All 72 pairs were measured with a script against the token values in `ui-flows.html`. All pass: 4.5:1 for text, 3:1 for UI component borders.

| Pair | Light | Dark |
| --- | --- | --- |
| Text strong / body / secondary on surface | 19.1 / 10.7 / 6.5 | 14.5 / 11.5 / 8.9 |
| Secondary text on subtle / field / canvas | 6.2 / 6.1 / 5.6 | 8.3 / 10.2 / 9.6 |
| Secondary text on page ground (`bg` / `bg-2`) | 5.9 / 5.2 | 10.6 / 8.2 |
| Text on primary fill | 14.7 (white on navy) | 14.8 (midnight on ice) |
| Accent text on surface / on tint / on page | 5.2 / 4.7 / 4.7 | 7.5 / 6.8 / 8.8 |
| Semantic text on its tint (success / warning / danger / info) | 5.3 / 5.7 / 5.2 / 5.5 | 10.6 / 8.5 / 7.4 / 8.0 |
| Banner ink on its tint (success / warning / danger / info) | 8.7 / 9.0 / 9.2 / 9.1 | 12.3 / 11.4 / 11.9 / 11.8 |
| Resource text on its tint (blood / ICU / incubator) | 5.8 / 4.8 / 5.7 | 7.4 / 7.9 / 7.7 |
| Midnight on mint (`go`) | 13.7 | 13.7 |
| White on emergency gradient (light end / dark end) | 5.2 / 11.1 | same |
| Toast text | 19.1 | 12.6 |
| Input border on surface / on field (3:1) | 3.5 / 3.2 | 3.9 / 4.4 |
| Flow arrow on page ground (3:1) | 4.7 | 7.0 |

Text on glass is checked against the glass colour composited over the ground it sits on. Over a photograph (home-page hero) the hero shade gradient (`--bg` at 96 % → 10 %) guarantees the text side stays above 4.5:1.

---

## 3. Typography

**Families**
- **Latin: Inter** (weights 400–800), loaded from its official host `https://rsms.me/inter/inter.css`. That build keeps all OpenType features; the Google Fonts build drops `zero`, `cv05` and `cv08`, which the identifier style needs.
- **Arabic: Cairo** (400, 600, 700, 800) from Google Fonts. In RTL (`[dir=rtl]`) the stack becomes `Cairo, Inter, system-ui`, as on the home page.
- Fallback: `system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif`.
- **IBM Plex Mono** is used **only in the reference board** (`ui-flows.html`) for routes and requirement tags. It is not part of the product.

**Identifiers and doses.** In clinical software a misread character is a safety issue, and Inter's default `I l 1` and `0 O` are close. Every identifier (national ID, licence, syndicate and tax numbers, request IDs, doses in tables) uses:
`font-feature-settings: "tnum", "zero", "cv05", "cv08"; letter-spacing: .02em`. That gives tabular figures, a slashed zero, `l` with a tail and `I` with serifs (checked in a render). All numbers use `tabular-nums`. `font-synthesis: none`. A number never breaks from its unit: `850&nbsp;mg`, `2&nbsp;units`.

**Scale** (real sizes; the home page uses a 14 → 15 → 16 px root at 541 px and 1400 px, and these are the desktop values)

| Token | Size / line height | Weight · tracking · case | Use |
| --- | --- | --- | --- |
| `hero` | 48–56 / 1.1 | 800 · −2 % · UPPERCASE | Home hero, board title. Accent word in `--p700` (`<em>`) |
| `section` | 28–35 / 1.2 | 800 · −1 % · UPPERCASE | Public section heads ("Available resources"), board flow titles |
| `h1` | 24 / 32 | 800 · −1 % · sentence case | App page titles ("My health record") |
| `h2` | 20 / 28 | 700 | Dialog titles, card-group titles |
| `h3` | 16 / 24 | 700 (800 for the patient name) | Card titles, list-item titles |
| `stat` | 32 / 1.1 | 800 · tabular | Blood type tile, availability counts, home-page stats |
| `body-lg` | 16 / 26 | 400 | Lead paragraphs, emergency summary lists, empty-state copy |
| `body` | 14 / 22 | 400 | Default text, inputs, table cells |
| `small` | 13 / 20 | 400 | Meta lines (author · hospital · date), hints |
| `label` | 12.5 / 16 | 600 · `ink-500` · sentence case | Field labels, table headers, tile labels |
| `button` | 14 / 20 | 700 | Buttons, nav links (600 for secondary nav) |
| `caption` | 12 / 16 | 700 | Chips, badges, timestamps |
| `id` | 14 / 22 | 400 · +2 % · identifier features | Identifiers (see above) |

**Rules**
- Weights: 400 for reading text, 600 for labels and links, 700 for buttons, chips and titles, 800 for headings, logo and stats.
- **Uppercase only in Latin `hero` and `section`.** Never in Arabic (`[dir=rtl]` turns it off, as the home page does), and never for labels, buttons or app titles.
- Never below 12 px, and 12 px only for chips, badges and timestamps. Line length at most about 70 characters. Curly quotes in copy.

---

## 4. Spacing, radius, elevation, glass

### 4.1 Spacing
4 px base: `space-1…10` = 4, 8, 12, 16, 20, 24, 32, 40, 48, 64.
- Inside components: 8–12. Between form fields: 16. Between cards: 16–24. Between public sections: 52–72 (home page). Between app sections: 32.
- Page padding: 32 desktop, 24 tablet, 20 mobile. Public content width 1200 (1320 at ≥ 1400 px).

### 4.2 Radius (rounder than v0.1, as on the home page)

| Token | Real value | In compressed frames | Use |
| --- | --- | --- | --- |
| `radius-sm` | 6 | 6 | Code / requirement tags |
| `radius-md` | 14 | 10 | Inputs, selects, banners, amendment diff blocks |
| `radius-lg` | 16 | 14 | List items, tiles, toasts, option cards, patient strip |
| `radius-xl` | 22 | 18–22 | Cards, panels, glass search form, dialogs, screen frames |
| `radius-2xl` | 30–34 | 30 | Hero panel, board header |
| `radius-full` | 999 | 999 | Buttons, chips, badges, segmented control, nav bar on public pages, avatars, nav items |

### 4.3 Elevation

| Token | Light | Dark | Use |
| --- | --- | --- | --- |
| `shadow-1` | `0 1px 2px rgba(2,16,36,.06), 0 1px 3px rgba(2,16,36,.08)` | `0 1px 2px rgba(0,0,0,.4)` | Pills on the board, small raised items |
| `shadow-2` | `0 10px 30px rgba(2,16,36,.10)` | `0 10px 30px rgba(0,0,0,.40)` | Toasts, dropdowns, theme switch, header panel |
| `shadow-3` | `0 30px 80px rgba(2,16,36,.18)` | `0 30px 80px rgba(0,0,0,.55)` | Dialogs, the services showcase frame |
| Card hover | `0 14px 30px rgba(2,16,36,.14)` | same | Linked cards on public pages |
| Emergency | `0 6px 16px rgba(143,23,48,.35)` | same | Emergency gradient buttons |
| Scrim | `rgba(2,16,36,.45)` | `rgba(0,0,0,.60)` | Behind dialogs |

### 4.4 Glass

Glass = a translucent fill (`--glass` or `--glassStrong`), a 1 px `--line` border, and the `--glassHi` top highlight. **Backdrop blur is added only where content actually passes behind the layer.** Each blurred element costs a GPU layer, and blur over a flat gradient looks the same as no blur.

| Where | Fill | Blur | Why |
| --- | --- | --- | --- |
| Public top nav (sticky) | `--glass` | 14 px | Content scrolls under it |
| Hero search form (over the photograph) | `--glass` | 14 px | Sits on a photo |
| Hero badge ("24/7 Emergency access") | `--glass` | 14 px | Sits on a photo |
| Dialogs | `--glassStrong` | 16 px + `saturate(1.2)` | Over the dimmed page |
| Toasts | toast colour at 88 % | 12 px | Over content |
| Theme / language switch | `--glassStrong` | 14 px | Floats over everything |
| Cards on public pages (resource cards, role cards, option cards, stats) | `--glass` | none | Ground is a gradient: translucency alone gives the effect |
| Board header, terminal pills, connector labels, flow counts | `--glass` / `--glassStrong` | none (switch only) | Same reason |

**Never glass:** tables, medical entry rows, forms inside the app, the emergency summary, anything a clinician reads under time pressure. They use solid `--surface`. Keep blur ≤ 16 px (Safari performance) and never stack two blurred layers.

**Grounds behind glass:** public screens put a light-blue glow behind content: `radial-gradient(130% 70% at 50% 0, var(--tile2), transparent 72%)` over `--surface`. Emergency screens use a red corner glow: `radial-gradient(120% 60% at 0 0, rgba(212,32,47,.10), transparent 62%)`, from the home page's emergency box. App screens stay plain.

---

## 5. Layout

**Breakpoints** (from the home page): `≤ 540` phone · `541–860` tablet · `≥ 861` desktop · `≥ 1400` wide (root 16 px, content 1320). App-specific: the side nav collapses at 1024.

**Public shell** (signed out; the home page's nav)
- Sticky **glass bar**, full width, bottom border `--line`, 10 px vertical padding.
- Left: **logo**: 34 px circle in `--p600` with a white (dark theme: midnight) cross, wordmark "Medical Cave" 800.
- Centre: links (About · Services · Resources · Contact), 15 px / 600 `ink-500`, hover `ink-900`.
- Right: **Emergency** (emergency-gradient pill with siren icon), **language toggle** (outline pill "عربي" / "EN"), **Login** (outline pill), **Register** (primary pill + green arrow). Below 540 px the Login and Emergency buttons move into the page (the hero keeps Emergency).
- In the compressed frames the bar shows: logo · Resources · Emergency · Sign in →.

**App shell** (signed in)
- **Top bar** 64 px, `--subtle` with a bottom border (becomes glass when content scrolls under it). Left: logo. Right: hospital chip (outline pill with building icon, staff only), bell with danger count badge, avatar (gradient `c5 → c4` circle with `c2` initials) opening the menu (name, role, theme, language, sign out).
- **Side navigation**: 240 px with icon + label at ≥ 1280; a 64 px icon rail below that (labels as tooltips, as drawn in the frames); a drawer below 860. Active item: **filled `--p600` pill** (circle on the rail) with `--onP` icon and label, like the selected service in the home page's picker.
- **Content**: max 1200, 12 columns, 24 px gutters. Forms max 560. List + detail screens (Approvals, Patients' Needs, Incoming Requests) are two columns at ≥ 1024 (list 360, detail fluid).

**Navigation by role** (only pages a role can use are shown)

| Role | Nav items (in order) | Landing page |
| --- | --- | --- |
| Patient | My Record · Pending Amendments · Resources · My Requests · Notifications | My Record |
| Doctor, Nurse | Patient Lookup · Resources · My Requests · Notifications | Patient Lookup |
| Resource Coordinator | My Resources · Patients' Needs · Incoming Requests · Resources · My Requests · Notifications | My Resources |
| Hospital Account | Approvals · Hospital info · Notifications | Approvals |
| Admin | Approvals · Notifications | Approvals |

**Emergency shell**: top bar in the **emergency gradient**, logo with a white mark and red cross, and a persistent glass-on-red tag "Emergency · read-only · logged". No navigation. Single column, max 560 px, red corner glow on the ground. "End emergency access" is always visible on record screens.

---

## 6. Components

Sizes are real (desktop). On touch devices every interactive target is at least 44 × 44 px.

### Buttons (pill, 700, as on the home page)

| Variant | Style | Use |
| --- | --- | --- |
| Primary | `--p600` fill, `--onP` text | One per view: the main action |
| Primary + arrow | Primary, plus a 26 px `go` circle at the trailing end holding a 12 px arrow-up-right in `c1`; padding 8 / 8 / 8 / 16 (mirrored in RTL, arrow flipped) | **Navigational CTAs on public pages**: Register, Find a resource, Search resources, Sign in, Create account, Continue. Not used inside the app |
| Secondary | Transparent, 1 px `--line2` border, `--ink900` text | Cancel, alternatives, Login |
| Ghost | Text only, `--p700` | Inline row actions ("Amend") |
| Emergency / destructive | `emergency` gradient, white text, emergency shadow, optional siren icon | Emergency entry, emergency "Continue", Delete confirm |
| Danger outline | Transparent, `--errB` border, `--err` text | Reject |

Heights: 32 (sm), 40 (md), 48 (lg, mobile primary). Padding 16 horizontal; label 14 / 700; 16 px icon with 8 px gap. Order in a row: secondary / reject on the left, primary on the right. Disabled: 40 % opacity, no pointer. Press: `scale(.97)`, 160 ms `--ease-out`. Hover (fine pointers only): fill lightens or darkens slightly (150 ms `ease`); the arrow circle may nudge 2 px towards its arrow. A button that starts a server action shows an inline spinner and keeps its width, so it can't be double-submitted.

### Form fields (filled, as on the home page)
- Label above: `label` (12.5 / 600, `ink-500`); required marker `*` in danger.
- Input: 44 px tall, `--field` fill, 1 px `--lineS` border, radius 14, 14 px horizontal padding, `body` text. **The border stays at 3:1** even though the home page uses a fainter one. See §9.
- Focus: border `--p500` + 3 px ring `--focus` (`rgba(84,131,179,.25)` / dark `rgba(193,232,255,.22)`).
- Error: border danger + 3 px ring `--errRing`; message below in 12 px danger with an alert icon. Validation runs on blur and on submit (FR-REG-05, FR-MED-03).
- Hint: 12 px `ink-500` below.
- Identifier inputs use the `id` style (§3) and `inputmode="numeric"` where numeric.
- Select: same box with a chevron; on public pages it may sit inside the glass search form.
- File upload: dashed 1.5 px `--lineS` drop zone on `--field`; shows filename, size and a success check. Image or PDF (IR-04).
- Quantity stepper: **pill** group − / value / +, 44 px tall, tabular value.

### Selection controls
- **Segmented control (pill)**: `--field` track, 1 px `--line` border, 3 px padding; the selected segment is a **filled `--p600` pill** with `--onP` text, like the service picker on the home page. Used for account type, resource type and entry category.
- **Option cards** (account type): radius 16, 1 px `--line2` border; the icon tile is a 30–40 px rounded square with the `c5 → c4` gradient and `c2` icon (as the home page's role cards). Selected: `--p500` border + 1 px ring, `--p50` tint, icon tile filled `--p600`. On public pages unselected cards are glass.
- Checkbox 16 px, radius 5, `--p600` when checked with an `--onP` tick. Radio 16 px with a `--p600` dot (danger dot for the emergency "Yes"). Toggle 32 × 18, `--p600` track with an `--onP` knob when on.

### Chips and badges
- **Status chip**: height 24, radius full, `caption` (12 / 700), 1 px border; colours from §2.4 / §2.6; always with an icon for Pending (clock), Approved (check), Rejected (x) and Read-only (lock).
- **Resource badge**: height 24, **pill**, resource icon + label (`O− × 2`, `ICU × 1`), colours from §2.5.
- **Go chip** (public only): solid mint with midnight text, for section labels like "About us".

### Banners and toasts
- **Banner**: radius 14, 1 px border, tint fill, 16 px icon, optional bold first line; ink text for the body. The danger banner adds the red corner glow. Variants: info, warning, danger, success, neutral.
  - *Audit notice* (neutral, shield icon) on Patient Lookup and at the top of the record ("View logged · patient notified · time").
  - *Approval notice* (warning, clock icon) on any action that won't apply until someone approves it.
- **Toast**: frosted (`--toastBg` at 88 % + 12 px blur), white text, mint success icon, radius 16, `shadow-2`; top-right on desktop, bottom on mobile; auto-dismiss after 5 s (paused on hover and while the tab is hidden), swipe or × to dismiss. Not for errors that need action.

### Cards, lists, tables
- **Card**: `--surface` (glass on public pages), 1 px `--line`, radius 22 for panels and 16 for list items, 16–24 px padding. Selected: `--p500` border + 1 px ring. Linked cards on public pages lift on hover (§8).
- **Resource card (public)**: image stage (radial tile gradient, radius 16) with a 3D product image, the arrow circle top-right, title `h3` and one line of `ink-500`.
- **Table**: header row `--subtle` with rounded ends (radius 14), `label` text; cells 12 px vertical padding; 1 px `--line` rules; numbers right-aligned, tabular; row hover `--subtle`; just-changed row `--p50`; row actions on hover / focus. Solid surface, never glass.
- **Medical entry row**: title (value) in `body` 700 `ink-900`; meta line in `small` `ink-500`: author · hospital · date · version. A new entry gets a 3 px `--p500` left bar and `--p50` tint for the session.
- **Notification item**: 32 px round icon in the semantic tint, 700 title, one or two lines of detail, right-aligned timestamp, 8 px `--p500` unread dot. Emergency-access notifications are always danger-styled.

### Patient strip
Header on every record view, on the **tile gradient** (`tile1 → tile2`, 120°), radius 16: avatar (gradient circle with initials), full name (800), national ID in the `id` style, age and sex, blood-type badge on the right. On staff and emergency views, allergy chips (danger) and chronic-condition chips (warning) sit directly below.

### Emergency summary
Four tiles in this order: **Blood type** (`stat` size, crimson on blood tint), **Allergies** (danger chips), **Chronic diseases**, **Current medications** (`body-lg` lists). Solid surfaces only. Shows the access-log time and "patient notified", then one secondary button "View full record (read-only)".

### Amendment diff
Two stacked blocks (radius 14): "Current · vN" (danger tint, value struck through) above "Proposed" (success tint, value 700). Below them: the doctor's reason and an info banner explaining versioning. Approve (primary) and Reject (danger outline).

### Version history
Vertical timeline; the newest version first with a filled `--p500` node; each item shows version, value, author, hospital, date and (for amendments) "approved by you / by patient" with the time.

### Request progress
Horizontal 4-step tracker: **Sent → Requesting hospital → Providing hospital → Approved**. Completed steps filled `--p500`; the current step has a `--focus` ring; Approved is filled success; on rejection the rejecting step turns danger and the remaining steps are hidden. Coordinator-created requests show three steps. The detail view adds a timestamped timeline.

### Stock bar
8 px pill bar on Incoming Requests: `--p600` = available, warning border colour = held, `--canvas` = rest. Segments drawn with `transform: scaleX()` from the left edge. Legend: "N available · N held by this request".

### Dialogs
Width 480 (sm 400, lg 640), radius 22, 24 px padding, **frosted glass** (`--glassStrong`, 16 px blur) with `shadow-3` over the scrim. Title `h2`, actions right-aligned, pill buttons. Destructive dialogs centre an icon in a danger-tint circle and use the emergency-gradient button. Esc and the scrim close non-destructive dialogs only. Focus moves to the first field, or to **Cancel** in a destructive dialog, so Enter never confirms a deletion by accident. Focus returns to the trigger on close. Motion: centred, scale .96 → 1 with fade, 220 ms in / 160 ms out.

### Theme switch (and language toggle)
- Segmented pill: **Light** (sun) and **Dark** (moon), frosted glass (`--glassStrong`, 14 px blur), 1 px `--line`, `shadow-2` + glass highlight, 4 px padding, 30 px buttons, 12 / 700 labels.
- The selected half is a **`--p600` thumb** with `--onP` text (navy / white in light, ice / midnight in dark), sliding with `translateX` (240 ms `--ease-in-out`). Press `scale(.97)`; hover colour on fine pointers only.
- Markup: `role="group"` + `aria-label="Colour theme"`; each option is a `<button>` with `aria-pressed`.
- Behaviour: the first visit follows `prefers-color-scheme` and keeps following OS changes until the user picks a theme. An explicit choice is saved and applied before first paint (no flash). Clicking the active option does nothing. Switching runs inside a View Transition (one 200 ms page crossfade, with the switch excluded so its thumb slides live). `<meta name="theme-color">` follows `--bg`. Instant under reduced motion.
- In the product it sits in the avatar menu and on the public bar next to the language toggle (outline pill, "عربي" / "EN", which flips `dir` and the font stack).

### Empty and error states
Centred: 56 px circle in a semantic tint (neutral states use the tile gradient), `h3` title, one or two lines of `ink-500`, then one or two pill actions. Used for "Patient not found", "No access to medical records", "Your account is active" and "Waiting for approval".

---

## 7. Iconography

Lucide-style outline icons: 24 px grid, 2 px stroke, round caps and joins, `currentColor`. Shown at 16 px inline, 20 px in navigation, 28 px in empty states. On public pages, resources are shown as **3D product images** on the tile gradient (blood drop, incubator, ICU bed: assets embedded in the home page); inside the app, the outline icons below are used.

| Concept | Icon |
| --- | --- |
| My Record | file-text |
| Pending Amendments / Amend | pencil |
| Patient Lookup | id-card |
| Resources (search) | search |
| My Requests | clipboard-list |
| My Resources | package |
| Patients' Needs | heart-pulse |
| Incoming Requests | inbox |
| Approvals (hospital) | user-check |
| Approvals (admin) | shield-check |
| Notifications | bell |
| Blood / ICU bed / Incubator | droplet / bed / baby |
| Logged / audited | shield, eye |
| Read-only | lock |
| Pending | clock |
| Version history | history |
| CTA arrow (inside the mint circle) | arrow-up-right |
| Emergency | siren (from the home page) |
| Logo mark | plus (cross), 3 px stroke |

---

## 8. Motion

The app is a clinical work tool: motion is **crisp, quick and only there for feedback or to show a change**. Public pages may use the home page's richer motion (hero ECG line, service showcase), but never in the app.

**1. Whether it animates at all**

| How often it's seen | Rule | Examples |
| --- | --- | --- |
| Constantly / keyboard-driven | **No animation** | Patient lookup results, record tabs, table sort and filter, search updates, Enter-to-submit, focus moves |
| Tens of times a day | Colour only, ≤ 150 ms | Hover, row highlight, nav active state |
| Occasionally | Standard enter / exit | Dialogs, dropdowns, avatar menu, toasts, theme change |
| Rarely | Slightly richer (still < 400 ms) | Account activated, request approved (stepper fill) |
| Public pages | Home-page motion allowed | Linked cards lift on hover, hero ECG line, service picker |

**Never animate the emergency path.** The emergency summary and record render instantly, with no entrance animation or skeleton shimmer (NFR-USE-01).

**2. Easing tokens**

| Token | Value | Use |
| --- | --- | --- |
| `--ease-out` | `cubic-bezier(.23, 1, .32, 1)` | Entering / exiting, press feedback, card lift |
| `--ease-in-out` | `cubic-bezier(.77, 0, .175, 1)` | Movement on screen (switch thumb, stepper fill) |
| `ease` | CSS keyword | Pure colour or opacity changes (hover, theme crossfade) |
| `linear` | CSS keyword | Progress bars, spinners, the hero ECG line |

Never `ease-in` for UI.

**3. Durations**

| Element | Enter | Exit |
| --- | --- | --- |
| Button / link press | 160 ms | 160 ms |
| Hover colour | 150 ms | 150 ms |
| Linked-card lift (public) | 200 ms | 200 ms |
| Tooltip (icon rail) | 150 ms after a 400 ms delay; **instant** for the next one while one is open | 100 ms |
| Dropdown, select, avatar menu | 180 ms | 140 ms |
| Dialog | 220 ms | 160 ms |
| Toast | 300 ms | 200 ms |
| Theme change (page crossfade) | 200 ms | – |
| Stepper / progress fill | 300 ms | – |

**4. How things move**
- **Press:** every button, pill, chip-button and clickable card: `scale(.97)` on `:active`, `transition: transform 160ms var(--ease-out)`.
- **Hover only on real pointers:** wrap hover styles in `@media (hover: hover) and (pointer: fine)`.
- **Linked cards (public):** lift with `translateY(-2px)` and the card-hover shadow. The home page currently uses −4 px; −2 px reads as calmer and is the spec value.
- **Popovers** grow from their trigger (scale .96 → 1 + fade); **dialogs** stay centred. Never from `scale(0)`.
- **Toasts** enter and leave from the same edge with percentage `translateY`, as CSS transitions (interruptible).
- **Status changes while viewing:** chip crossfade 150 ms; stepper fills with `scaleX` (300 ms `--ease-in-out`); changed row tint fades over 1.5 s. Animate only `transform` and `opacity`.
- **Theme change:** one View Transitions crossfade, not per-element colour transitions.
- Never `transition: all`. No staggered lists in work views.

**5. Reduced motion:** remove all movement (scale, translate, lift, thumb slide, the ECG line, smooth scroll); keep colour and opacity fades ≤ 150 ms; the theme swap becomes instant.

---

## 9. Accessibility

- WCAG 2.2 AA in both themes (contrast in §2.7).
- Never colour alone: chips have icons and text; error fields have a message and an icon; resources have icons.
- Visible focus on every interactive element: 2 px `--p500` outline, 2 px offset (white on the emergency gradient).
- **Input borders keep 3:1** (`--lineS`). The home page's inputs use a faint `rgba(5,38,89,.12)` border on a filled field, which fails WCAG 1.4.11. Recommend updating the home page to this spec's field style.
- Text on glass over photographs relies on the hero shade gradient; never put body text on glass over an unshaded photo.
- Minimum target size 24 × 24 desktop, 44 × 44 touch (the home page's 26 px arrow sits inside a 40+ px button, so the button is the target).
- Form errors: `aria-invalid`, message linked by `aria-describedby`; on submit, focus the first invalid field and announce a summary.
- Toasts and status changes use `role="status"`; blocking errors `role="alert"`.
- Identifiers are grouped for screen readers (`aria-label` with spaced digits).
- **Arabic / RTL** is a first-class locale (the home page already ships an Arabic toggle): logical properties (`inset-inline-*`, `margin-inline-*`), Cairo font, no uppercase, arrow icons mirrored with `scaleX(-1)`, button padding mirrored.

---

## 10. Content and voice

- Plain, short and calm. Address users as "you". Sentence case in the app; uppercase only for public `hero` / `section` headings.
- The product name is **Medical Cave** (from the home page). The SRS still says "[Platform Name]" (A-16).
- Use the exact system messages from the SRS:

| Situation | Message |
| --- | --- |
| Employee picks an unregistered or inactive hospital | Hospital not registered |
| National ID not found | Patient not found |
| Non-clinical role opens a record | No access to medical records |
| Non-doctor tries to amend | Access denied |
| Patient rejects an amendment (doctor's view) | Update rejected |
| Requested quantity above available | Resource unavailable |

- Every action that waits for someone else says who and what happens next ("Goes to the Hospital Account for approval. Search keeps showing 5 until then.").
- Every place medical data opens says it is logged and the patient is notified.
- Dates: `2 Dec 2026, 10:51` (24-hour). Relative times only within today.
- Quantities: "6 available", "2 units held", "O− × 2".
- Arabic copy follows the home page's Egyptian-colloquial register for public pages. Clinical system messages need a reviewed Modern Standard Arabic version (open item).

---

## 11. Open design questions (from SRS Appendix A)

These affect screens; frames mark them with the `A-n` tag in `ui-flows.html`.

| ID | Design impact |
| --- | --- |
| A-1 | Emergency access: identity verification step, and whether the full record is shown or only the summary |
| A-3 | Amendment approval for patients who can't decide; timeouts; proxy approver UI |
| A-4 / A-5 | Newborn without a national ID; guardian access; how staff-created patients receive login details |
| A-7 / A-8 | Soft "unavailable" resource state; cancelling requests; hold expiry; delete-without-approval |
| A-9 | Request lifecycle after approval (in transit, delivered, completed) and the transfer screens |
| A-10 | Hospital info and user management screens |
| A-11 / A-12 | Blood compatibility matching in search; who is eligible to request |
| A-13 / A-14 | Email and SMS notification templates; an audit-log viewer and who can see it |
| A-16 | Platform name and logo: **"Medical Cave" with the circle-cross mark is used, following the home page**; confirm and update the SRS |
