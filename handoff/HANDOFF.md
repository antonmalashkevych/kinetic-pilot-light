# Kinetic - light theme, chat-first layout - developer handoff

## 1. What this is

The complete list of user-visible changes from the original Kinetic prototype (baseline) to the handoff prototype, including every request from the review.

- New prototype (visual source of truth): https://antonmalashkevych.github.io/kinetic-pilot-light/handoff/
- New file: `kinetic-pilot-light/handoff/index.html` (repo `antonmalashkevych/kinetic-pilot-light`)
- Baseline: `antonmalashkevych/Kinetic_UX_Flow-CHOC-`, commit `33fa04e` (dark theme, chat docked left, "Ask Ana" naming)
- Screenshots: `handoff/docs/` (before = baseline, after = new), table at the end

How to read it: colours, gradient, fonts, control height and radii are exact design decisions. Layout is intent and behaviour - build it fluid and responsive; any prototype size mentioned is a reference only. If this doc and the prototype disagree, ask Anton.

## 2. Summary

| Area | Before | After |
|---|---|---|
| Theme | Dark only | Light (purple) by default. Dark reachable in Settings, not updated yet |
| Chat placement | Panel on the left, closed by default | Home: chat is the centred main column. Module pages: chat in a right panel, open by default. Conversations: no panel |
| Chat controls | New chat, Conversations, Pinned, Recent in the sidebar | New chat and History in the chat header (panel header or Home thread bar). Pinned and Recent live in History and on empty Home |
| Sidebar | Logo, New chat, Search, Conversations, Workspace, Pinned, Recent, foot tools | Logo (Home link), Home, Workspace modules, Recent searches, foot (user, Help, Settings). Collapses to an icon rail |
| Header | Ask Ana + breadcrumb | Breadcrumb, global search centred on the chat column, Ask Kinetic on module pages |
| Search, Settings | Sidebar Search page; Settings a mocked toast | Search in every header with results page; Settings menu with Theme |
| Branding | Client logo in 3 places, client name in many | One logo and the client name, top left only |
| Naming | "Ask Ana", "Ana" | "Ask Kinetic", "Kinetic". No Ana anywhere |
| Primary colour | Orange gradient, black label | Flat deep purple, white label |
| Brand gradient | None (one orange button gradient) | Orange to magenta to violet, used as a thin accent line |
| Fonts | Inter, Chakra Petch, JetBrains Mono | IBM Plex Sans, IBM Plex Mono |
| System | Mixed control heights, 8-10px radii, native selects | One 32px control height, radius scale, custom select |
| Stages | Cerebrum and fleet map always dark and glowing | Follow the theme, flat light |
| Prototype bar | Dark bar on top | Removed, the app starts at the top of the viewport |

## 3. Requests

| Request | How it is addressed | Details |
|---|---|---|
| Chat on the right, modules on the left | Module pages show content in the centre and chat in a right panel. Sidebar holds only modules. Home is the chat itself, centred | 4, 5 |
| One client logo and name, top left only | Logo and client name only in the sidebar brand block | 7 |
| Purple light theme, brand orange kept for signals | Primary is purple. Orange survives only in the brand gradient and the Outputs hue on agent maps | 8, open question in 13 |
| Gradients | One brand gradient, used for the header line and selection indicators | 8.3 |
| Dark mode to match light | Not in this handoff, follows separately | 13 |

## 4. Layout

### 4.1 Model

Three regions, left to right: sidebar, page content, chat.

| Page | Centre | Chat |
|---|---|---|
| Home | The chat, as a centred column | Is the page. No panel |
| Conversations | The list of chats | No panel (it would duplicate the list) |
| Every module page (Analytical library, Cerebrum, Agents, and future modules such as Superset and other Analytics) | Module content | Right panel, open by default, stays open while moving between module pages |
| Search results | Results | Right panel, as on module pages |
| Home with a canvas (Report, Dashboard, Sources) | Chat column, re-centred in the remaining space | Canvas sits to the right of the chat |

New modules follow the module rule with no extra design work: same header button, same panel, same canvas transition.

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
3. "Workspace": Analytical library, Cerebrum, Agents.
4. "Recent searches": up to 5 queries. Click reruns. Active while that query's results are on screen. Empty: "Your searches show up here."
5. Foot, pinned to the bottom: user button (avatar, name, usage), Help, Settings.

Removed: New chat, Search item, Conversations item, Pinned, Recent, History icon in the foot.

Collapsed rail: toggle, nav icons with tooltips, avatar. Labels, logo, Recent searches and foot tools hidden. Section labels become a thin divider.

### 5.2 Header

- Left: breadcrumb "Kinetic / <page>". "Kinetic" goes to Home.
- Centre: global search, same width and edges as the Home chat column.
- Right: "Ask Kinetic" (secondary button, chat icon) on module pages only. Empty on Home and Conversations. Once a conversation exists, the icon becomes a small purple dot.
- Bottom edge: the brand gradient line (8.3).

When space is tight, collapse in this order: keyboard hint on Ask Kinetic, then its label (icon only), then the breadcrumb, then the search placeholder shortens. Search keeps a usable minimum and never disappears.

### 5.3 Chat panel (module pages)

Header, in order: chat icon + conversation title ("Ask Kinetic" when empty, truncates), New chat, History (toggle), Expand ("Continue on Home"), Close.

- **Empty:** composer ("Ask about this view, or anything in your revenue cycle"), note "Grounded in your data and the RCM ontology", two prompt cards, removable page-context chip (for example "Analytical library · All items"). No chip on Search.
- **With a conversation:** thread, composer pinned at the bottom.
- **History view** (replaces the thread in the panel): back arrow, "Pinned" (empty text "Pin a conversation to keep it here."), "Recent" (current conversation selected, then earlier ones; "No conversations yet." when empty), "All conversations" link to the Conversations page. Opening a row here shows it in the panel and the user stays on their page.

### 5.4 Home

Empty Home:
- Greeting by local time: "Good morning" (before 12:00), "Good afternoon" (before 18:00), else "Good evening", then the user's first name.
- Subtitle "Ask anything about your data", composer, hint row, 6 prompt cards, "Browse prompt guide".
- "Pick up where you left off": Pinned, Recent (conversation rows: icon, title, status, time), "All conversations".
- Breadcrumb "Kinetic / Home" (also with a conversation). No Ask Kinetic, no panel.

Home with a conversation:
- The thread shows centred as the main column. Answers stream there.
- Thread bar above the thread: chat icon + title, New chat (back to empty Home, conversation moves to Recent), History (toggle, shows the list in the centre column, same content as the panel History).
- Composer pinned under the thread. Follow-up placeholder: "Ask a follow-up. Period, population and metrics carry over." It keeps focus.

Removed from Home: identity block (logo + "Kinetic for <client>"), "What do you want to know?", the two-sentence subtitle.

### 5.5 Where conversations open

- **From any list -> Home, centred.** Conversations page rows, empty-Home history, Home thread-bar History, conversation rows in search results.
- **New chat on Conversations** -> empty Home, composer focused.
- **From the panel's History on a module page -> stays in the panel.** The only exception.
- **One conversation everywhere.** The panel and Home show the same conversation. Going to Home shows it centred. Leaving Home shows it in the panel (opening the panel if it was closed).
- **Expand = continue on Home.** No separate expanded mode, no "Dock to panel". To get the panel back, go to any module page.
- **Canvas** (Open as report, Create dashboard, N sources, citation chips) opens on Home beside the centred chat. Close returns to the page you came from, chat in the panel. Turning Sources off with its own button counts as closing. Switching between Report, Dashboard and Sources swaps the canvas in place.
- Leaving Home through the sidebar closes the canvas.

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
- Esc closes the topmost layer first: Settings menu, feedback popover, answer-style popover, then the panel.

## 6. Motion

**From a module page** (for example Open as report in the Agents panel), together: page content slides a short way left and fades out, the chat moves from the panel to the centre column, the canvas slides in from the right. The user lands on Home. **Closing** reverses it back to the original page, panel open.

**On Home:** the canvas slides in from the right and the chat column glides to its new centre. Closing reverses. No scroll jump, the thread keeps its position. Switching canvas types does not animate.

Rules:
- About 300-400ms, ease-out (prototype: 350ms). Animate transform and opacity, not width or layout.
- Content arriving mid-transition (a streaming answer) must not cause a jump.
- `prefers-reduced-motion: reduce`: instant, no animation. Same for sidebar collapse and panel open/close.

Frames: `docs/after-report-transition-1..3.png`, end state `docs/after-agents-report.png`.

## 7. Branding and naming

One logo (sidebar top left, ink-coloured in light) and the client name (under "Kinetic", top left). Nowhere else.

| Place | Before | After |
|---|---|---|
| Home identity | Logo + "Kinetic for CHOC" | Removed |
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

## 8. Visual system (light)

### 8.1 Colour tokens

| Token | Value | Role | Replaces (dark) |
|---|---|---|---|
| primary | #37017C | Primary buttons, send, links, selected labels, switch on, focus ring, section bars | #EE6D0B gradient |
| primary-hover | #4A1596 | Hover on primary, send, switch | - |
| primary-pressed | #2B0161 | Pressed primary | - |
| on-primary | #FFFFFF | Label on primary | #050505 |
| selected-fill | #E0D3F4 | Active nav, active rail item, pressed toggles, disabled primary fill | orange tint |
| tint | #F1EBFA | Secondary hover, segmented track, user bubble, icon tiles, menu row hover | rgba(238,109,11,.2) |
| hover | rgba(55,1,124,.06) | Hover on nav, icon and quiet buttons, counts | orange 16% |
| disabled-text | #6B5A8E | Disabled primary label | - |
| bg | #F7FAFE | Page background | #262A40 |
| surface | #FFFFFF | Header, cards, fields, menus, tooltips, toast | #262A40 / #32364F |
| side | #FBFAFE | Sidebar, chat panel | #191E31 |
| ink | #0D203A | Primary text | #FFFFFF |
| ink-2 / muted | #51607A | Secondary text, hints, placeholders, section labels | #C4C7D7 / #9C9FB2 |
| nav-text | #2A3A52 | Sidebar items at rest | - |
| line | #EEEBF5 | Dividers, sidebar, panel and header borders | #32364F |
| line-2 | #E5E1EE | Card, chip, menu borders, progress track | #484C63 |
| field-border | #9B80BE | Inputs, selects, search, composer, selected segment edge | - |
| soft-purple-line | #D5C8EE | Selected approval row border, agent outputs border, fleet hub outer ring | - |
| switch-off | #7C879B | Switch off | - |
| ok | #22663A | Success, Certified | #7CC076 |
| info | #2A3A52 | Info, Governed (slate, no longer blue) | #7FB0DC |
| warn | #B23A00 | Warning, Assisted, "Needs approval" | #E3A640 |
| bad | #A32626 (strong text #991B1B) | Error, Partial data | #EC7B7B |
| brand-orange | #FF5100 | Gradient first stop, Outputs hue on agent maps | - |

- Shadows: floating layers `0 2px .5rem rgba(13,32,58,.12)`, chat panel `0 0 1.25rem rgba(13,32,58,.08)`, card hover `0 8px 24px rgba(13,32,58,.12)`.
- Washes: table header rgba(251,250,254,.96), table row hover rgba(15,23,42,.04), skeleton shimmer rgba(15,23,42,.06).
- Focus ring, everywhere: 2px white gap + 4px primary ring, no outline. Bordered controls also switch their border to primary.
- Confidence pills: text in the status colour, fill at about 12%, border at about 30%, bold. Run pill uses agent purple #5A1FA8.

Agents and Cerebrum stages (light, replacing near-black dark stages):
- Stage bg #FBFAFE, text #0D203A, dim #51607A, line #E5E1EE, accent #2A3A52 (was #FF8A3D).
- Floating panel rgba(255,255,255,.78), tooltip rgba(255,255,255,.96).
- Agent hue #5A1FA8 (was #AB8CFF), agent ink #37017C.
- Map hues: Data #0284C7, Governance #E09A0A, Reasoning #5A1FA8, Outputs #FF5100, You #64748B, error #DC2626, success #15803D.

Make every value above a token. Nothing in light mode is orange except the gradient's first stop and the Outputs hue.

### 8.2 Typography

- UI and display: IBM Plex Sans, 300-700 (replaces Inter and Chakra Petch).
- Mono: IBM Plex Mono, 400-700 (replaces JetBrains Mono / system mono).
- Load only these two families.
- Mono is used for: keyboard hints, citation chips, `code` in answers, sources, report and data-gap notice, Sources trace labels, Cerebrum toolbar meta and stage labels, agent map labels, legend, run feed and playback.

Scale (relative to a 14px / 0.875rem base): Home greeting ~2.3x (centred, tight tracking); page titles ~1.6x, same on every page incl. Library and Agent detail (was 300-600 weight, now 700); Home subtitle ~1.15x; body, nav and buttons 1x; dense UI (search input, tables, menus, breadcrumb) ~0.93x; labels and chips ~0.86x; hints, counts and mono meta ~0.79x.

Weight hierarchy: titles, card heads, section and answer headings, report title and sections, pills, counts, selected chips, selected tabs, active nav and primary button labels are bold (700). Tabs at rest and secondary button labels 600.

### 8.3 Brand gradient

`#FF5100 -> #D13392 -> #9E77ED`, three even stops. Light only.

| Where | Direction | Shape |
|---|---|---|
| Under every page header | Left to right | Thin line (3px) along the bottom edge |
| Active sidebar item, active library rail item | Top to bottom | 3px bar on the left edge over selected-fill |
| Selected approval row | Top to bottom | 3px left bar over white |
| Active tab | Left to right | 3px underline |
| Agents fleet map hub | Top to bottom | Thin ring around the hub |

Removed: the orange button gradient on primary, send, selected segment and the K mark. All flat primary now.

Functional gradients that stay: skeleton shimmer, run scrubber fill (agent purple to slate), Cerebrum stage radial (white centre to #F7FAFE edge), agent map impulse trails. The light fleet map has no glow, vignette, stars or halos.

### 8.4 System standards

- **Control height: 32px** for every interactive control: buttons, icon buttons, chips, segmented controls, inputs, selects, search, send. (Was 28-34px.)
- **Radius scale:**

| Token | Value | Used for |
|---|---|---|
| radius-sm | 6px | Buttons, inputs, selects, search, segmented track, menu options, nav items |
| radius-md | 8-10px | Menus, popovers, tooltips, toast, search dropdown rows, send button (10px) |
| radius-card | 12px | Cards, answer and run cards, tiles, conversation and approval rows, prompt cards, panels, search dropdown |
| radius-composer | 20px | Chat composer |
| radius-pill | 16px / full | Chips, pills |

- User message bubble: tint fill, no border, rounded with a small tail corner (18/18/4/18).
- Composer: white, field-border, radius-composer, soft lift shadow.

### 8.5 Component states

| Component | Rest | Hover | Selected / pressed | Other |
|---|---|---|---|---|
| Primary button | primary fill + border, on-primary label 700 | primary-hover | primary-pressed | Disabled: selected-fill, disabled-text |
| Secondary button (Ask Kinetic, Open as report, New folder, Export) | surface, 1px primary border, primary label 600 | tint | Pressed: darker neutral wash | Disabled: 45% opacity |
| Quiet button | transparent, ink-2 | hover + ink | neutral wash | - |
| Send / stop | primary, white icon, 10px radius | primary-hover | - | - |
| Nav item | transparent, nav-text | hover + ink | selected-fill, gradient bar left, primary label and icon 700 | Recent search active: ink 600 |
| Filter chip | transparent, line-2 border, ink-2 600 | hover, faint primary border | bg fill, primary border, primary label 700, small primary dot before label | Delivery chips: white, primary border and label |
| Segmented | tint track | - | white segment, primary label 700, field-border inset + small shadow | Unselected: ink-2 |
| Tabs | ink-2 600 | ink | primary 700, gradient underline | - |
| Input, select, textarea, composer | white, field-border | - | Focus: primary border + focus ring | - |
| Custom select | 32px button, chevron | - | Open: chevron rotates; selected option shows check, 600 | Menu opens upward when no room below; option hover uses hover wash |
| Switch | off: switch-off | on: primary-hover | on: primary, white knob | - |
| Toggle icon button (History, feedback) | quiet | hover | selected-fill + primary icon | Thumbs given: primary icon on hover wash |
| Menus, popovers | surface, line-2, float shadow | row: tint + primary text | check on current | - |
| Tooltips | surface, line-2, float shadow | - | - | Agent map tooltip: near-white, slate border |
| Cards | surface, line-2, radius-card | Agent card: primary border + ring + card shadow | - | - |
| Tables | header wash, ink-2 600 labels, ink cells | row wash | - | - |
| Counts | hover wash, ink, 700 | - | - | - |

Small purple accents: context chip icon, answer-style icon, section heading bars, "ACTION" tag, "Browse prompt guide" and "All conversations" links.

## 9. Page by page (what changed)

**Home** - see 5.4. Prompt cards white, card radius, secondary text.

**Chat thread and answers** (`before-home-answer` / `after-home-answer`, `after-library-chat`)
- Centred on Home, answers use the full column. In the panel, answers and the action bar wrap to its width.
- Answer header: "Kinetic" + confidence pill, no logo. Section heading bars primary.
- Answer actions (Open as report, Create dashboard, Add to library, Subscribe, Pin) are secondary buttons. Run card K mark on primary.

**Sources, Report, Dashboard** (`before-sources` / `after-sources`)
- Open on Home beside the chat (5.5, 6). Sources: purple icon tile, summary bar in confidence colours, filter values as plain mono text. Trace in Cerebrum, Export PDF, Copy link are secondary buttons. "Cerebrum governed" badge uses ok.

**Analytical library** (`before-library-chat` / `after-library-chat`)
- Standard page title. Toolbar search gets more room. Panel context chip "Analytical library · All items".

**Search results** (`after-search`) - new page, see 5.6.

**Conversations** (`before-conversations` / `after-conversations`)
- Reached only from "All conversations". No panel, no Ask Kinetic. Rows and New chat go to Home (5.5).

**Cerebrum** (`before-cerebrum` / `after-cerebrum`)
- Stage follows the theme (light). Lobe hues (Cerebrum's own palette, not the purple palette): Grounding #0E9A8D, Governance #E09A0A, Agent #C2379B, Executable #2F5FD6.
- Toolbar: Group by segmented, Find uses the shared search field, View/Edit segmented, Reset and Full screen secondary. All 32px.
- Scope grouping: "Client" hemisphere.

**Agents** (`before-agents` / `after-agents`)
- New agent: primary.
- Fleet map, flat light:
  - Hub: white disc, brand-gradient ring, soft-purple outer ring, "KINETIC" in Plex Sans, counts in Plex Mono, running count in primary.
  - Agents: dot clusters in agent purple (paused grey), size grows with run count. Name plus mono sub line (primary running, red stopped/failed, ink-2 otherwise) incl. approval count. Labels on stage-coloured plates, flip above or below.
  - Links: curves in the agent hue, stronger when running (with an impulse), faint grey when paused, very faint spokes to stations.
  - Token ring on running agents: purple, amber from 70%, red from 90%. Stations: white discs, icon in station hue.
- Cards: tint icon tile with primary icon. Table: narrower description column.
- Approvals: selected row white with gradient left bar, soft-purple border, small shadow. Decided rows no longer faded.
- Agent detail: standard page title. Run panel translucent white, card radius. Speed control selected = white with ink text (was orange). Outputs border soft-purple. Notices in bad. Map core white with purple stroke.
- Agent settings: 32px inputs, custom select, primary switches, delivery chips per 8.5. Skill chips purple tint with primary text.

## 10. Acceptance checklist

Holds at any screen size.

Layout
- [ ] Sidebar, content, chat from left to right. Panel on the right, open by default on every module page, including modules not in the prototype.
- [ ] Home and Conversations never show the panel or Ask Kinetic.
- [ ] Centred chat column is fluid with a reading-width max; header search shares its edges.
- [ ] Panel width scales with the viewport between a readable min and a max that keeps content dominant.
- [ ] Narrow screens: sidebar and panel become overlays, canvas goes full screen. No horizontal scroll.
- [ ] Sidebar order per 5.1. No New chat, Search, Conversations, Pinned, Recent or History in it. Collapses to an icon rail and back.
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

Branding
- [ ] One logo and the client name, top left only. No "Ana" anywhere.

Visual
- [ ] Surfaces, text, lines, primary states and status colours match 8.1.
- [ ] Orange only in the gradient and the agent map Outputs hue.
- [ ] Every interactive control 32px tall. Radii per 8.4. Focus ring on every control.
- [ ] IBM Plex Sans and Mono only. Titles bold.
- [ ] Cerebrum stage light with a "Client" hemisphere. Fleet map flat light with the gradient hub. Agent settings use the custom select.

## 11. Screenshots

| Screen | Before | After |
|---|---|---|
| Home | `docs/before-home.png` | `docs/after-home.png` |
| Home with an answer (centred) | `docs/before-home-answer.png` | `docs/after-home-answer.png` |
| Home thread bar | - | `docs/after-home-thread-bar.png` |
| History on Home | - | `docs/after-history.png` |
| Sources (Home) | `docs/before-sources.png` | `docs/after-sources.png` |
| Analytical library with chat | `docs/before-library-chat.png` | `docs/after-library-chat.png` |
| Cerebrum | `docs/before-cerebrum.png` | `docs/after-cerebrum.png` |
| Agents | `docs/before-agents.png` | `docs/after-agents.png` |
| Conversations (no panel) | `docs/before-conversations.png` | `docs/after-conversations.png` |
| Report transition from Agents, frames 1-3 | - | `docs/after-report-transition-1.png`, `-2.png`, `-3.png` |
| Report from Agents (end state) | - | `docs/after-agents-report.png` |
| Search results | - | `docs/after-search.png` |
| Settings theme menu | - | `docs/after-settings-theme.png` |

Captured on a wide desktop viewport. Agent counts differ between shots (demo timers).

## 12. Out of scope and known issues

Out of scope:
- **Dark mode.** Follows separately. The Theme switch works but dark shows the old orange look. Ship light only.
- **Cerebrum colour options.** Separate exploration: https://antonmalashkevych.github.io/kinetic-pilot-light/cerebrum-options/. Keep the stage as in the prototype for now.

Known prototype issues (do not copy):
- Breadcrumb disappears at common laptop widths while the panel is open. Build should follow the collapse order in 5.2.
- Settings, Help and the logo are not reachable in the collapsed rail. Build should keep Settings and Help reachable.
- On narrow screens the prototype simply hides the sidebar. Build should provide an overlay menu (4.3).
- The page-context chip keeps the value set when the conversation started, also on Home and other pages.
- Cerebrum stage reloads after going to the canvas and back.
- Recent keeps only the current and previous conversation.
- Pre-existing: Cerebrum crumb overlaps the gesture hint; "Charges" station label touches the map legend.
- Logo ink (#0F172A) differs slightly from body ink (#0D203A). Use ink.

Mocked: account menu, Help, pinning, prompt guide, voice input, folders, library items, Table view on Conversations, grounding and provenance rows, Subscribe, Export PDF, live dashboard tiles, opening source data, non-graph Cerebrum tabs. All data is demo data.

## 13. Open questions for Anton

1. **Orange "for signals".** The request was to keep brand orange for signals. In the build orange survives only as the gradient's first stop and the Outputs hue on agent maps. The live dot, send, switches and selection dots are purple, warnings use #B23A00. Is this the intended reading?
2. **Ask Kinetic while the panel is open.** The header button stays visible and closes the panel when clicked. Intended, or should it hide or only open?

## Appendix - reading the prototype

- Light is the default theme. Dark is reachable but not part of this handoff.
- In the CSS, the purple light rules (blocks marked "PURPLE BLEND") are the final word over the earlier orange light rules.
- Ignore every "grey" variant rule. No UI reaches it.
- Tokens in the file are CSS custom properties prefixed `--k-` (app) and `--cb-` (Agents and Cerebrum). Some colours in section 8.1 are hard-coded there; make them tokens.
- All data is mocked demo data.
