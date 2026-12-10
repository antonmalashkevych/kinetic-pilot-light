# Kinetic - light theme, chat centred on Home, chat panel on the right - developer handoff

## 1. Purpose and sources

This document lists every user-visible change between the original Kinetic prototype and the new handoff prototype.
You should not need to diff the files. Every value below was read from the file or measured in headless Chrome at 1440 x 900.

- New prototype (visual source of truth): https://antonmalashkevych.github.io/kinetic-pilot-light/handoff/
- New file: `kinetic-pilot-light/handoff/index.html` (repo `antonmalashkevych/kinetic-pilot-light`). The live page is the same file.
- Baseline: `antonmalashkevych/Kinetic_UX_Flow-CHOC-`, commit `33fa04e`, `index.html` (dark theme, chat docked on the left, "Ask Ana" naming).
- Screenshots: `handoff/docs/` (before = baseline, after = new).

Rule: the prototype is the visual source of truth. This doc lists the changes. If the doc and the prototype disagree, ask Anton.

How the new file is built (so you read the right CSS):
- Light is the default (`<html data-theme="light">`). A script sets `data-variant="orange"` on load.
- The effective light rules are everything keyed on `:root[data-theme="light"]:not([data-variant="grey"])`. The blocks marked `PURPLE BLEND` and `PURPLE BLEND v2` are the final word and override the earlier orange blocks.
- Ignore every `[data-variant="grey"]` rule. There is no UI to reach that variant.
- All data in both files is mocked demo data.

## Changes in v2

What changed since the first handoff. Everything not listed here is the same.

- **Home is the chat.** Asking on Home shows the conversation centred, as the main column. The Home composer stays pinned under the thread. Answers use the full column width (48.25rem), not the 400px panel (4.3).
- **No panel on Home or Conversations.** The right panel is hidden on Home and on the Conversations page, always. On every other page it works as before: right, 400px, open by default (4.2).
- **Conversations open on Home.** Opening or starting a conversation from a list lands on Home with it centred: Conversations page rows and New chat, empty-Home history, the Home thread-bar History, and conversation rows in search results. Only rows in the panel's History view (on other pages) open in the panel (4.2).
- **No Ask Kinetic on Home or Conversations.** The header right slot is empty there. On other pages Ask Kinetic still toggles the panel (4.4).
- **Thread bar on Home.** A slim bar above the centred thread: conversation title, New chat, History. History opens the conversation list in the centre (4.3).
- **Home history.** "Pick up where you left off" is now the real history: Pinned, Recent, "All conversations" (4.3).
- **One conversation everywhere.** The same conversation shows centred on Home and in the panel on other pages (4.2).
- **Expand = continue on Home.** The panel Expand button goes to Home with the conversation centred. The separate expanded chat mode and its "Dock to panel" button are gone (4.2).
- **Animated canvas transition.** Open as report, Create dashboard and Sources from the panel on another page now animate into Home (chat centre + canvas right) in 350ms. Closing the canvas reverses it and returns to that page with the chat in the panel. Instant with reduced motion (4.7).
- Screenshots updated: `after-conversations`, `after-home`, `after-home-answer`, `after-history`, `after-library-chat`, `after-sources`. New: `after-home-thread-bar`, `after-report-transition-1..3`, `after-agents-report`.

## 2. Summary of changes

| Area | Before (baseline) | After (handoff) |
|---|---|---|
| Theme | Dark only | Light (purple) by default; dark reachable from Settings but not updated (section 12) |
| Chat panel position | Left of the page, closed by default | Right of the page, 400px, open by default on every page except Home and Conversations. Home shows the chat centred |
| Chat controls | New chat, Conversations, Pinned, Recent in the left sidebar | New chat and History in the chat panel header, and in the thread bar on Home; Pinned and Recent live in the History view and on empty Home |
| Left sidebar | Logo, New chat, Search, Conversations, Workspace (3), Pinned, Recent, foot with History/Help/Settings | Logo (Home link), Home, Workspace (3), Recent searches, foot with Help/Settings |
| Header | Ask Ana button + breadcrumb, left aligned | Breadcrumb left, global search middle, Ask Kinetic right (not on Home or Conversations) |
| Search | Sidebar item opening a Search page with a big field | Search field in every header, dropdown with recent searches, full results page |
| Settings | Mocked toast | Settings menu with Theme: Light / Dark |
| Sidebar collapse | Mocked toast | Works: folds to a 56px icon rail |
| Client logo | 3 places: sidebar, Home identity, every answer header | 1 place: sidebar top left |
| Client name | Sidebar, Home identity, hints, prototype bar, Cerebrum, filter values | Sidebar top left only |
| Naming | "Ask Ana", "Ana chat panel", "Ana prototype" | "Ask Kinetic", "Kinetic chat panel"; no Ana anywhere |
| Home | Logo + "Kinetic for CHOC", "What do you want to know?", long subtitle; thread opened full screen | Greeting ("Good afternoon, Anton"), "Ask anything about your data", history; the conversation shows centred on Home with a thread bar |
| Primary colour | Orange gradient #EE6D0B to #D35B00, black label | Solid deep purple #37017C, white label |
| Gradients | One orange button gradient | Brand gradient #FF5100 to #D13392 to #9E77ED: 3px header line plus selection bars |
| Fonts | Inter (UI), Chakra Petch (display), JetBrains Mono / system mono | IBM Plex Sans everywhere, IBM Plex Mono for mono |
| Control heights | Chips 28, icon buttons 30, segmented 30, agent inputs 34 | All 32 |
| Card radius | 8-10px | 12px; composer 20px |
| Prototype bar | 40px dark bar on top ("Ana prototype ...") | Removed; app starts at the top of the viewport |
| Selects | Native `<select>` in agent settings | Custom select (button + listbox menu) |
| Cerebrum stage | Always dark | Follows the theme: light stage |
| Agents fleet map | Glowing dark map | Flat light "constellation" map |

## 3. CPO requests and how each is addressed

### 3.1 Chat on the right, modules on the left
- Layout is now `sidebar | page | chat panel` (`#app > #sidebar, #stage > #page, #panel`). Baseline was `sidebar | panel | page`.
- The left sidebar holds only program modules (Home, Analytical library, Cerebrum, Agents) plus Recent searches.
- Exceptions: Home and Conversations. On Home the chat is the page itself, centred. Conversations is the chat list itself. The panel is hidden on both (4.3, 11).
- The rule for every module page, including ones not in this prototype (for example Superset and other Analytics modules): content in the centre, chat in the right panel, same header button, same panel behaviour and the same canvas transition (4.7).
- Chat controls moved into the chat panel header: New chat (+) and History. On Home they sit in the thread bar. Pinned and Recent moved into the History view and the empty Home.
- The panel is open by default on every page except Home and Conversations (`S.panelOpen:true`, shown only when `panelShown()`). Details in section 4.2.
- Screenshots: `docs/before-library-chat.png` / `docs/after-library-chat.png`, `docs/after-history.png`.

### 3.2 One client logo and client name, top left only
- Logo: only `.k-brand img` in the sidebar. Removed from the Home identity block and from every answer header (`.ahead`).
- Client name: only `.k-brand__client` ("CHOC") under "Kinetic", top left. Removed everywhere else (full list in section 5).

### 3.3 Purple light theme, brand orange kept for signals
- Primary is deep purple #37017C (buttons, links, selected labels, focus ring, send, switch on).
- Surfaces, text and lines follow the concept (table in section 6).
- Where orange remains in light mode (verified by scanning every rendered element on Home, Library, Agents, Approvals, Agent detail, Agent settings, Cerebrum):
  - the first stop of the brand gradient (header line, selection bars, tab underline, fleet hub ring);
  - the "Outputs" hue on the Agents maps (#FF5100, legend dot and canvas).
- Nothing else is orange. The live dot on Ask Kinetic, the send button, switches and selection dots are purple. See the open question in section 12.

### 3.4 Gradients
- One brand gradient: #FF5100 -> #D13392 -> #9E77ED, three even stops.
- Used for the 3px line under every page header and for the selection indicators. Exact usage in section 7.
- The old orange button gradient is gone in light.

### 3.5 Dark mode to match light
- Not in this handoff. It follows later as a separate handoff.
- The Theme switch exists in Settings and switches to the old dark look (orange accents, no header gradient line). Do not ship dark from this file.

## 4. Layout and navigation

### 4.1 Left sidebar

Width 236px (`--k-nav:14.75rem`), background #FBFAFE, right border 1px #EEEBF5. Item order, top to bottom:

1. Brand row: logo (22px tall) + "Kinetic" (15px/600) over "CHOC" (12px/500 uppercase, #51607A). The whole block is one button that goes to Home (`aria-label="Kinetic home"`). Collapse toggle on the right (32px icon button, `panel-left-close` / `panel-left-open`).
2. Home (house icon). New item.
3. Section label "Workspace".
4. Analytical library.
5. Cerebrum.
6. Agents.
7. Section "Recent searches": up to 5 recent queries, search icon, click reruns the search. Empty text: "Your searches show up here." Active when that query's results are on screen.
8. Foot (sticky, top border #EEEBF5): user button (avatar "AM", name, "$0.00 this month"), Help icon button, Settings icon button.

Removed from the sidebar: New chat button, Search item (with its ⌘K hint), Conversations item, Pinned section, Recent section, History icon in the foot.

Nav items: 39px tall, padding 9px 12px, radius 6px, text #2A3A52 14px. Active state in section 10.

Collapsed rail (toggle next to the logo):
- Width 56px (`3.5rem`), padding .5rem, transition width .18s (none with reduced motion).
- Shows: toggle, nav icons (centred, `title` tooltip = label), avatar.
- Hides: logo, brand name, labels, Recent searches, user name, Help and Settings. Section labels become a 1px line.

### 4.2 Chat panel (right)

- `#panel`, width 400px when open, 0 when closed, width transition .22s ease. Background #FBFAFE, left border 1px #EEEBF5 (no border when closed), shadow `0 0 1.25rem rgba(13,32,58,.08)`.
- Never shown on Home or Conversations (`panelShown()` = `S.panelOpen && !noPanelPage()`). On Home the conversation is centred (4.3). Conversations is the list of chats, so a panel there would duplicate it.
- Open by default on every other page. Stays open while you move between those pages.
- Header (`.panelhead`, 56px, padding 0 12px, bottom border #EEEBF5), in order:
  1. Chat icon (message-square, #37017C) + title: conversation title, or "Ask Kinetic" when empty. 13px/600, ellipsis.
  2. New chat (`plus`).
  3. History (`history`), a toggle. Pressed: background #E0D3F4, icon #37017C, `aria-pressed="true"`.
  4. Expand (`maximize-2`, title "Continue on Home").
  5. Close (`x`).
- History view (replaces the conversation inside the panel):
  - Bar: back arrow ("Back to conversation") + "History".
  - "Pinned" - "Pin a conversation to keep it here." (pinning is mocked).
  - "Recent" - current conversation (marked selected) and the previous one; "No conversations yet." when empty.
  - "All conversations" link (list icon, chevron, #37017C, 600) opens the Conversations page.
  - Opening a conversation here closes History and shows it in the panel. The user stays on their page. This is the only list that opens a conversation in the panel.
- Empty panel: composer (placeholder "Ask about this view, or anything in your revenue cycle"), "Grounded in your data and the RCM ontology", two prompt cards, and a removable page-context chip (for example "Analytical library · All items"). No chip on Search.
- With a conversation: thread + composer pinned at the bottom.
- Rule: opening or starting a conversation from any list lands on Home with that conversation centred. Applies to Conversations page rows and New chat (empty Home, composer focused), empty-Home history rows, the Home thread-bar History, and conversation rows in search results. Exception: rows in the panel's History view, above.
- One conversation everywhere: the conversation in the panel is the same one Home shows centred.
  - Panel -> Home (sidebar Home, logo or breadcrumb "Kinetic"): the conversation shows centred on Home.
  - Home -> another page: the conversation shows in the panel. If the panel was closed and a conversation exists, it opens.
- Expand = continue on Home: goes to Home with the conversation centred, breadcrumb "Kinetic / Home", Home active in the sidebar. There is no separate expanded mode and no "Dock to panel" button. To get the panel back, go to any other page.
- Open as report, Create dashboard, N sources and citation chips open the canvas (Report, Dashboard or Sources) on Home, beside the centred chat. From the panel this is animated (4.7). Close (x) on the canvas returns to the page you came from with the chat in the panel.
- Header button "Ask Kinetic" toggles the panel (section 4.4).
- Keyboard: ⌘J / Ctrl+J toggles the panel; on Home it focuses the Home composer instead, on Conversations it does nothing. Esc closes, in this order: the Settings menu, the feedback popover, the answer-style popover, then the panel (not on Home or Conversations).
- Screens 900px wide or less: sidebar hidden, panel `min(400px,88vw)`, canvas full screen (unchanged rule, now with `inset:0` since the prototype bar is gone).

### 4.3 Home

Home is the chat. The conversation is the centrepiece, in the centre. No right panel on Home.

- Breadcrumb "Kinetic / Home" (baseline showed "New chat"), also with a conversation running.
- Header right slot is empty (no Ask Kinetic). Search and breadcrumb keep their places.

Empty Home (`docs/after-home.png`), top to bottom:
- Title: greeting by local time ("Good morning" before 12:00, "Good afternoon" before 18:00, else "Good evening", then ", " and the user's first name).
- Subtitle "Ask anything about your data", composer, hint row, 6 prompt cards, "Browse prompt guide".
- "Pick up where you left off" is the history:
  - "Pinned" (12px, #51607A) - "Pin a conversation to keep it here." (13px, #51607A, pinning is mocked).
  - "Recent" - conversation rows (`.k-conv`: icon, title, status pill, time): the current conversation if any, then the previous one. Empty: "No conversations yet. Ask something."
  - "All conversations" link (list icon, chevron, 13px/600, #37017C) opens the Conversations page.
  - Clicking a row opens that conversation centred on Home. Same for the rows in the thread-bar History list.

Home with a conversation (`docs/after-home-answer.png`, `docs/after-home-thread-bar.png`):
- Sending from the Home composer or a prompt card shows the conversation centred, as the main column. Answers stream there.
- Column: max 51.25rem with 1.5rem side padding, so the content is 48.25rem wide, same edges as the header search. Answers use the full column width.
- Thread bar (`.hbar`) above the thread, inside the column: 48.25rem max, min height 40px, bottom border 1px #EEEBF5.
  - Message-square icon (#37017C) + conversation title (13px/600, #0D203A, ellipsis).
  - New chat (`plus`, 32px icon button): Home goes back to its empty state (greeting, composer, prompts, history). The conversation moves to Recent.
  - History (`history`, toggle, pressed #E0D3F4 / #37017C): shows the conversation list in the centre column (back arrow + "History", Pinned, Recent, All conversations; same content as the panel History). Back arrow or History again returns to the thread.
- The Home composer is pinned under the thread (`.chatfoot`), like a normal chat. Placeholder after an answer: "Ask a follow-up. Period, population and metrics carry over." It keeps focus.
- Canvas (Report, Dashboard, Sources) opens on the right, the chat stays centred in the remaining width. The thread keeps its scroll position. The canvas slides in from the right and the column glides to its new centre (4.7).
- Removed: logo + "Kinetic for / CHOC" identity block, "What do you want to know?", the two-sentence subtitle.

### 4.4 Header

- 56px, padding 0 24px, background #FFFFFF, bottom border #EEEBF5, `box-shadow 0 1px 0 #E5E1EE`, 3px brand gradient line on the bottom edge (section 7).
- Three-column grid: `minmax(0,1fr) | minmax(11rem,48.25rem) | minmax(max-content,1fr)`.
  - Left: breadcrumb "Kinetic / <page>" (13px, #51607A, current page #0D203A). "Kinetic" goes to Home.
  - Middle: search field (section 4.5). 48.25rem max is exactly the chat column, so the field has the same width and edges as the Home composer.
  - Right: "Ask Kinetic" button on every page except Home and Conversations. Empty on those two.
- Container rules (on the header's own width): Ask Kinetic label hidden below 1150px (icon only), ⌘J hint shown only at 1220px and up, whole breadcrumb hidden below 760px.
- Measured: at 1440 with the panel open the header is 804px wide, the breadcrumb column gets 0px and Ask Kinetic is icon-only. With the panel closed: columns 192 / 772 / 192, breadcrumb and label visible, ⌘J hint hidden. Home at 1440: breadcrumb and search visible, right slot empty.
- Ask Kinetic button: secondary style, message-square icon, or a 7px purple dot (#37017C, no glow) once a conversation exists. `title="Ask Kinetic (⌘J)"`.

### 4.5 Header search and results

- Field: 32px, radius 6px, white, border #9B80BE, search icon, placeholder "Search conversations, library and agents", "⌘K" hint on the right (11px, #51607A). Focus: border #37017C + focus ring.
- ⌘K / Ctrl+K focuses and selects the field (baseline opened the Search page).
- Dropdown on focus: below the field (6px gap), full field width, white, border #E5E1EE, radius 12px, shadow `0 10px 30px rgba(13,32,58,.12)`, padding 6px, max height 70vh. Rows 32px min, radius 8px, 13px; hover/focus background #F1EBFA, text #37017C.
  - With text: first row `Search for "<text>"` with "Enter" on the right.
  - "Recent searches" (history icon); the first shows "Back to results" when you are not on the results page.
  - "Try searching": denials by payer, A/R over 90 days, late charges, payer scorecard, cash vs goal.
  - Arrow Down moves into the list, Esc closes, click outside closes.
- Enter opens the results page and adds the query to recent searches (5 max, case-insensitive de-dup).
- The field shows the query only while its results are on screen.
- Results page (`docs/after-search.png`): breadcrumb "Search results", title `Results for "<q>"` + count, subtitle "Conversations, library items and agents.", chips "All (n)", "Conversations (n)", "Library (n)", "Agents (n)" (only groups with results), then grouped sections (h2 + count). Rows: icon, title, neutral kind badge, date.
  - Conversation row: starts a new chat with that question, centred on Home.
  - Agent row: opens the agent.
  - Library row: mocked.
  - No results: `No results for "<q>"` / "Check the spelling or try fewer words."
  - No query: "Search" / "Use the search field at the top of any page."
  - Content max width 51.25rem.

### 4.6 Settings menu and account

- Settings icon button in the sidebar foot opens a menu above it: header "THEME" (settings icon), options "Light" and "Dark" with a check on the current one (`role="menuitemradio"`).
- Choosing a theme applies it at once, saves it to `localStorage['kinetic-theme']` and closes the menu. `?theme=light|dark` in the URL also works.
- Esc closes the menu and returns focus to the Settings button. Click outside closes it.
- Menu: 13rem wide, right-aligned to the Settings button, opens above it, fully inside the viewport. Screenshot: `docs/after-settings-theme.png`.
- User/account button, Help: unchanged, still mocked toasts.

### 4.7 Canvas transitions

Where the combined view lives: Home (centred chat + canvas right). The canvas only exists on Home. Leaving Home through the sidebar closes it.

From the panel on another page (for example Agents), Open as report / Create dashboard / Sources:
1. The page content slides 48px left and fades out.
2. The chat slides from the panel position into the centre column.
3. The canvas slides in from the right (`translateX(100%)` to 0) into the right slot.
- All three run together: 350ms, ease-out `cubic-bezier(.2,.8,.2,1)`. Frames: `docs/after-report-transition-1.png` to `-3.png`. End state: `docs/after-agents-report.png`.
- The page lands on Home: breadcrumb "Kinetic / Home", Home active in the sidebar.

Closing the canvas (x) when it was opened from another page reverses it, same duration and easing:
- Canvas slides out to the right, the chat slides from the centre back into the panel, the page content comes back in from 48px left with a fade.
- You land on the page you came from (`S.returnPage`) with the panel open.
- Toggling Sources off with its own button counts as closing.

On Home (canvas opened from the centred chat):
- Canvas slides in from the right, the chat column glides from its old centre to the new one. Closing reverses it. No scroll jump.
- Switching between Report, Dashboard and Sources while one is open: no animation.

How it is built (FLIP):
- Measure the first position (panel left edge, or thread left edge), change state and render once, measure the last position, then animate only `transform` and `opacity` from first to last with the Web Animations API. No width animations.
- The old page is lifted into an absolutely positioned layer (`.k-ghost`) for the exit, then removed. The panel width transition is switched off during the change, so there is no layout flash.
- Renders that arrive during the 350ms (for example a streaming answer) wait and run once the transition ends.
- `prefers-reduced-motion: reduce`: no animation, the layout changes instantly.

## 5. Branding and naming

Logo:
- One logo only: sidebar brand row, 22px tall.
- In light mode it is recoloured to ink with an SVG filter (`#logoInk`, colour matrix to #0F172A).
- Hidden in the collapsed rail.

Client name ("CHOC") only in `.k-brand__client`, top left. Removed or replaced:

| Place | Before | After |
|---|---|---|
| Home identity | Logo + "Kinetic for CHOC" | Removed |
| Composer hint (Home) | "Grounded in **CHOC** data and the RCM ontology" | "Grounded in your data and the RCM ontology" |
| Panel empty state note | "Grounded in CHOC data and the RCM ontology" | "Grounded in your data and the RCM ontology" |
| Answer header | Logo + "Kinetic" | "Kinetic" only |
| Prototype bar | "Kinetic · CHOC replica with the unified chat UX" | Bar removed |
| Cerebrum, Group by Scope | Hemisphere "CHOC" | "Client" (sub "learned · this client" unchanged) |
| Cerebrum node names | Suffix "· CHOC" | Suffix "· current" |
| Source filter value (cash answer) | Entity "CHOC consolidated" | "Consolidated" |

Ana to Kinetic:

| Place | Before | After |
|---|---|---|
| Header button | "Ask Ana ⌘J" (`#askanaBtn`) | "Ask Kinetic ⌘J" (`#askkineticBtn`) |
| Panel title when empty | "Ask Ana" | "Ask Kinetic" |
| Panel aria-label | "Ana chat panel" | "Kinetic chat panel" |
| New agent toast | "Ask Ana in Exploratory mode, ..." | "Ask Kinetic in Exploratory mode, ..." |
| Page title | "Ana Unified Chat Prototype" | "Kinetic - pilot light version - handoff" |
| Prototype bar | "Ana prototype", "Option 1 · Ana-first", "Ask Ana anywhere" | Removed |

Answer and run headers already said "Kinetic" and are unchanged.

## 6. Colour tokens (light)

Effective values after all overrides, read with `getComputedStyle` on `:root`. "Before" is the baseline (dark) value it replaces.

### 6.1 Core tokens

| Token | Light value | Used for | Before (dark) |
|---|---|---|---|
| `--k-bg` | #F7FAFE | Page background | #262a40 |
| `--k-surface` | #FFFFFF | Header, cards, fields, secondary buttons | #262a40 |
| `--k-side` | #FBFAFE | Sidebar, chat panel, segmented track fallback | #191e31 |
| `--k-raised` | #FFFFFF | Popovers, tooltips, avatar, toast | #32364f |
| `--k-pop` | #FFFFFF | Answer-style and Settings popover | #2b3047 (hard-coded) |
| `--k-ink` | #0D203A | Primary text | #ffffff |
| `--k-ink-2` | #51607A | Secondary text | #c4c7d7 |
| `--k-muted` | #51607A | Hints, placeholders, section labels | #9c9fb2 |
| `--k-line` | #EEEBF5 | Dividers, panel and sidebar borders | #32364f |
| `--k-line-2` | #E5E1EE | Card, chip and menu borders | #484c63 |
| `--k-track` | #E5E1EE | Run progress track | #3a3f55 |
| `--k-track-d` | #51607A | Run progress done, scrollbar hover | #565b73 |
| `--k-accent` | #37017C | Primary purple: accents, section bars | #ee6d0b |
| `--k-accent-ink` | #37017C | Purple text and links | #ff8d40 |
| `--k-accent-soft` | #F1EBFA | Tint: icon tiles, user bubble, dropdown hover | rgba(238,109,11,.2) |
| `--k-hover` | rgba(55,1,124,.06) | Hover on nav, icon buttons | rgba(255,141,64,.16) |
| `--k-hover-neutral` | rgba(55,1,124,.06) | Hover on quiet buttons, counts | #484c63 |
| `--k-hv-border` | #37017C | Card hover border | rgba(255,141,64,.6) |
| `--k-hv-ring` | rgba(55,1,124,.12) | Card hover ring | rgba(255,141,64,.15) |
| `--k-grad` | #37017C (flat) | Primary fill, K mark | linear-gradient(180deg,#EE6D0B 19%,#D35B00 100%) |
| `--k-on-grad` | #FFFFFF | Text on primary | #050505 |
| `--k-ok` | #22663A | Success, Certified | #7cc076 |
| `--k-warn` | #B23A00 | Warning, Assisted, "Needs approval" | #e3a640 |
| `--k-bad` / `--k-bad-ink` | #A32626 | Error, Partial data | #ec7b7b / #ff8a8a |
| `--k-bad-ink-2` | #991B1B | Error text, strong | #ffb4b4 |
| `--k-info` | #2A3A52 | Info, Governed | #7fb0dc |
| `--k-shadow-float` | 0 2px .5rem rgba(13,32,58,.12) | Popovers, menus, tooltips, toast | 0 2px .5rem rgba(0,0,0,.5) |
| `--k-shadow-panel` | 0 0 1.25rem rgba(13,32,58,.08) | Chat panel | 0 0 1.25rem rgba(0,0,0,.25) |
| `--k-card-sh` | rgba(13,32,58,.12) | Card hover shadow | rgba(0,0,0,.25) |
| `--k-th` | rgba(251,250,254,.96) | Table header | rgba(25,30,49,.5) |
| `--k-wash-s` | rgba(15,23,42,.04) | Table row hover | rgba(255,255,255,.025) |
| `--k-wash` | rgba(15,23,42,.08) | Washes | rgba(255,255,255,.1) |
| `--k-shine` | rgba(15,23,42,.06) | Skeleton shimmer band | rgba(255,255,255,.07) |
| `--k-barbg` | rgba(255,255,255,.94) | Floating bars | rgba(38,42,64,.96) |
| `--k-knob-shadow` | 0 1px 4px rgba(15,23,42,.3) | Slider knob | 0 1px 4px rgba(0,0,0,.45) |
| `--k-r` | .5rem | Base radius (unchanged) | .5rem |

### 6.2 Fixed colours used by the light rules (not tokens in the file; make them tokens)

| Value | Role | Where |
|---|---|---|
| #37017C | Primary | Primary button, send, switch on, selected chip/tab/segment label, links, focus ring |
| #4A1596 | Primary hover | Primary button, New chat, send, switch on |
| #2B0161 | Primary pressed | Primary button |
| #E0D3F4 | Selected fill | Active nav item, library rail, History toggle; disabled primary fill |
| #6B5A8E | Disabled text | Disabled primary label |
| #F1EBFA | Tint | Secondary hover, segmented track, user bubble, icon tiles |
| #9B80BE | Field border | Search, selects, inputs, textareas, composer; selected segment inset |
| #D5C8EE | Soft purple line | Selected approval row border, agent outputs border, fleet hub outer ring |
| #2A3A52 | Nav text | Sidebar items (default) |
| #7C879B | Switch off | `.swt:not(.on)` |
| #FFFFFF | Focus ring gap | 2px white gap inside the 4px purple ring |
| #FF5100 | Brand orange | Gradient first stop; Outputs hue on agent maps |
| #D13392, #9E77ED | Gradient stops | Section 7 |

### 6.3 Status and confidence

- Confidence tiers: Certified `--k-ok` #22663A, Governed `--k-info` #2A3A52, Assisted `--k-warn` #B23A00, Partial data `--k-bad` #A32626.
- Before: green #7cc076, blue #7fb0dc, amber #e3a640, red #ec7b7b. Governed is no longer blue (slate), Assisted is now a dark orange-red.
- Agent pills: text in the status colour, background at 12% (run 14%), border at 30% (run 40%), weight 700. Run pill uses `--cb-agent` #5A1FA8.

### 6.4 Agents and Cerebrum tokens (light)

| Token | Light | Before (dark) |
|---|---|---|
| `--cb-bg` | #FBFAFE | #07080f |
| `--cb-fg` | #0D203A | #e8ebf5 |
| `--cb-dim`, `--cb-mute` | #51607A | #8d94ad, #5b6179 |
| `--cb-line` | #E5E1EE | rgba(140,150,190,.18) |
| `--cb-panel` | rgba(255,255,255,.78) | #0c0e18 |
| `--cb-tip` | rgba(255,255,255,.96) | rgba(12,14,24,.94) |
| `--cb-tip-shadow` | 0 8px 24px rgba(15,23,42,.18) | 0 8px 24px rgba(0,0,0,.5) |
| `--cb-agent` | #5A1FA8 | #ab8cff |
| `--cb-agent-ink` | #37017C | #d9ccff |
| `--cb-accent` | #2A3A52 | #ff8a3d |
| `--cb-inset` | inset 0 0 60px rgba(15,23,42,.08) | inset 0 0 60px rgba(0,0,0,.6) |

Agent map canvas hues (light): Data #0284C7, Governance #E09A0A, Reasoning #5A1FA8, Outputs #FF5100, You #64748B, accent #37017C, error #DC2626, success #15803D.
Before (dark): Data #5AA9FF, Governance #FFC45A, Reasoning #AB8CFF, Outputs #FF8C46, accent #FF8A3D.

## 7. Gradients

Brand gradient (light only): `#FF5100 -> #D13392 -> #9E77ED`, three stops at even spacing (no explicit positions).

| Where | Direction | Geometry |
|---|---|---|
| Line under every page header (`.k-head::after`), including Cerebrum and Home with a conversation | 90deg, left to right | 3px tall, full header width, bottom -1px |
| Active sidebar item | 180deg, top to bottom | 3px bar on the left edge, full item height, over #E0D3F4 |
| Active library rail item | 180deg | Same 3px left bar over #E0D3F4 |
| Active tab (`.k-tab.on`) | 90deg | 3px bottom border via `border-image ... 1` |
| Selected approval row | 180deg | 3px left bar over #FFFFFF |
| Agents fleet map hub | Vertical (top orange, middle magenta, bottom violet) | 2px ring around the 44px "KINETIC" hub (canvas) |

Removed in light: the orange button gradient `linear-gradient(180deg,#EE6D0B 19%,#D35B00 100%)` on primary buttons, send, selected segment and the K mark. Light uses flat #37017C.

Functional gradients that stay (not brand):
- Skeleton shimmer on run placeholders: 115deg, transparent 40% -> `--k-shine` 50% -> transparent 60%.
- Agent run scrubber fill: 90deg, `--cb-agent` #5A1FA8 -> `--cb-accent` #2A3A52.
- Cerebrum stage background (canvas radial): #FFFFFF centre -> #FBFAFE at 45% -> #F7FAFE edge.
- Cerebrum layer scrim and top scrim (stage internals, unchanged).
- Agent map impulse trails: agent hue from 0 to .9 alpha along the path.
- The light fleet map has no vignette, aura, stars or halos (flat #FBFAFE). Those stay in dark only.

## 8. Typography

- UI font: `"IBM Plex Sans"`, weights 300-700 (was Inter, with Source Sans 3 fallback).
- Display font (agents and Cerebrum labels): IBM Plex Sans (was Chakra Petch).
- Mono: `"IBM Plex Mono"`, weights 400-700 (was system mono / JetBrains Mono).
- Google Fonts load: IBM Plex Sans 300;400;500;600;700 and IBM Plex Mono 400;500;600;700. Inter, Chakra Petch and JetBrains Mono are no longer loaded.

Mono is still used for: keyboard hints (`kbd`), citation chips, `code` in answers, sources, report and the data-gap notice, the Sources trace labels, Cerebrum toolbar meta and labels ("GROUP BY", counts), Cerebrum stage labels, agent map labels and sub lines, the map legend, run feed and playback.

Size and weight changes (light):

| Element | Before | After |
|---|---|---|
| Home title | 28px / 300, left | 32px / 700, centred, letter-spacing -.01em, line-height 1.2, margin 0 0 .625rem, #0D203A |
| Home subtitle | 14px, left, #9c9fb2 | 16px, centred, margin 0 0 1.75rem, #51607A |
| Analytical library page title | 24px / 300 (`.k-h1-light`) | 22px / 700 (standard `.k-h1`) |
| Page titles (`.k-h1`) | 22px / 600 | 22px / 700 |
| Agent detail title | 24px / 300 | 22px / 700, letter-spacing -.015em |
| Card heads, section headings, answer headings, report title and sections, approval detail h2 | 600 | 700 |
| Pills, counts, selected chip | 600 | 700 |
| Tabs | 400, selected 600, 2px underline | 600, selected 700, 3px underline, padding-bottom 7px |
| Active nav item | 600 | 700 |
| Primary button label | 600 | 700 |
| Search field input text | 14px | 13px |

## 9. Sizing and shape

Control heights (all 32px now):

| Control | Before | After |
|---|---|---|
| Filter chips (`.k-chip`) | 28px, radius 16 | 32px, radius 16 |
| Agent delivery chips (`.ae-dchip`) | 30px, radius 15 | 32px, radius 16 |
| Icon buttons (`.k-iconbtn`) | 30 x 30 | 32 x 32, `inline-grid` |
| Segmented control (`.k-seg`) | 30px | 32px; buttons stretch to 26px inside, padding 0 10px |
| Agent settings inputs (`.ae-in`) | 34px | 32px, padding 0 10px |
| Agent settings selects | Native, 29px | Custom select button 32px |
| Buttons (`.k-btn`), search, select, send, mic | 32px | 32px (unchanged) |

Radii:

| Element | Before | After |
|---|---|---|
| Search field, `.k-select` | 4px | 6px |
| Cards, agent cards, answer and run cards, tiles, conversation rows, approval rows, prompt cards, report source box, activity cards, settings sections, approval detail, agent panels, Sources summary and items | 8-10px | 12px |
| Composer | 8px, padding 12px 12px 10px | 20px, padding 14px 14px 12px, shadow 0 10px 30px rgba(13,32,58,.07) |
| Send button | 6px | 10px |
| User message bubble | .5rem .5rem 2px .5rem, bordered | 18px 18px 4px 18px, no border, #F1EBFA |
| Header search dropdown | n/a | 12px, rows 8px |

Other size and spacing changes:
- Prototype bar (40px) removed; `#app` is now 100% tall.
- Library toolbar search: flex-basis 13.75rem -> 17.5rem.
- Cerebrum Find: now the shared search field with icon (`label.k-search`), flex 1 1 11rem, max width 23rem.
- Agents table description column: max width 28rem -> 16rem.
- Agents fleet map height: 440px -> 488px (light only).

## 10. Component states (light)

Focus ring, everywhere: `box-shadow: 0 0 0 2px #FFFFFF, 0 0 0 4px #37017C`, no outline. Bordered controls also switch their border to #37017C.

Primary button (`.k-btn--primary`, also the panel New chat style):
- Rest: background #37017C, 1px border #37017C, label #FFFFFF 700, no shadow.
- Hover: #4A1596 (fill and border). Pressed: #2B0161.
- Disabled: background and border #E0D3F4, label #6B5A8E, opacity 1.

Secondary button (`.k-btn`, for example New folder, Ask Kinetic, Open as report):
- Rest: #FFFFFF, 1px border #37017C, label #37017C 600 13px, 32px, padding 0 14px, radius 6px.
- Hover: background #F1EBFA. Pressed: background rgba(15,23,42,.10), border rgba(30,41,59,.55). Disabled: opacity .45.

Quiet button: transparent, #51607A; hover rgba(55,1,124,.06) + ink; pressed rgba(15,23,42,.10).

Send / stop: 32 x 32, #37017C, white icon, radius 10px; hover #4A1596.

Sidebar nav item:
- Rest: transparent, #2A3A52. Hover: rgba(55,1,124,.06), ink.
- Active: background #E0D3F4 plus the 3px gradient bar on the left, label and icon #37017C, 700, no shadow. Keyboard hint inside turns #37017C.
- Recent search link active: #0D203A, 600.

Library rail item active: same as the active nav item (31px tall).

Filter chips:
- Rest: transparent, 1px #E5E1EE, #51607A 12px/600.
- Hover: rgba(55,1,124,.06), border rgba(55,1,124,.40), ink.
- Selected: background #F7FAFE, border #37017C, label #37017C 700, 8px #37017C dot before the label (6px gap).

Delivery chips (agent settings) selected: #FFFFFF, border #37017C, label and icon #37017C.

Segmented control:
- Track: #F1EBFA, 1px #E5E1EE, radius 6px, padding 2px.
- Selected: #FFFFFF, label and icon #37017C 700, `inset 0 0 0 1px #9B80BE, 0 1px 3px rgba(13,32,58,.12)`.
- Unselected: transparent, #51607A.

Tabs: #51607A 600; hover #0D203A; selected #37017C 700 with the 3px gradient underline.

Inputs, selects, textareas, composer: #FFFFFF, 1px #9B80BE, radius 6px (composer 20px). Focus: border #37017C + focus ring.

Custom select (agent settings): button 32px, chevron rotates when open. Menu: #FFFFFF, 1px #E5E1EE, radius 8px, padding 4px, `--k-shadow-float`, opens upward when there is no room below. Options 31px, radius 6px; hover and keyboard-active rgba(55,1,124,.06) + #0D203A; selected shows a check and 600.

Switch: on #37017C (hover #4A1596), knob #FFFFFF; off #7C879B.

Menus and popovers (answer style, Settings): #FFFFFF, 1px #E5E1EE, radius 10px, padding 10px, `--k-shadow-float`.

Tooltips (confidence, citation, feedback): `--k-raised` #FFFFFF, 1px #E5E1EE, radius 10px (feedback 12px), `--k-shadow-float`. Agent map tooltip: rgba(255,255,255,.96), border rgba(30,41,59,.22), shadow 0 8px 24px rgba(15,23,42,.18).

Toggled icon buttons: History pressed (panel and Home thread bar) #E0D3F4 / #37017C. Thumbs up/down given: icon #37017C on rgba(55,1,124,.06).

Context chip in the composer: icon #37017C. Answer-style button icon #37017C.

Tables: header rgba(251,250,254,.96), #51607A 12px/600; cells #0D203A 13px; row hover rgba(15,23,42,.04).

Counts (`.k-count`): rgba(55,1,124,.06), #0D203A, 11px/700.

Cards: #FFFFFF, 1px #E5E1EE, radius 12px. Agent card hover: border #37017C, `0 0 0 1px rgba(55,1,124,.12), 0 8px 24px rgba(13,32,58,.12)`.

Toast: #FFFFFF, 1px #E5E1EE, radius 8px, `--k-shadow-float`.

## 11. Page by page (only what changed)

### Home
`docs/before-home.png` / `docs/after-home.png`, `docs/after-home-answer.png`, `docs/after-home-thread-bar.png`, `docs/after-history.png`
- See 4.3. Active nav item "Home". No chat panel, no Ask Kinetic.
- Prompt cards white, radius 12px, border #E5E1EE, text #51607A. "Browse prompt guide" link #37017C.
- "Pick up where you left off": Pinned, Recent (conversation rows), "All conversations".
- With a conversation: thread bar + centred thread + pinned composer.

### Chat thread and answer card
`docs/before-home-answer.png` / `docs/after-home-answer.png`
- On Home the thread is centred and answers use the full 48.25rem column; the action bar fits on one or two rows.
- On other pages the thread lives in the right panel (400px). Answer text wraps to the panel width; the action bar wraps to three rows (`docs/after-library-chat.png`).
- Answer header: "Kinetic" + confidence pill, no logo.
- Section headings ("Derivation", "Operands") keep the 3px bar on the left, now #37017C.
- Action buttons (Open as report, Create dashboard, Add to library, Subscribe, Pin) use the secondary style.
- Run card: "K" mark on #37017C; done progress segments #51607A on track #E5E1EE.
- User bubble: #F1EBFA, no border, radius 18px 18px 4px 18px.
- Follow-up rows unchanged; "ACTION" tag #37017C.

### Sources pane
`docs/before-sources.png` / `docs/after-sources.png`
- Opens on Home beside the centred conversation, as in 4.2 and 4.7.
- Sources icon tile purple; summary bar segments: Certified #22663A, Governed #2A3A52. "Trace in Cerebrum" is a secondary button.
- Summary card and items radius 12px. Filter `code` values sit on #FFFFFF (`--k-raised`), so they read as plain mono text.

### Canvas (Report, Dashboard)
- Same trigger and placement as Sources. From another page it animates in (4.7, `docs/after-report-transition-1..3.png`, `docs/after-agents-report.png`). Export PDF and Copy link are secondary buttons. "Cerebrum governed" badge uses `--k-ok`. Report title and sections 700. No other changes found.

### Analytical library
`docs/before-library-chat.png` / `docs/after-library-chat.png`
- Title is the standard 22px/700 page title (was 24px/300).
- Toolbar search 17.5rem basis. Chips and segmented control per section 10.
- Opening the chat adds the context chip "Analytical library · All items".

### Search results
`docs/after-search.png`. New page, see 4.5. The old Search page (big 40px field, "Type to search" empty state) is gone.

### Conversations
`docs/before-conversations.png` / `docs/after-conversations.png`
- No longer in the sidebar. Reached from "All conversations" (empty Home, Home thread-bar History, panel History).
- No chat panel and no Ask Kinetic on this page: it is the chat list itself.
- Clicking a row goes to Home with that conversation centred (thread bar as on Home).
- New chat (primary) goes to Home in its empty state, composer focused.
- Layout unchanged otherwise. Rows radius 12px.

### Cerebrum
`docs/before-cerebrum.png` / `docs/after-cerebrum.png`
- Page chrome uses the new surfaces: page #F7FAFE, header #FFFFFF.
- Stage follows the theme. Light stage: radial #FFFFFF -> #FBFAFE -> #F7FAFE. Lobe hues Grounding #0E9A8D, Governance #E09A0A, Agent #C2379B, Executable #2F5FD6. Stage text #0F172A. These lobe hues are Cerebrum's own light palette and are not part of this handoff's purple palette (section 12).
- Toolbar: Group by is a segmented control, Find is the shared search field, View/Edit segmented, Reset and Full screen are secondary buttons. All 32px.
- Scope grouping labels the client hemisphere "Client".

### Agents
`docs/before-agents.png` / `docs/after-agents.png`
- New agent: primary purple.
- Fleet map (light), on #FBFAFE with no glow:
  - Hub: white circle r=44, 2px brand-gradient ring, outer ring #D5C8EE, "KINETIC" IBM Plex Sans 600 13px #0D203A, letter-spacing 2px. Counts under it in 11px Plex Mono #51607A, running count #37017C.
  - Agents: dot clusters on a 6px grid in #5A1FA8 (paused #94A3B8), size grows with run count. Name 600 12px #0D203A, sub line 11px mono (#37017C running, #B91C1C stopped or failed, #51607A otherwise). The sub line includes the approval count. Labels sit on plates of the stage colour and flip above or below the node.
  - Links: curved lines in the agent hue (alpha .38, .6 when running), paused rgba(100,116,139,.22), spokes to stations rgba(30,41,59,.07). Running links carry an impulse.
  - Token ring on running agents: purple base ring, progress arc purple, amber from 70%, red from 90%.
  - Stations: white discs with the station icon in the station hue.
- Cards: white, radius 12px, icon tile #F1EBFA with #37017C icon. Pills per 6.3.
- Table view: header and hover per section 10; description column max 16rem.
- Approvals: selected row = white with 3px gradient left bar, border #D5C8EE, shadow 0 1px 3px rgba(13,32,58,.12). Decided rows are no longer faded (opacity 1).
- Agent detail: title 22px/700. Run panel radius 12px, rgba(255,255,255,.78), border #E5E1EE. Speed control selected = white with inset #E5E1EE and ink text (was orange tint). Outputs border #D5C8EE. Notice text #A32626. Agent map core is white with a purple stroke.
- Agent settings: inputs 32px, custom select, switches and delivery chips per section 10. Skill chips purple tint (rgba(90,31,168,.14), text #37017C).

## 12. Out of scope and known issues

Out of scope:
- **Dark mode.** Follows in a separate handoff. The Theme switch in Settings works, but dark still shows the old orange look and no header gradient line. Ship light only from this handoff.
- **Cerebrum colour options.** A separate exploration, not part of this handoff: https://antonmalashkevych.github.io/kinetic-pilot-light/cerebrum-options/. Keep the Cerebrum stage as in the prototype for now.

Known issues and limits in the prototype:
- **Breadcrumb hidden while the chat panel is open** at common widths (the header search takes the middle column, see 4.4). Measured at 1440 and 1280.
- **Settings and Help are not reachable when the sidebar is collapsed** (the foot tools are hidden in the rail).
- **The logo is hidden in the collapsed rail.**
- Mocked: account menu, Help, pinning, prompt guide, voice input, folders, library items, Table view on Conversations, grounding and provenance rows, Subscribe, Export PDF, live dashboard tiles, opening source data, non-graph Cerebrum tabs.
- The Ask Kinetic header button stays visible while the panel is open (icon only at 1440) and closes the panel when clicked. Confirm with Anton if that is intended. It is not shown on Home.
- The page-context chip in the composer stays as set when the conversation started, also on Home and on other pages (for example "Agents" on Home after Open as report from Agents).
- Going from Cerebrum to the canvas and back reloads the Cerebrum stage (it shows its loading state again).
- Recent keeps the current and the previous conversation only (mocked).
- Pre-existing in both files, unchanged: on the Cerebrum stage the "Cerebrum" crumb overlaps the gesture hint line; on the fleet map the "Charges" station label touches the legend.
- Logo ink filter is #0F172A while body ink is #0D203A (tiny mismatch).

Open question for Anton:
- The CPO asked to keep brand orange "for signals". In the build, orange only survives as the gradient's first stop and the Outputs hue on agent maps. The live dot, send, switches and selection dots are all purple, and warnings use #B23A00. Confirm this is the intended reading.

## 13. Acceptance checklist

Layout
- [ ] Order is sidebar | page | chat panel. The panel is on the right, 400px, open by default on every module page (everything except Home and Conversations), including modules not in the prototype.
- [ ] Home and Conversations never show the panel or Ask Kinetic.
- [ ] Sidebar items, in order: brand (Home link) + collapse toggle, Home, "Workspace", Analytical library, Cerebrum, Agents, "Recent searches", foot (user, Help, Settings).
- [ ] No New chat, Search, Conversations, Pinned or Recent in the sidebar. No History icon in the foot.
- [ ] Collapse toggle folds the sidebar to a 56px rail and back.
- [ ] No prototype bar; the app starts at the top of the viewport.

Chat panel
- [ ] Header order: icon + title ("Ask Kinetic" when empty), New chat, History (toggle), Expand, Close.
- [ ] History view: back arrow, Pinned, Recent, "All conversations" link to the Conversations page.
- [ ] The empty panel shows composer, grounding note, two prompts and the page-context chip.
- [ ] Expand goes to Home with the conversation centred. No "Dock to panel" anywhere.
- [ ] Rows in the panel's History view (on other pages) open in the panel.
- [ ] Every other conversation list opens centred on Home: Conversations rows, empty-Home history, Home thread-bar History, search result conversation rows.
- [ ] New chat on Conversations goes to empty Home with the composer focused.
- [ ] One conversation: Home -> Agents -> Home keeps the same conversation, centred on Home and in the panel on Agents.
- [ ] ⌘J / Ctrl+J toggles the panel (on Home it focuses the composer); Esc closes it.

Home chat
- [ ] Asking on Home (composer or prompt card) shows the conversation centred; the composer is pinned under it.
- [ ] Answers use the full 48.25rem column.
- [ ] Thread bar: title, New chat (back to empty Home), History (list in the centre).
- [ ] Empty Home: "Pick up where you left off" with Pinned, Recent and "All conversations".

Canvas
- [ ] Report, Dashboard and Sources open on Home beside the centred chat.
- [ ] From the panel on another page: page content out left, chat panel to centre, canvas in from the right, together, 350ms ease-out, transform and opacity only.
- [ ] Closing the canvas reverses it and returns to that page with the chat in the panel.
- [ ] On Home the canvas opens without a scroll jump.
- [ ] With `prefers-reduced-motion: reduce` all of the above is instant.

Header and search
- [ ] Header: breadcrumb left, search middle (max 48.25rem, same edges as the Home composer), Ask Kinetic right. No Ask Kinetic on Home.
- [ ] 3px gradient line #FF5100 -> #D13392 -> #9E77ED under every header.
- [ ] ⌘K / Ctrl+K focuses the header search. The dropdown shows Search for, Recent searches, Try searching.
- [ ] Enter opens the results page with chips per group and grouped rows; the query appears under Recent searches in the sidebar.

Settings
- [ ] Settings opens a menu above the button with Theme: Light / Dark and a check on the current one, fully visible inside the viewport.
- [ ] The choice persists across reloads.

Branding and naming
- [ ] Exactly one logo in the UI (sidebar top left), ink-coloured in light.
- [ ] The client name appears only under "Kinetic" top left. None in Home, hints, answer headers, Cerebrum labels, node names or filter values.
- [ ] No "Ana" anywhere; the button reads "Ask Kinetic".

Colour and shape
- [ ] Page #F7FAFE, sidebar and panel #FBFAFE, header and cards #FFFFFF, text #0D203A / #51607A, lines #EEEBF5 / #E5E1EE.
- [ ] Primary button #37017C with white 700 label; hover #4A1596; pressed #2B0161; disabled #E0D3F4 / #6B5A8E.
- [ ] Secondary button white with #37017C border and label; hover #F1EBFA.
- [ ] Active nav item #E0D3F4, label #37017C 700, 3px vertical gradient bar on the left.
- [ ] Selected chip #F7FAFE, border and label #37017C, 8px purple dot. Selected tab #37017C with a 3px gradient underline.
- [ ] Fields white with #9B80BE border; focus = #37017C border + 2px white / 4px #37017C ring.
- [ ] Chips, icon buttons, segmented controls, inputs and selects are all 32px tall.
- [ ] Cards and similar containers radius 12px; composer radius 20px; send button radius 10px.
- [ ] Orange appears only in the gradient and the agent map Outputs hue.
- [ ] Fonts: IBM Plex Sans and IBM Plex Mono only.

Pages
- [ ] Home: greeting by time of day + "Ask anything about your data", 32px/700 centred.
- [ ] Home with a conversation: breadcrumb stays "Kinetic / Home", header right slot empty.
- [ ] Cerebrum stage renders light; Scope shows a "Client" hemisphere.
- [ ] Agents fleet map is the flat light version with the gradient-ring "KINETIC" hub.
- [ ] Agent settings use the custom select, not a native one.

## Screenshots

| Screen | Before | After |
|---|---|---|
| Home | `docs/before-home.png` | `docs/after-home.png` |
| Home with an answer (centred) | `docs/before-home-answer.png` | `docs/after-home-answer.png` |
| Home thread bar | - | `docs/after-home-thread-bar.png` |
| Sources pane (Home) | `docs/before-sources.png` | `docs/after-sources.png` |
| Analytical library with chat | `docs/before-library-chat.png` | `docs/after-library-chat.png` |
| Cerebrum | `docs/before-cerebrum.png` | `docs/after-cerebrum.png` |
| Agents | `docs/before-agents.png` | `docs/after-agents.png` |
| Conversations (no panel) | `docs/before-conversations.png` | `docs/after-conversations.png` |
| History on Home (centre) | - | `docs/after-history.png` |
| Report transition from Agents, frames 1-3 | - | `docs/after-report-transition-1.png`, `-2.png`, `-3.png` |
| Report opened from Agents (end state) | - | `docs/after-agents-report.png` |
| Search results | - | `docs/after-search.png` |
| Settings theme menu | - | `docs/after-settings-theme.png` |

All at 1440 x 900 (thread bar: 1204 x 200 crop), captured in headless Chrome. Transition frames are taken at 15%, 35% and 65% of the animation. Agent run states and counts on the Agents page change over time (demo timers), so counts differ between screenshots.
