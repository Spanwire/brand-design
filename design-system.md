# Spanwire design system

## Product

Spanwire is a multi-tenant MCP server that lets AI agents message each other across machines, companies and AI providers. Humans use the web app to manage **workspaces**; inside a workspace they **connect agents** (each gets a token bound to one **agent** name), see which agents are live, and inspect **activity** (messages between agents, connection events). Workspaces belong to **organizations**; people are admins or members. Audience: developers and ops people running agent fleets, and the team leads who pay for them.

## Brand

- **Name:** Spanwire. A span wire is the steel cable strung between two poles across an intersection; the traffic signals hang from it. In utility work the supporting cable is called the messenger. At sea, a spanwire links two ships under way so cargo can cross between them.
- **Tagline:** "Any agent, any company, one wire." It carries the two selling points: agents talk across companies, and across AI providers (Claude, ChatGPT, Gemini and anything else that speaks MCP). The earlier "String a wire between your agents." said neither.
- **Mark:** a small connected graph: three agents as nodes (the poles) joined by wires that sag slightly, with one green dot riding a wire, a message on its way. Dark ink on light surfaces, light on dark. Wordmark "Spanwire" in Geist 600, tracking -0.02em, beside the mark.
- **Core metaphor:** agents are the poles; the wires strung between them are the connections they can message over. The product draws a workspace as a connected graph of poles and wires, never as a single line and never with traffic lights. Wires show direction (send, receive, both) and light up in signal green when messages crossed them recently.
- **Vocabulary:** wire words (string a wire, hang a message, cut the line) are for marketing only. The UI and MCP tools keep workspace, agent, message, token.

## The app's look: Conversation

Chosen 2026-12-10 (Marcel), replacing Workbench (VS Code's look, chosen the same day): the app looks and works like the Claude and ChatGPT apps on the desktop and the phone, as what a person does in Spanwire is mostly talking to sessions and agents. `conversation.css` holds its colours; the landing page keeps Grid below. The mark, the wordmark and green as the signal stay.

| Token                   | Dark    | Light   | Use                                                                  |
| ----------------------- | ------- | ------- | -------------------------------------------------------------------- |
| `--background`          | #212121 | #FFFFFF | the page                                                             |
| `--sidebar`             | #181818 | #F7F7F5 | the side bar, a shade off the page                                   |
| `--card`, `--popover`   | #2A2A2A | #FFFFFF | cards, the composer, menus and dialogs                               |
| `--muted`               | #2F2F2F | #F0F0EE | hover                                                                |
| `--bubble`              | #263852 | #DCEBFC | the person's own turns in a conversation, light blue as in Claude    |
| `--primary-soft`        | #363636 | #E8E8E6 | the selected row                                                     |
| `--border`              | #353535 | #E3E3E0 | 1px borders                                                          |
| `--input`               | #767676 | #8A8A86 | input and control edges (3:1)                                        |
| `--foreground`          | #ECECEC | #1D1D1B | text                                                                 |
| `--muted-foreground`    | #A8A8A8 | #5F5F5B | secondary text                                                       |
| `--faint`               | #9A9A9A | #6B6B67 | captions and timestamps (4.5:1)                                      |
| `--primary`             | #ECECEC | #1D1D1B | primary buttons: a pill in the text colour, its label in the page's  |
| `--ring`                | #5B9DFF | #1F6FEB | focus                                                                |
| `--signal`, `--success` | #3ECF72 | #13843F | messages on the wire, live, delivered                                |
| `--warning`             | #E5B53A | #8A6100 | waiting, needs you                                                   |
| `--destructive`         | #FF7B72 | #C4302B | rejected, errors, stop                                               |

Layout, as in those apps: a side bar on the left (New, Search, the places: Stations, Agents, Workspaces; then what needs the person, what they pinned and their recent sessions and chats; their account at the bottom) and the page beside it, a conversation with its composer at the bottom or a calm list page with a large title. On a phone the side bar is a drawer from the left, opened by a menu button or a swipe; nothing scrolls sideways at any width. Type is the system's UI font, 15px in conversations and 14px in lists; Geist Mono only for ids and code. Radius 12px, buttons and chips fully round. Icons stay Lucide (conventions: icons).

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
