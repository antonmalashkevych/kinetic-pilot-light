# Kinetic - light theme, chat-first layout - developer handoff

## 1. What this is

The complete list of user-visible changes from the original Kinetic prototype (baseline) to the handoff prototype, including every request from the review.

- New prototype (visual source of truth): https://antonmalashkevych.github.io/kinetic-pilot-light/handoff/
- New file: `kinetic-pilot-light/handoff/index.html` (repo `antonmalashkevych/kinetic-pilot-light`)
- Baseline: `antonmalashkevych/Kinetic_UX_Flow-CHOC-`, commit `33fa04e` (dark theme, chat docked left, "Ask Ana" naming)
- Screenshots: `handoff/docs/` (before = baseline, after = new), table at the end
- Deep link: `handoff/index.html#prompt-guide` opens the Prompt guide directly

How to read it: colours, gradient, fonts, control height and radii are exact design decisions. Layout is intent and behaviour - build it fluid and responsive; any prototype size mentioned is a reference only. If this doc and the prototype disagree, ask Anton.

## 2. Summary

| Area | Before | After |
|---|---|---|
| Theme | Dark only | Light (purple) by default. Dark reachable in Settings, not updated yet |
| Chat placement | Panel on the left, closed by default | Home: chat is the centred main column. Module pages: chat in a right panel, open by default. Conversations: no panel |
| Chat controls | New chat, Conversations, Pinned, Recent in the sidebar | New chat and History in the chat header (panel header or Home thread bar). Pinned and Recent live in History and on empty Home |
| Sidebar | Logo, New chat, Search, Conversations, Workspace, Pinned, Recent, foot tools | Logo (Home link), Home, Workspace (Prompt guide, Analytical library, Cerebrum, Agents), Recent searches, foot (user, Help, Settings). Collapses to an icon rail |
| Header | Ask Ana + breadcrumb | Breadcrumb, global search centred on the chat column, Ask Kinetic on module pages |
| Search, Settings | Sidebar Search page; Settings a mocked toast | Search in every header with results page; Settings menu with Theme |
| Prompt guide | Mocked link on Home | New module page: grouped sections, For you band, Cards / Table, word-based search, preview drawer, multi-select, Use inserts into the chat |
| Cards and actions | Each surface its own action model. Agents cards: 4 small text links, Delete first, no primary | One card standard everywhere: one labelled primary, up to 2 icon buttons, the rest in "...", Delete last with confirm and Undo |
| Tooltips | Some icons with a native title, some with no name at all | Every icon-only control has a tooltip on hover and keyboard focus. Disabled controls say why |
| Icons | Not checked against a pack | Approved Lucide pack only, plus 7 Lucide additions pending in the design library |
| Branding | Client logo in 3 places, client name in many | Client logo and name top left only. Quiet VisiQuate logo on empty Home only |
| Naming | "Ask Ana", "Ana" | "Ask Kinetic", "Kinetic". No Ana anywhere |
| Primary colour | Orange gradient, black label | Flat deep purple, white label |
| Brand palette | Orange only | 2027 brand palette: purple, navy, orange, magenta, violet, light blue, lavender, warm background |
| Brand gradient | None (one orange button gradient) | Orange to magenta to violet, used as a thin accent line |
| Fonts | Inter, Chakra Petch, JetBrains Mono | IBM Plex Sans, IBM Plex Mono. Mono only for numbers, codes and [field] chips. No italic |
| System | Mixed control heights, 8-10px radii, native selects | One 32px control height, radius scale, custom select |
| Stages | Cerebrum and fleet map always dark and glowing | Follow the theme, flat light |
| Prototype bar | Dark bar on top | Removed, the app starts at the top of the viewport |

## 3. Requests

| Request | How it is addressed | Details |
|---|---|---|
| Chat on the right, modules on the left | Module pages show content in the centre and chat in a right panel. Sidebar holds only modules. Home is the chat itself, centred | 4, 5 |
| One client logo and name, top left only | Logo and client name only in the sidebar brand block | 7 |
| Purple light theme, brand orange kept for signals | Primary is purple. Orange survives only in the brand gradient, the Outputs hue on agent maps and as a fill (category colour, [field] outline) | 8, open question in 13 |
| Gradients | One brand gradient, used for the header line and selection indicators | 8.3 |
| Dark mode to match light | Not in this handoff, follows separately | 12 |
| Redesigned Prompt guide in the Kinetic UI | New module page, first under Workspace, chat panel on the right | 9.1 |
| Maximum use of the 2027 brand palette | Brand colours on badges, category colours, the For you band, [field] chips and the gradient | 8.6 |
| Consistent cards across the product | One card standard, applied to Agents, Prompt guide, For you, answer card footer and tables | 8.7 |
| Tooltips on every icon | Hover and focus tooltip with a matching accessible name, disabled controls explain why | 8.8 |
| Approved icons only | Lucide pack only, 7 additions listed for the design library | 8.9 |
| Plex only, no fake fonts | IBM Plex Sans and Mono only, Mono narrowed to numbers and codes, no italic | 8.2 |
| VisiQuate logo on Home | Quiet logo at the bottom of empty Home only | 7 |

## 4. Layout

### 4.1 Model

Three regions, left to right: sidebar, page content, chat.

| Page | Centre | Chat |
|---|---|---|
| Home | The chat, as a centred column | Is the page. No panel |
| Conversations | The list of chats | No panel (it would duplicate the list) |
| Every module page (Prompt guide, Analytical library, Cerebrum, Agents, and future modules such as Superset and other Analytics) | Module content | Right panel, open by default, stays open while moving between module pages |
| Search results | Results | Right panel, as on module pages |
| Home with a canvas (Report, Dashboard, Sources) | Chat column, re-centred in the remaining space | Canvas sits to the right of the chat |

New modules follow the module rule with no extra design work: same header button, same panel, same canvas transition.

The right slot can also hold a module's preview drawer (the Prompt guide uses it, 9.1). The drawer replaces the chat in that slot while open; closing it brings the chat back.

### 4.2 Sizing intent

- **Sidebar.** Narrow and fixed-feeling (the prototype uses about 15rem). Collapses to an icon rail just wide enough for the icons.
- **Centred chat column (Home).** A comfortable reading measure: fluid, centred, max around 45-50rem (roughly 70-80 characters per line), shrinking with the viewport. Answers use the full column width. The header search shares the same max width and edges.
- **Right chat panel.** A share of the viewport with a floor and a ceiling, for example `clamp(~22rem, 25-33vw, ~32rem)`. The floor keeps answers, tables and the action bar readable. The ceiling keeps the module content the main thing. Resizable by the user is optional. The prototype uses a fixed 400px as a reference only.
- **Canvas.** Takes the space beside the chat column. The chat keeps a readable minimum, the canvas gets the rest.
- **Module content.** Fills what is left. Grids reflow (cards, two-column detail layouts collapse to one column when narrow).

### 4.3 Responsive behaviour

| Screen | Sidebar | Chat panel | Canvas |
|---|---|---|---|
| Wide desktop | Expanded | Docked right, open by default | Beside the centred chat |
| Laptop | Expanded or user-collapsed rail | Docked right, nearer its minimum | Beside the chat, chat column at its minimum |
| Tablet / narrow | Hidden behind a menu button, opens as an overlay | Overlay sheet from the right, near full width | Full screen over the chat, with Close |
| Phone | As tablet | Full-screen sheet | Full screen |

Content first: as space shrinks, the panel goes to an overlay before module content gets cramped.

## 5. Navigation and behaviour

### 5.1 Sidebar

Order, top to bottom:
1. Brand block: client logo, "Kinetic" over the client name. The whole block goes to Home. Collapse toggle on the right.
2. Home (new).
3. "Workspace": Prompt guide (new, first), Analytical library, Cerebrum, Agents.
4. "Recent searches": up to 5 queries. Click reruns. Active while that query's results are on screen. Empty: "Your searches show up here."
5. Foot, pinned to the bottom: user button (avatar, name, usage), Help, Settings. Help and Settings are icon buttons with tooltips.

Removed: New chat, Search item, Conversations item, Pinned, Recent, History icon in the foot.

Collapsed rail: toggle, nav icons with tooltips, avatar. Labels, logo, Recent searches and foot tools hidden. Section labels become a thin divider.

### 5.2 Header

- Left: breadcrumb "Kinetic / <page>". "Kinetic" goes to Home.
- Centre: global search, same width and edges as the Home chat column.
- Right: "Ask Kinetic" (secondary button, chat icon) on module pages only. Empty on Home and Conversations. Once a conversation exists, the icon becomes a small purple dot.
- Bottom edge: the brand gradient line (8.3).

When space is tight, collapse in this order: keyboard hint on Ask Kinetic, then its label (icon only), then the breadcrumb, then the search placeholder shortens. Search keeps a usable minimum and never disappears.

### 5.3 Chat panel (module pages)

Header, in order: chat icon + conversation title ("Ask Kinetic" when empty, truncates), New chat, History (toggle), Expand ("Continue on Home"), Close. Each icon has a tooltip (8.8).

- **Empty:** composer ("Ask about this view, or anything in your revenue cycle"), note "Grounded in your data and the RCM ontology", two prompt cards, removable page-context chip (for example "Analytical library · All items"). No chip on Search.
- **With a conversation:** thread, composer pinned at the bottom.
- **History view** (replaces the thread in the panel): back arrow, "Pinned" (empty text "Pin a conversation to keep it here."), "Recent" (current conversation selected, then earlier ones; "No conversations yet." when empty), "All conversations" link to the Conversations page. Opening a row here shows it in the panel and the user stays on their page.

### 5.4 Home

Empty Home:
- Greeting by local time: "Good morning" (before 12:00), "Good afternoon" (before 18:00), else "Good evening", then the user's first name.
- Subtitle "Ask anything about your data", composer, hint row, 6 prompt cards, "Browse prompt guide" (opens the Prompt guide, 9.1).
- "Pick up where you left off": Pinned, Recent (conversation rows: icon, title, status, time), "All conversations".
- VisiQuate logo at the bottom (7).
- Breadcrumb "Kinetic / Home" (also with a conversation). No Ask Kinetic, no panel.

Home with a conversation:
- The thread shows centred as the main column. Answers stream there.
- Thread bar above the thread: chat icon + title, New chat (back to empty Home, conversation moves to Recent), History (toggle, shows the list in the centre column, same content as the panel History).
- Composer pinned under the thread. Follow-up placeholder: "Ask a follow-up. Period, population and metrics carry over." It keeps focus.
- No VisiQuate logo.

Removed from Home: identity block (logo + "Kinetic for <client>"), "What do you want to know?", the two-sentence subtitle.

### 5.5 Where conversations open

- **From any list -> Home, centred.** Conversations page rows, empty-Home history, Home thread-bar History, conversation rows in search results.
- **New chat on Conversations** -> empty Home, composer focused.
- **From the panel's History on a module page -> stays in the panel.** The only exception.
- **One conversation everywhere.** The panel and Home show the same conversation. Going to Home shows it centred. Leaving Home shows it in the panel (opening the panel if it was closed).
- **Expand = continue on Home.** No separate expanded mode, no "Dock to panel". To get the panel back, go to any module page.
- **Canvas** (Open as report, Create dashboard, N sources, citation chips) opens on Home beside the centred chat. Close returns to the page you came from, chat in the panel. Turning Sources off with its own button counts as closing. Switching between Report, Dashboard and Sources swaps the canvas in place.
- Leaving Home through the sidebar closes the canvas.
- **Use on a prompt** (Prompt guide) puts the question into the panel composer on the current page. It does not send and does not go to Home.

### 5.6 Header search and results

- Placeholder "Search conversations, library and agents", "⌘K" hint.
- Dropdown on focus, full field width:
  - With text: `Search for "<text>"` with "Enter" hint.
  - "Recent searches". The first offers "Back to results" when you are not on the results page.
  - "Try searching": denials by payer, A/R over 90 days, late charges, payer scorecard, cash vs goal.
  - Arrow Down enters the list, Esc and click outside close.
- Enter opens the results page and adds the query to Recent searches (5 max, case-insensitive de-dup). The field shows the query only while its results are on screen.
- Results page: breadcrumb "Search results", title `Results for "<q>"` + count, subtitle "Conversations, library items and agents.", filter chips per group with counts (only groups with results), grouped sections. Rows: icon, title, neutral kind badge, date.
  - Conversation row: starts a chat with that question, centred on Home. Agent row: opens the agent. Library row: mocked.
  - No results: `No results for "<q>"` / "Check the spelling or try fewer words."
  - No query: "Search" / "Use the search field at the top of any page."
- The old Search page is gone.

### 5.7 Settings

- Settings in the sidebar foot opens a menu above it: "Theme", Light and Dark (radio items, check on current). Applies at once, persists, closes the menu. Esc returns focus to Settings. Always fully inside the viewport.
- User/account and Help stay mocked.

### 5.8 Keyboard

- ⌘J / Ctrl+J toggles the panel (on Home it focuses the composer, on Conversations it does nothing). ⌘K / Ctrl+K focuses search.
- Esc closes the topmost layer first: dialog, open "..." or Settings menu, feedback popover, answer-style popover, preview drawer, Select mode, then the panel. Focus returns to the control that opened the layer.
- Prompt guide: Tab / Shift+Tab move between [fields] in the composer after Use; Ctrl/Cmd+A selects all shown prompts in Select mode; Shift+click selects a range.

## 6. Motion

**From a module page** (for example Open as report in the Agents panel), together: page content slides a short way left and fades out, the chat moves from the panel to the centre column, the canvas slides in from the right. The user lands on Home. **Closing** reverses it back to the original page, panel open.

**On Home:** the canvas slides in from the right and the chat column glides to its new centre. Closing reverses. No scroll jump, the thread keeps its position. Switching canvas types does not animate.

Rules:
- About 300-400ms, ease-out (prototype: 350ms). Animate transform and opacity, not width or layout.
- Content arriving mid-transition (a streaming answer) must not cause a jump.
- `prefers-reduced-motion: reduce`: instant, no animation. Same for sidebar collapse and panel open/close.

Frames: `docs/after-report-transition-1..3.png`, end state `docs/after-agents-report.png`.

## 7. Branding and naming

One client logo (sidebar top left, ink-coloured in light) and the client name (under "Kinetic", top left). Nowhere else.

VisiQuate logo (the 2027 logo from marketing), on empty Home only:
- Bottom centre of the Home content, vertically centred on the sidebar user menu, so the two line up along the bottom edge.
- Quiet: about 48px tall, reduced opacity (prototype 60%). Not a link. Content above keeps enough bottom padding that it never sits under the logo.
- Hidden once a conversation starts, and on every other page.
- Use the official vector asset. The prototype embeds a PNG.

| Place | Before | After |
|---|---|---|
| Home identity | Logo + "Kinetic for CHOC" | Removed |
| Home bottom | - | Quiet VisiQuate logo, empty Home only |
| Composer hint and panel note | "Grounded in CHOC data and the RCM ontology" | "Grounded in your data and the RCM ontology" |
| Answer header | Logo + "Kinetic" | "Kinetic" only |
| Cerebrum, Group by Scope | Hemisphere "CHOC" | "Client" |
| Cerebrum node names | Suffix "· CHOC" | Suffix "· current" |
| Source filter value | "CHOC consolidated" | "Consolidated" |
| Header button | "Ask Ana" | "Ask Kinetic" |
| Panel title (empty) and aria-label | "Ask Ana", "Ana chat panel" | "Ask Kinetic", "Kinetic chat panel" |
| New agent toast | "Ask Ana in Exploratory mode, ..." | "Ask Kinetic in Exploratory mode, ..." |
| Page title | "Ana Unified Chat Prototype" | Kinetic-branded (prototype: "Kinetic - pilot light version - handoff") |
| Prototype bar | "Ana prototype", client replica text | Removed |

No client name in any new Prompt guide text. Team prompt owners in the prototype are invented names.

## 8. Visual system (light)

### 8.1 Colour tokens

| Token | Value | Role | Replaces (dark) |
|---|---|---|---|
| primary | #37017C | Primary buttons, send, links, selected labels, switch on, focus ring, section bars | #EE6D0B gradient |
| primary-hover | #4A1596 | Hover on primary, send, switch | - |
| primary-pressed | #2B0161 | Pressed primary | - |
| on-primary | #FFFFFF | Label on primary | #050505 |
| selected-fill | #E0D3F4 | Active nav, active rail item, pressed toggles, disabled primary fill, search match highlight | orange tint |
| tint | #F1EBFA | Secondary hover, segmented track, user bubble, icon tiles, menu row hover, selected card | rgba(238,109,11,.2) |
| hover | rgba(55,1,124,.06) | Hover on nav, icon and quiet buttons, counts | orange 16% |
| disabled-text | #6B5A8E | Disabled primary label | - |
| bg | #F7FAFE | Page background | #262A40 |
| surface | #FFFFFF | Header, cards, fields, menus, tooltips, toast | #262A40 / #32364F |
| side | #FBFAFE | Sidebar, chat panel | #191E31 |
| ink | #0D203A | Primary text | #FFFFFF |
| ink-2 / muted | #51607A | Secondary text, hints, placeholders, section labels | #C4C7D7 / #9C9FB2 |
| nav-text | #2A3A52 | Sidebar items at rest | - |
| line | #EEEBF5 | Dividers, sidebar, panel and header borders, Hidden badge fill | #32364F |
| line-2 | #E5E1EE | Card, chip, menu borders, progress track | #484C63 |
| field-border | #9B80BE | Inputs, selects, search, composer, selected segment edge, card hover border, outline on light swatches | - |
| soft-purple-line | #D5C8EE | Selected approval row border, agent outputs border, fleet hub outer ring, Kinetic badge border | - |
| switch-off | #7C879B | Switch off | - |
| ok | #22663A | Success, Certified | #7CC076 |
| info | #2A3A52 | Info, Governed (slate, no longer blue) | #7FB0DC |
| warn | #B23A00 | Warning, Assisted, "Needs approval" | #E3A640 |
| bad | #A32626 (strong text #991B1B) | Error, Partial data, destructive button and menu item | #EC7B7B |
| bad-hover | #8A1F1F | Destructive button hover | - |
| bad-wash | #FBEDED | Destructive menu item hover | - |
| brand-orange | #FF5100 | Gradient first stop, Outputs hue on agent maps, [field] outline, category colour | - |
| warm-bg | #FEF4F0 | For you band, Mine badge, [field] chip fill | - |
| warm-line | #F8DED2 | For you band border | - |
| mine-line | #FFC9B0 | Mine badge border | - |
| team-bg | #DBECFC | Team badge fill (tint of light blue) | - |
| team-line | #A5CFF9 | Team badge border | - |
| scrim | rgba(13,32,58,.40) | Behind dialogs | - |

- Shadows: floating layers `0 2px .5rem rgba(13,32,58,.12)`, chat panel `0 0 1.25rem rgba(13,32,58,.08)`, card hover `0 8px 24px rgba(13,32,58,.12)`, dialog `0 20px 48px rgba(13,32,58,.24)`.
- Washes: table header rgba(251,250,254,.96), table row hover rgba(15,23,42,.04), skeleton shimmer rgba(15,23,42,.06).
- Focus ring, everywhere: 2px white gap + 4px primary ring, no outline. Bordered controls also switch their border to primary. Destructive buttons use the bad colour for the ring.
- Confidence pills: text in the status colour, fill at about 12%, border at about 30%, bold. Run pill uses agent purple #5A1FA8.

Agents and Cerebrum stages (light, replacing near-black dark stages):
- Stage bg #FBFAFE, text #0D203A, dim #51607A, line #E5E1EE, accent #2A3A52 (was #FF8A3D).
- Floating panel rgba(255,255,255,.78), tooltip rgba(255,255,255,.96).
- Agent hue #5A1FA8 (was #AB8CFF), agent ink #37017C.
- Map hues: Data #0284C7, Governance #E09A0A, Reasoning #5A1FA8, Outputs #FF5100, You #64748B, error #DC2626, success #15803D.

Make every value above a token. Orange (#FF5100) and magenta (#D13392) are never text: they appear only in the gradient, the Outputs hue, category colours and the [field] outline.

### 8.2 Typography

- UI and display: IBM Plex Sans, 300-700 (replaces Inter and Chakra Petch).
- Mono: IBM Plex Mono, 400-700 (replaces JetBrains Mono / system mono).
- Load only these two families. Every element inherits them, including native selects and canvas text. No system or fallback font should render.
- **Mono only for numbers, codes and [field] chips:** keyboard hints, `code` in answers and sources, [field] chips and the "N fields" count, usage counts ("Used 30d"), Cerebrum HUD numbers, speed buttons, scrub times, chart axes, agent table metrics, canvas counts and badge numbers.
- **Words in Sans.** Labels that are words, or words mixed with numbers, use Plex Sans with tabular figures: citation chips, Cerebrum labels (Group by, breadcrumb, gesture hint, Scenes, captions, tooltips), Agents fleet summary, map labels, legend, status lines, feed and playback text, dates such as "Last used" and "Updated".
- **No italic anywhere.** Plex italic is not loaded, and the browser would fake it. The Agents card instructions are regular Sans in the secondary colour.

Scale (relative to a 14px / 0.875rem base): Home greeting ~2.3x (centred, tight tracking); page titles ~1.6x, same on every page incl. Prompt guide, Library and Agent detail (was 300-600 weight, now 700); Home subtitle ~1.15x; body, nav and buttons 1x; dense UI (search input, tables, menus, breadcrumb) ~0.93x; labels and chips ~0.86x; hints, counts and mono meta ~0.79x.

Weight hierarchy: titles, card heads, section and answer headings, report title and sections, pills, badges, counts, selected chips, selected tabs, active nav and primary button labels are bold (700). Tabs at rest and secondary button labels 600.

### 8.3 Brand gradient

`#FF5100 -> #D13392 -> #9E77ED`, three even stops. Light only.

| Where | Direction | Shape |
|---|---|---|
| Under every page header | Left to right | Thin line (3px) along the bottom edge |
| Active sidebar item, active library rail item | Top to bottom | 3px bar on the left edge over selected-fill |
| Selected approval row | Top to bottom | 3px left bar over white |
| Selected prompt card and table row, selected "Replace which?" option | Top to bottom | 3px left bar over tint |
| Dialogs | Left to right | 3px line along the top edge |
| Active tab | Left to right | 3px underline |
| Agents fleet map hub | Top to bottom | Thin ring around the hub |

The gradient left bar always means "selected". The Select-mode bulk bar has no gradient.

Removed: the orange button gradient on primary, send, selected segment and the K mark. All flat primary now.

Functional gradients that stay: skeleton shimmer, run scrubber fill (agent purple to slate), Cerebrum stage radial (white centre to #F7FAFE edge), agent map impulse trails. The light fleet map has no glow, vignette, stars or halos.

### 8.4 System standards

- **Control height: 32px** for every interactive control: buttons, icon buttons, chips, segmented controls, inputs, selects, search, send, card actions. (Was 28-34px.)
- **Radius scale:**

| Token | Value | Used for |
|---|---|---|
| radius-sm | 6px | Buttons, inputs, selects, search, segmented track, menu options, nav items |
| radius-md | 8-10px | Menus, popovers, tooltips, toast, search dropdown rows, colour swatches, send button (10px) |
| radius-card | 12px | Cards, answer and run cards, tiles, conversation and approval rows, prompt cards, For you band, bulk bar, dialogs, panels, search dropdown |
| radius-composer | 20px | Chat composer |
| radius-pill | 16px / full | Chips, pills, badges |

- User message bubble: tint fill, no border, rounded with a small tail corner (18/18/4/18).
- Composer: white, field-border, radius-composer, soft lift shadow.

### 8.5 Component states

| Component | Rest | Hover | Selected / pressed | Other |
|---|---|---|---|---|
| Primary button | primary fill + border, on-primary label 700 | primary-hover | primary-pressed | Disabled: selected-fill, disabled-text |
| Destructive button (confirm dialogs) | bad fill, white label | bad-hover | - | Ring in bad |
| Secondary button (Ask Kinetic, Manage, New folder, Export) | surface, 1px primary border, primary label 600 | tint | Pressed: darker neutral wash | Disabled: 45% opacity |
| Quiet button | transparent, ink-2 | hover + ink | neutral wash | - |
| Send / stop | primary, white icon, 10px radius | primary-hover | - | - |
| Nav item | transparent, nav-text | hover + ink | selected-fill, gradient bar left, primary label and icon 700 | Recent search active: ink 600 |
| Filter chip | transparent, line-2 border, ink-2 600 | hover, faint primary border | bg fill, primary border, primary label 700, small primary dot before label | Delivery chips: white, primary border and label |
| Category chip (Prompt guide) | As filter chip, count after the label | As filter chip | As filter chip, but the dot is the category colour | "All" keeps the purple dot |
| Segmented | tint track | - | white segment, primary label 700, field-border inset + small shadow | Unselected: ink-2 |
| Tabs | ink-2 600 | ink | primary 700, gradient underline | - |
| Input, select, textarea, composer | white, field-border | - | Focus: primary border + focus ring | - |
| Custom select | 32px button, chevron | - | Open: chevron rotates; selected option shows check, 600 | Menu opens upward when no room below; option hover uses hover wash |
| Switch | off: switch-off | on: primary-hover | on: primary, white knob | Disabled: 40% opacity |
| Toggle icon button (History, feedback, Pin, On home) | quiet | hover | selected-fill + primary icon, `aria-pressed` | Thumbs given: primary icon on hover wash |
| Menus, popovers | surface, line-2, float shadow | row: tint + primary text | check on current | Delete row: bad text, bad-wash hover, after a divider |
| Tooltips | surface, line-2, float shadow | - | - | Agent map tooltip: near-white, slate border |
| Cards | surface, line-2, radius-card | field-border border + card shadow (all cards) | Selected: tint, primary border, gradient bar left | Previewed: primary border + 1px primary ring |
| Badges (Kinetic / Team / Mine / Hidden / On home) | Pill, 1px border, 700 | - | - | See 8.6 |
| Tables | header wash, ink-2 600 labels, ink cells | row wash | Sorted column: chevron down / up | Sortable column at rest: up-down arrow |
| Counts | hover wash, ink, 700 | - | - | - |
| Toast | surface, float shadow | - | - | Optional "Undo" action on the right |

Small purple accents: context chip icon, answer-style icon, section heading bars, "ACTION" tag, "Browse prompt guide", "All conversations", "Add category" and "N more in other categories" links.

### 8.6 2027 brand palette

The 2027 marketing palette is now in use. Every text and background pair passes WCAG AA.

| Colour | Name | Where |
|---|---|---|
| #37017C | Deep purple (primary) | Primary, links, Kinetic badge text, category colour |
| #0D203A | Navy (ink) | Body text, badge text on light fills, category colour |
| #FF5100 | Orange | Gradient first stop, [field] outline, agent map Outputs, category colour. Never text |
| #D13392 | Magenta | Gradient middle stop, category colour. Never text |
| #9E77ED | Violet | Gradient last stop, category colour |
| #A5CFF9 | Light blue | Team badge border (fill is the #DBECFC tint), category colour |
| #E0D3F4 | Lavender | Selected-fill, Kinetic badge fill, search match highlight, category colour |
| #FEF4F0 | Warm background | For you band (with #F8DED2 border), Mine badge, [field] chip fill |
| #F7FAFE | Cool background | Page background |

Category colours: the seven brand colours above, in this order: deep purple, magenta, orange, violet, light blue, navy, lavender. A new category gets the next unused one pre-selected, then the cycle repeats. The user can change it. Light blue and lavender get a 1px field-border outline wherever they show as a swatch or dot, so they read on white.

### 8.7 Card standard (all cards)

One standard for every card in the product. Tables follow it too.

1. **Anatomy, same order everywhere:** badge or status (top left) > title (up to 2 lines) > body (up to 2 lines) > meta > action row. A select checkbox sits top right only where bulk actions exist.
2. **Card click and title open the object** (preview or detail). The title is a button and the keyboard target. The card itself is not a tab stop.
3. **One labelled primary per card:** the object's most frequent action, matching the primary on its detail view. Solid purple, 32px.
4. **Up to 2 icon buttons** for frequent, reversible actions with well-known icons (copy, home, pin, pause). Tooltip and accessible name always. Toggles show their pressed state.
5. **Everything else in "..."** (Edit, Duplicate, Move, Copy link, Activity, Hide, Delete). Delete is always last, red, after a divider, and asks to confirm in a dialog. After Delete, a toast offers Undo. Delete is never a visible card action.
6. **Action row:** meta on the left, actions on the right in a fixed order: primary > icons > "...". Meta truncates before the actions do.
7. **One padding and one hover** for all cards: the same inner padding, hover = field-border border + card shadow. Colours from tokens only.
8. **Card vs detail:** cards are compact (icons + "..."). Detail views use labelled buttons.
9. **Table rows** carry the same actions as the card, in the same order. Row click opens the object, the name is a button.

How it applies:

| Surface | Primary | Icon buttons | "..." |
|---|---|---|---|
| Prompt card | Use | Copy prompt, Show on Home (toggle) | Edit, Duplicate, Move to >, Copy link, Hide / Unhide, Delete |
| For you mini card | Use | - | - |
| Agents card | By state, see below | Pause agent (only while not paused) | Edit settings, View activity, Open source conversation (when there is one), Delete |
| Agents table row | As the card | As the card | As the card, plus Open map |
| Agent detail header | As the card | Pause and Run now become secondary labelled buttons when they are not the primary | - |
| Answer card footer | Open as report | Pin (toggle) | Create dashboard, Add to library, Subscribe |
| Library card "+" | - | "Add to library" tooltip and name | - |

**Agents primary, by state** (checked in this order):
- Paused -> "Resume" (labelled, so a paused agent is never missed). No Pause icon.
- An approval is waiting -> "Review", goes to that approval.
- Running now -> "Running", disabled, tooltip "This agent is running now".
- Otherwise -> "Run now".

Agents cards: the status pill moves to the top left. The old 28px text links (Delete, Pause, Edit, Activity) and the unnamed external-link icon are gone. Delete opens the same confirm dialog as the Prompt guide ("The agent and its schedule are removed. Past runs stay in Activity. You can undo this right after."), from the card, the table and the Settings tab.

### 8.8 Tooltips

- Every icon-only control has a tooltip on hover and on keyboard focus: page, chat panel header, composer, sidebar foot, cards, tables, drawer, dialogs.
- The accessible name matches the tooltip text. No native `title` on top of the tooltip, so nothing shows twice.
- Labelled controls get a tooltip only when it adds something (for example Use: "Insert into the chat").
- **Disabled controls explain why.** Examples: "5 prompts already on Home. Click to replace one", "Select prompts first", "Leave Select mode to use a prompt", "Add a title and a question first", "This agent is running now". Build these with `aria-disabled` rather than `disabled`, so the tooltip can still show and the control stays focusable.
- Style: the handoff tooltip (surface, line-2, float shadow, radius-md). It floats above everything and is never clipped by a scrolling strip or table.

### 8.9 Icons

- Only the approved Lucide pack.
- Plus these Lucide icons, in use and pending in the design library: eye, eye-off, upload, user, arrow-up-down, pause, link.
- Mappings used: "..." = ellipsis, Export = arrow-down-to-line, Import = upload, Move to = folder, Select = list-checks, Duplicate = layers, Copy link = link, Hide / Unhide = eye-off / eye, Mine = user, Team = users, Kinetic = sparkles, sortable column = arrow-up-down, sorted column = chevron-down / chevron-up.

## 9. Page by page (what changed)

### 9.1 Prompt guide (new)

A module page for ready-made questions. Built for three uses: analysts who repeat a few prompts on a schedule (month-end, weekly), directors who browse by area, and a guide manager who curates.

Screens: `after-prompt-guide`, `-table`, `-drawer`, `-select`, `-for-you`, `-use`, `-home-replace`, `-new-prompt`, `-add-category`, `-source-tooltip`.

**Page model**
- Module page, first under Workspace. Chat panel on the right, open by default. Panel context chip "Prompt guide".
- Entry points: sidebar item, and "Browse prompt guide" on empty Home.
- Breadcrumb "Kinetic / Prompt guide".

**Header**
- Title "Prompt guide", subtitle "Ready-made questions for your team. Use one to start a chat."
- Right: "Manage" menu (Import, Export) and primary "+ New prompt".

**Toolbar**
- **Search** ("Search prompts"), word-based:
  - Words in any order. Matches title, question, description, tags and category. Every word must match somewhere.
  - Forgiving: punctuation ignored (A/R = AR), plurals match singulars, common filler words ignored, word starts match ("denial" finds "denials").
  - Ranked by where it matched: title, then question, then the rest.
  - Matches highlighted in the text (selected-fill behind ink).
  - Result line: "N results", plus "N more in other categories" (a link to All) when a category is active.
  - Examples that must work: "AR over 90" finds "Aged A/R Over 90 Days"; "denial rate payer" finds the payer scorecard.
  - Clear button inside the field.
- **Source** select: All sources, Kinetic, Team, Mine.
- **Sort** menu: Most used by team, 30 days (default), Most used by me, Recently used by me, Recommended first, Newest, Recently updated, A-Z. "Relevance" appears and is active while searching, and the sort goes back after.
- **Cards / Table** segmented. The choice is remembered per user.
- **Select** toggle (pressed while Select mode is on).
- The toolbar wraps to a second row when the panel leaves too little room.

**Category chips**
- "All" plus one chip per category, each with its count. Counts follow search and filters.
- Chips wrap onto more lines. They never reorder and never hide behind "+N more".
- Active chip: the usual selected chip, with its dot in the category colour. "All" and the filter chips keep the purple dot.
- "+ Add category" link at the end (see Categories).

**Filter chips** ("Filters"): "On home 5/5" (shows the live count against the cap), "Has fields", "Hidden" (shows hidden prompts). They combine with category, source and search.

**For you band**
- Above the sections when browsing (no search, no filters, All sources, default sort).
- Warm brand background #FEF4F0 with a #F8DED2 border, card radius. Title "FOR YOU", note "On home 5/5 and your recent prompts".
- Content: the On home prompts, then my 3 most recently used prompts.
- One row of mini cards that scrolls sideways when it overflows. Mini card: source badge, title, then a meta line ("On home" or "Used yesterday") on the left and Use on the right.

**Sections**
- Default view groups cards by category, one section per category, in the manager-set order (prototype: staging order, A/R first).
- Section header: chevron (collapse / expand), category colour swatch, category name, count, then a "..." menu (Rename, Change colour, Delete category). Under the name, aligned with it: "Sorted by most used, team".
- Inside a section: most used by the team in the last 30 days.
- A flat list replaces the sections when searching, when one category is selected, or with any non-default sort. Flat cards show a category tag (dot + name).

**Prompt card** (card standard, 8.7)
- Top row: source badge, "Hidden" badge if hidden, "[ ] N fields" when the question has fields. Checkbox top right, shown on hover, focus or in Select mode.
- Title (button, opens the preview), question in 2 lines. [field] chips shown inline.
- Meta: "48 uses · You: 2w ago" or "Not used by you".
- Actions: Use, Copy prompt, Show on Home (toggle), "...".
- Card click opens the preview drawer.

**Source badges**
- Kinetic (sparkles, lavender fill, purple text), Team (users, light blue tint, navy text), Mine (user, warm fill, navy text).
- Each badge has a tooltip on hover and focus, headed "Source: <name>", written from the prompt's data:
  - Kinetic: "Recommended by Kinetic for revenue cycle teams."
  - Team: "Added for your team by <owner> on <date>."
  - Mine: "You saved this prompt <time ago>."
- Same badge and tooltip on cards, For you, table and drawer.

**[field] chips**
- Text in square brackets in a question, for example `[payer]`, `[month]`, `[billing entity]`.
- Shown as a chip: Plex Mono, warm fill, thin orange outline, navy text.

**Preview drawer**
- Opens in the right slot in place of the chat. Header "Prompt preview" with Close.
- Content: badges (source, On home, Hidden), title, full question with [field] chips, a hint when it has fields ("Use puts it in the chat with the first field selected. Tab moves to the next field."), actions (Use, Copy, Show on Home / On home, Edit), Description, then Category, Difficulty, Tags, Owner, Updated, Used in 30 days (team and you), Last used by you.
- The previewed card gets a primary border. Esc or Close returns the chat and focus goes back to the card title.

**Table view**
- Columns: checkbox, Prompt (title + 1-line question), Category, Source, Used 30d, Last used, Home (switch), Hidden, Owner, Updated, actions.
- Sortable headers (Prompt, Category, Source, Used 30d, Last used, Owner, Updated); click again to reverse. Table-only sorts show up in the Sort menu while active.
- Always a flat list, always with the checkbox column. Checkbox and Prompt columns stay put when the table scrolls sideways.
- Row actions match the card. Row click opens the preview.

**Multi-select**
- Enter by the Select toggle, or by ticking any checkbox.
- In Select mode a card click toggles it. Shift+click selects a range, Ctrl/Cmd+A selects all shown. Card actions are off.
- Selected cards: tint fill, primary border, gradient left bar, checked box.
- Sticky bulk bar above the list: "3 selected" (or "Select prompts"), "Select all N shown", "Clear selection", "N hidden by filter" when part of the selection is filtered out; then Move to >, Add to Home · N left / Remove from Home, Hide / Unhide, Export, Copy, Delete, and primary "Done".
- Bulk actions are disabled with a reason until something is selected. Add to Home says how many slots are free and is disabled if the selection does not fit.
- Selection survives search, filter and category changes.
- Done or Esc leaves Select mode.
- Every bulk change ends in a toast with Undo. Delete asks to confirm first ("Delete 3 prompts?").

**On home (cap of 5)**
- Home shows up to 5 prompts. The toggle on the card, table switch and drawer button add or remove.
- At 5, the add controls look disabled (reduced opacity) but stay clickable, with the tooltip "5 prompts already on Home. Click to replace one".
- Clicking one opens "Home is full. Replace which?": the 5 current prompts as a radio list (title, uses, category), then Replace. Toast with Undo.

**Use**
- Puts the question into the chat panel composer on the right (opens the panel if closed, closes the drawer). Does not send.
- If the question has fields, the first [field] is selected, ready to type over. Tab moves to the next field, Shift+Tab back. Without fields, the cursor goes to the end.
- Copy puts the question on the clipboard with a "Question copied" toast.

**Add / Edit prompt dialog**
- Fields: Title, Question, Preview, Category, Difficulty (Basic, Intermediate, Advanced), Description (optional), Tags (comma separated).
- The Preview shows the question live with [fields] highlighted as chips. Help text: "Put fields people fill in between square brackets, for example [payer] or [month]."
- Save ("Add prompt" / "Save") is disabled with a reason until Title and Question are filled. Saving updates the list, with Undo.

**Categories**
- "+ Add category": dialog with Name, a 7-swatch brand colour picker (8.6) and a live preview of the section header and the active chip. The next unused colour is pre-selected. Duplicate names are refused with a message.
- Section "..." menu: Rename, Change colour, Delete category. Delete asks where its prompts should move, then moves them. Undo restores both.
- The category colour drives the section swatch, the dot on flat card tags and table cells, and the active chip dot.

**Empty state**
- Search with no match: `No prompts match "<q>"` / "Check the spelling, try fewer words, or look in all categories." Actions: Clear search, Show all, "+ Add as new prompt" (opens the dialog with the text filled in).
- Filters with no match: "No prompts here" / "Nothing matches these filters." Actions: Show all, "+ New prompt".

**Undo everywhere.** Every change on this page (Move, Home, Hide, Delete, Save, Duplicate, category changes) ends in a toast with Undo.

### 9.2 Other pages

**Home** - see 5.4. Prompt cards white, card radius, secondary text. Quiet VisiQuate logo at the bottom of empty Home (7). "Browse prompt guide" opens the Prompt guide.

**Chat thread and answers** (`before-home-answer` / `after-home-answer`, `after-library-chat`, `after-answer-footer`)
- Centred on Home, answers use the full column. In the panel, answers and the action bar wrap to its width.
- Answer header: "Kinetic" + confidence pill, no logo. Section heading bars primary.
- Answer footer, per the card standard: "Open as report" is the primary, then a Pin icon toggle ("Pin answer" / "Unpin answer"), then "..." with Create dashboard, Add to library, Subscribe. Run card K mark on primary.
- Citation chips in Plex Sans (8.2).

**Sources, Report, Dashboard** (`before-sources` / `after-sources`)
- Open on Home beside the chat (5.5, 6). Sources: purple icon tile, summary bar in confidence colours, filter values as plain mono text. Trace in Cerebrum, Export PDF, Copy link are secondary buttons. "Cerebrum governed" badge uses ok.

**Analytical library** (`before-library-chat` / `after-library-chat`)
- Standard page title. Toolbar search gets more room. Panel context chip "Analytical library · All items". The "+" icon has the tooltip and name "Add to library".

**Search results** (`after-search`) - new page, see 5.6.

**Conversations** (`before-conversations` / `after-conversations`)
- Reached only from "All conversations". No panel, no Ask Kinetic. Rows and New chat go to Home (5.5).

**Cerebrum** (`before-cerebrum` / `after-cerebrum`)
- Stage follows the theme (light). Lobe hues (Cerebrum's own palette, not the purple palette): Grounding #0E9A8D, Governance #E09A0A, Agent #C2379B, Executable #2F5FD6.
- Toolbar: Group by segmented, Find uses the shared search field, View/Edit segmented, Reset and Full screen secondary. All 32px.
- Scope grouping: "Client" hemisphere.
- Labels in Plex Sans, numbers in Plex Mono (8.2).

**Agents** (`before-agents` / `after-agents`, `after-agents-cards`, `after-agents-card-states`, `after-agents-card-menu`, `after-agents-delete-confirm`)
- New agent: primary.
- Fleet map, flat light:
  - Hub: white disc, brand-gradient ring, soft-purple outer ring, "KINETIC" in Plex Sans, counts in Plex Mono, running count in primary.
  - Agents: dot clusters in agent purple (paused grey), size grows with run count. Name plus a Sans sub line (primary running, red stopped/failed, ink-2 otherwise) incl. approval count. Labels on stage-coloured plates, flip above or below.
  - Links: curves in the agent hue, stronger when running (with an impulse), faint grey when paused, very faint spokes to stations.
  - Token ring on running agents: purple, amber from 70%, red from 90%. Stations: white discs, icon in station hue, labels in Sans.
- Cards follow the card standard (8.7): status pill top left, title (button), Agent meta line, instructions (regular, not italic), run strip, then the action row with next run and delivery on the left and the state-based primary, Pause icon and "..." on the right. Tint icon tile with primary icon.
- Table: narrower description column. Actions column holds the same primary, Pause and "..." (plus Open map). Row click opens the map, the name is a button.
- Approvals: selected row white with gradient left bar, soft-purple border, small shadow. Decided rows no longer faded.
- Agent detail: standard page title. Header uses the same state-based primary; Pause and Run now are secondary when they are not the primary. Run panel translucent white, card radius. Speed control selected = white with ink text (was orange). Outputs border soft-purple. Notices in bad. Map core white with purple stroke.
- Agent settings: 32px inputs, custom select, primary switches, delivery chips per 8.5. Skill chips purple tint with primary text. Delete opens the shared confirm dialog.

## 10. Acceptance checklist

Holds at any screen size.

Layout
- [ ] Sidebar, content, chat from left to right. Panel on the right, open by default on every module page, including modules not in the prototype.
- [ ] Home and Conversations never show the panel or Ask Kinetic.
- [ ] Centred chat column is fluid with a reading-width max; header search shares its edges.
- [ ] Panel width scales with the viewport between a readable min and a max that keeps content dominant.
- [ ] Narrow screens: sidebar and panel become overlays, canvas goes full screen. No horizontal scroll.
- [ ] Sidebar order per 5.1: Home, then Workspace: Prompt guide, Analytical library, Cerebrum, Agents. No New chat, Search, Conversations, Pinned, Recent or History in it. Collapses to an icon rail and back.
- [ ] No prototype bar.

Chat
- [ ] Panel header: title, New chat, History, Expand, Close. Home thread bar: title, New chat, History.
- [ ] Panel History rows open in the panel. Every other list opens centred on Home.
- [ ] Same conversation in panel and Home. Expand continues on Home. No "Dock to panel".
- [ ] Empty Home: greeting by time of day, Pinned, Recent, All conversations.
- [ ] ⌘J, ⌘K and Esc behave per 5.8.

Canvas and motion
- [ ] Report, Dashboard and Sources open on Home beside the chat.
- [ ] From a module page: content out left, chat to centre, canvas in from right, together, ~300-400ms ease-out, transform and opacity only. Close reverses to the original page.
- [ ] No scroll jump on Home. Reduced motion = instant.

Header and search
- [ ] Breadcrumb, centred search, Ask Kinetic on module pages, gradient line. Collapses per 5.2.
- [ ] Search dropdown and results page per 5.6. Theme menu inside the viewport, choice persists.

Prompt guide
- [ ] Opens from the sidebar and from "Browse prompt guide" on Home. Chat panel on the right.
- [ ] Search is word-based and forgiving: "AR over 90" finds "Aged A/R Over 90 Days", "denial rate payer" finds the payer scorecard. Matches highlighted, result count and "N more in other categories" shown.
- [ ] Sort menu defaults to "Most used by team, 30 days". Relevance while searching.
- [ ] Category chips show counts, wrap and never reorder. Active chip dot in the category colour, "All" and filter chips purple.
- [ ] Filters On home N/5, Has fields, Hidden combine with category, source and search.
- [ ] For you band on the warm background with its border, On home first, then 3 recent.
- [ ] Sections collapse, show the sort note under the name, and switch to a flat list on search, one category or a non-default sort.
- [ ] Cards follow 8.7. Source badges have their tooltips on hover and focus.
- [ ] Preview drawer opens in the chat slot, Esc closes it and returns focus.
- [ ] Table view with sortable headers, same row actions, view remembered.
- [ ] Select mode: bulk bar, range and select-all, selection survives filters, Done and Esc exit, every bulk change has Undo, Delete confirms.
- [ ] On home capped at 5. A 6th opens "Replace which?".
- [ ] Use inserts into the panel composer without sending, first [field] selected, Tab to the next.
- [ ] Add / Edit prompt shows the live [field] preview. Save disabled with a reason until title and question are filled.
- [ ] Add category pre-selects the next unused brand colour. Light swatches outlined. Delete category moves its prompts, with Undo.
- [ ] Empty states with their actions.

Cards, tooltips, icons
- [ ] Every card: badge or status > title > body > meta > actions; title is the keyboard target; one labelled primary; at most 2 icon buttons; the rest in "..."; Delete last, red, confirm, Undo. Same padding and hover on every card.
- [ ] Agents primary by state: Resume when paused, Review when an approval waits, Running (disabled, with reason) while live, Run now otherwise. Same on card, table and detail.
- [ ] Answer footer: Open as report primary, Pin toggle, rest in "...".
- [ ] Table rows carry the same actions as their cards.
- [ ] Every icon-only control has a hover and focus tooltip and a matching accessible name. Disabled controls say why.
- [ ] Only approved Lucide icons, plus eye, eye-off, upload, user, arrow-up-down, pause, link.

Branding
- [ ] One client logo and the client name, top left only. No "Ana" anywhere.
- [ ] VisiQuate logo on empty Home only: bottom centre, lined up with the sidebar user menu, about 48px, reduced opacity. Gone once a conversation starts and on every other page.

Visual
- [ ] Surfaces, text, lines, primary states and status colours match 8.1.
- [ ] 2027 brand colours used as in 8.6. Orange and magenta never as text. All text pairs pass WCAG AA.
- [ ] Every interactive control 32px tall. Radii per 8.4. Focus ring on every control.
- [ ] IBM Plex Sans and Mono only, also in native selects and canvas text. Mono only for numbers, codes and [field] chips. No italic. Titles bold.
- [ ] Cerebrum stage light with a "Client" hemisphere. Fleet map flat light with the gradient hub. Agent settings use the custom select.

## 11. Screenshots

| Screen | Before | After |
|---|---|---|
| Home (empty, with the VisiQuate logo) | `docs/before-home.png` | `docs/after-home.png` |
| Home with an answer (centred) | `docs/before-home-answer.png` | `docs/after-home-answer.png` |
| Home thread bar | - | `docs/after-home-thread-bar.png` |
| History on Home | - | `docs/after-history.png` |
| Answer footer (Open as report, Pin, "...") | - | `docs/after-answer-footer.png` |
| Sources (Home) | `docs/before-sources.png` | `docs/after-sources.png` |
| Analytical library with chat | `docs/before-library-chat.png` | `docs/after-library-chat.png` |
| Prompt guide, cards with For you and sections | - | `docs/after-prompt-guide.png` |
| Prompt guide, For you band | - | `docs/after-prompt-guide-for-you.png` |
| Prompt guide, source badge tooltip | - | `docs/after-prompt-guide-source-tooltip.png` |
| Prompt guide, table | - | `docs/after-prompt-guide-table.png` |
| Prompt guide, preview drawer | - | `docs/after-prompt-guide-drawer.png` |
| Prompt guide, Select mode and bulk bar | - | `docs/after-prompt-guide-select.png` |
| Prompt guide, Use into the composer with [payer] selected | - | `docs/after-prompt-guide-use.png` |
| Prompt guide, Home is full, replace which | - | `docs/after-prompt-guide-home-replace.png` |
| Prompt guide, New prompt dialog | - | `docs/after-prompt-guide-new-prompt.png` |
| Prompt guide, Add category | - | `docs/after-prompt-guide-add-category.png` |
| Cerebrum | `docs/before-cerebrum.png` | `docs/after-cerebrum.png` |
| Agents (fleet map) | `docs/before-agents.png` | `docs/after-agents.png` |
| Agents cards | - | `docs/after-agents-cards.png` |
| Agents card states (Review, Resume, Running, Run now) | - | `docs/after-agents-card-states.png` |
| Agents card "..." menu | - | `docs/after-agents-card-menu.png` |
| Agents delete confirm | - | `docs/after-agents-delete-confirm.png` |
| Conversations (no panel) | `docs/before-conversations.png` | `docs/after-conversations.png` |
| Report transition from Agents, frames 1-3 | - | `docs/after-report-transition-1.png`, `-2.png`, `-3.png` |
| Report from Agents (end state) | - | `docs/after-agents-report.png` |
| Search results | - | `docs/after-search.png` |
| Settings theme menu | - | `docs/after-settings-theme.png` |

Captured on a wide desktop viewport. Agent counts differ between shots (demo timers). The older shots (`after-agents.png`, `after-library-chat.png`, `after-home-answer.png` and others) predate the card standard and the font changes: Agents card actions, the answer footer and some labels look different there. The prototype is the reference.

## 12. Out of scope and known issues

Out of scope:
- **Dark mode.** Follows separately. The Theme switch works but dark shows the old orange look. Ship light only.
- **Cerebrum colour options.** Separate exploration: https://antonmalashkevych.github.io/kinetic-pilot-light/cerebrum-options/. Keep the stage as in the prototype for now.

Known prototype issues (do not copy):
- Breadcrumb disappears at common laptop widths while the panel is open. Build should follow the collapse order in 5.2.
- Settings, Help and the logo are not reachable in the collapsed rail. Build should keep Settings and Help reachable.
- On narrow screens the prototype simply hides the sidebar. Build should provide an overlay menu (4.3).
- The page-context chip keeps the value set when the conversation started, also on Home and other pages (including "Prompt guide").
- Cerebrum stage reloads after going to the canvas and back.
- Recent keeps only the current and previous conversation.
- Pre-existing: Cerebrum crumb overlaps the gesture hint.
- Agents map label overlap remains: the "Charges" station label touches the map legend ("Outputs").
- Agents table is wider than the space beside the open chat panel, so it needs a sideways scroll to reach the actions column. Build should fit it (fewer or narrower columns, or a narrow-width layout).
- Prompt guide toolbar wraps to two rows beside the open panel at laptop widths. Acceptable, but a tighter layout is welcome.
- The Undo button inside the toast is 28px. Build at 32px.
- Logo ink (#0F172A) differs slightly from body ink (#0D203A). Use ink.

Mocked: account menu, Help, pinning, voice input, folders, library items, Table view on Conversations, grounding and provenance rows, Subscribe, Export PDF, live dashboard tiles, opening source data, non-graph Cerebrum tabs. Prompt guide: Manage > Import and Export, bulk Export (CSV), Copy link, saving (kept in the page only), usage numbers, owners. All data is demo data. Prompt titles, questions and categories come from the current Kinetic prompt guide.

Not built yet in the Prompt guide: editing the Home order (drag), a discard warning on Cancel in the dialogs, filters in the URL, an Import preview.

## 13. Open questions for Anton

1. **Orange "for signals".** The request was to keep brand orange for signals. In the build orange survives only as the gradient's first stop, the Outputs hue on agent maps, a category colour and the [field] outline. The live dot, send, switches and selection dots are purple, warnings use #B23A00. Is this the intended reading?
2. **Ask Kinetic while the panel is open.** The header button stays visible and closes the panel when clicked. Intended, or should it hide or only open?
3. **Home prompt cards and On home.** Empty Home shows 6 fixed prompt cards; the Prompt guide caps On home at 5. Should Home show exactly the On home prompts (5)?
4. **On home scope.** Is On home per user or set by a guide manager for the team? The prototype treats it as one shared list.

## Appendix - reading the prototype

- Light is the default theme. Dark is reachable but not part of this handoff.
- In the CSS, the purple light rules (blocks marked "PURPLE BLEND") are the final word over the earlier orange light rules. The "PROMPT GUIDE", "CARD STANDARD" and "FONT ROUND" blocks come after them and win over both.
- Ignore every "grey" variant rule. No UI reaches it.
- Tokens in the file are CSS custom properties prefixed `--k-` (app), `--cb-` (Agents and Cerebrum) and `--pg-` (Prompt guide badges, warm band, scrim, modal shadow, destructive). Some colours in section 8.1 are hard-coded there; make them tokens.
- Parts marked `/* to componentize: <name> */` are not in the design library yet: prompt card, label badge, checkbox, filter chip with count, collapsible section header, page header block, action menu, bulk action bar, side drawer, toast with action, empty state with actions, form dialog, confirm dialog, destructive button, [field] highlight, colour swatch picker, table sort states.
- All data is mocked demo data.
