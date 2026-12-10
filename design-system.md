# Spanwire design system

## Product

Spanwire is a multi-tenant MCP server that lets AI agents message each other across machines, companies and AI providers. Humans use the web app to manage **workspaces**; inside a workspace they **connect agents** (each gets a token bound to one **agent** name), see which agents are live, and inspect **activity** (messages between agents, connection events). Workspaces belong to **organizations**; people are admins or members. Audience: developers and ops people running agent fleets, and the team leads who pay for them.

## Brand

- **Name:** Spanwire. A span wire is the steel cable strung between two poles across an intersection; the traffic signals hang from it. In utility work the supporting cable is called the messenger. At sea, a spanwire links two ships under way so cargo can cross between them.
- **Tagline:** "Any agent, any company, one wire." It carries the two selling points: agents talk across companies, and across AI providers (Claude, ChatGPT, Gemini and anything else that speaks MCP). The earlier "String a wire between your agents." said neither.
- **Mark:** a small connected graph: three agents as nodes (the poles) joined by wires that sag slightly, with one green dot riding a wire, a message on its way. Dark ink on light surfaces, light on dark. Wordmark "Spanwire" in Geist 600, tracking -0.02em, beside the mark.
- **Core metaphor:** agents are the poles; the wires strung between them are the connections they can message over. The product draws a workspace as a connected graph of poles and wires, never as a single line and never with traffic lights. Wires show direction (send, receive, both) and light up in signal green when messages crossed them recently.
- **Vocabulary:** wire words (string a wire, hang a message, cut the line) are for marketing only. The UI and MCP tools keep workspace, agent, message, token.

## The app's look: Workbench

Chosen 2026-12-10 (Marcel): the app looks and works like the IDEs its users live in, VS Code and IntelliJ, so a developer finds their way without learning a new tool. `workbench.css` holds its colours; the landing page keeps Grid below. The mark, the wordmark and green as the signal stay.

| Token                   | Dark    | Light   | Use                                                                |
| ----------------------- | ------- | ------- | ------------------------------------------------------------------ |
| `--background`          | #181818 | #F8F8F8 | the chrome: title bar, activity bar, side bar, panel, status bar   |
| `--card`                | #1F1F1F | #FFFFFF | the editor area (the page's content), dialogs                      |
| `--muted`               | #2A2D2E | #ECECEC | hover, a list's selected row when the list isn't focused           |
| `--primary-soft`        | #04395E | #DBEAF7 | the selected row                                                   |
| `--border`              | #2B2B2B | #E5E5E5 | 1px borders between the parts                                      |
| `--input`               | #707070 | #8A8A8A | input and control edges (3:1)                                      |
| `--foreground`          | #CCCCCC | #3B3B3B | text                                                               |
| `--muted-foreground`    | #9D9D9D | #616161 | secondary text                                                     |
| `--faint`               | #969696 | #686868 | labels, captions, timestamps (4.5:1 on `--muted` too)              |
| `--primary`, `--ring`   | #0078D4 | #005FB8 | primary buttons, focus, the active item's edge, the activity badge |
| `--signal`, `--success` | #3FB950 | #1A7F37 | messages on the wire, live, delivered                              |
| `--warning`             | #CCA700 | #9A6700 | waiting, needs you, idle                                           |
| `--destructive`         | #F85149 | #CF222E | rejected, errors, delete                                           |

Layout, as in VS Code: a title bar (mark, the command centre's search, notifications, account); the activity bar, a narrow column of icons on the left, one per area; the side bar beside it, the list of the chosen area; the editor area with the page; a status bar at the bottom (stations online, what needs you, the organization). On a phone the activity bar becomes a bar of tabs at the bottom and the side bar a drawer; nothing scrolls sideways at any width. Type is the system's UI font at 13px, as in VS Code, and Geist Mono for data. Radius 4px. Icons stay Lucide (conventions: icons), picked to read like VS Code's codicons.

## Visual style: Grid, a management plane you watch

Chosen 2026-12-03 from an exploration of six directions (the mock-up and the others: https://claude.ai/artifact/CKuQdoC5whcwQGmnVihAUL#f). A technical tool for people who run many agents across workspaces, companies and stations: dense, calm, alive. Phosphor green on near-black, the feel of a terminal in a film, kept technical: data first, effects behind it. Light and dark both exist and follow the system setting; dark is where it is most itself.

### Colour

Neutrals are tinted green. Green is the one signal colour; amber and red are only for status.

| Token                   | Dark              | Light             | Use                                                       |
| ----------------------- | ----------------- | ----------------- | --------------------------------------------------------- |
| `--background`          | #050806           | #EEF3EF           | page                                                      |
| `--card`                | #0A0F0B           | #FFFFFF           | panels, tables, bars                                      |
| `--muted`               | #0F1611           | #F6F9F6           | table header, hover, selected nav                         |
| `--border`              | #1B2A1F           | #D3DED6           | 1px borders                                               |
| `--grid`                | #122016           | #E1E9E3           | hairlines between log rows and regions                    |
| `--input`               | #4F7459           | #6F8A77           | input and control edges (3:1)                             |
| `--foreground`          | #D9F5E1           | #0B1A10           | text                                                      |
| `--muted-foreground`    | #86A891           | #4A6152           | secondary text                                            |
| `--faint`               | #6F8F79           | #587061           | labels, captions, timestamps (4.5:1)                      |
| `--primary`, `--signal` | #3DFF8C           | #0A7A3A           | primary buttons, messages on the wire, focus, active item |
| `--primary-foreground`  | #03140A           | #FFFFFF           | text on primary                                           |
| `--success` / soft      | #3DFF8C / #0E2A19 | #0A7A3A / #E2F2E8 | live, delivered, connected                                |
| `--warning` / soft      | #FFB000 / #2B220C | #8A5A00 / #FBF1DC | waiting, idle, expiring, revoked                          |
| `--destructive` / soft  | #FF6B5F / #2E1210 | #B8322A / #FCEBE9 | rejected, errors, delete                                  |

- Green means both "signal" and "live", so a status is never colour alone: every status badge, node and dot carries its word (`live`, `waiting`, `rejected`, `idle`), and rejected agents get a dashed ring.
- In the wire graph a node's ring shows the agent's status (green is live); messages waiting for it are a small amber badge on the ring with their count, named in the legend and in the node's label, so amber marks where something waits instead of colouring the whole node.
- `--signal-glow` is the soft glow on a wire that just carried a message and on live dots. No other glows, no gradients.

### Typography

- Geist 400 / 500 / 600 for text and headings; Geist Mono 400 / 500 for everything that is data: agent names, tokens, ids, times, counts, labels, buttons and tabs. Numbers are tabular.
- Scale: page title 20px/1.2 600, tracking -0.02em; key figures 26px mono 500; body 14px/1.5; table and log text 12.5px; labels 11px mono, small caps-style uppercase with 0.08em tracking only for sidebar section labels.

### Layout: three columns under a top bar

- **Top bar (48px):** mark and wordmark, organization / workspace breadcrumb, search (`/`), toggles, account.
- **Left sidebar (248px):** navigation (Overview, Agents, Messages, Stations, Tokens, Settings), the workspaces with agent counts and a badge when another company is in one, the stations with load and status.
- **Centre:** workspace title and live count, tabs (Graph, Agents, Messages, Members), a strip of key figures (agents live, messages per minute, waiting, rejected, stations), the wire graph, and the live message log below it.
- **Right inspector (320px):** the selected agent: status and kind, provider, station, company, token prefix, workspaces, connected since, messages in the last 30 minutes as a line, actions (message as you, rotate token, revoke), recent messages.
- Below 1180px the inspector opens as a drawer; below 760px the sidebar does too, and the log drops the message column.

### The wire graph

Agents are nodes (a circle with a short provider label, the name below in mono, provider or company and any non-live status under it); wires are sagging curves, dashed when they cross to another company. A message travels as a glowing green dot along its wire, the wire lights up, the receiving node flashes. Behind the graph falls a quiet glyph rain (katakana, hex digits) in `--rain` at low opacity, which a toggle turns off. New log rows flash once and their text resolves from glyphs.

### Shape and components

- Radius 4px for badges, 6px for buttons, inputs and panels, 8px for the large panels. Hairline borders; shadow only on menus, dialogs and drawers.
- Components are shadcn/ui on these tokens. Icons are Lucide, one per thing, always next to their word, centred on its capitals (conventions: icons).
- Primary button: green fill, mono 500 label. Secondary: card fill with border. Destructive: red text.
- Status badge: soft fill, lamp-colour text, a 6px dot and the word.

### Motion

Packets, flashes, the rain and the glyph decode carry the "live" feeling and are the only motion. With reduced motion all of them stop; messages still appear in the log and the figures still update.
