# Project Tree

A sidebar list that groups your agents by project folder. Each folder is a
header with a colored letter tile, its name and how many tabs it holds; under
it, every tab started in that folder hangs off a tree line with its agent's
icon, title and status. Spaces that point at the same folder merge into one
project, so a second Claude in the same repo lands under the same header
instead of a new group.

![Project Tree](preview.png)

## What you see

Top to bottom, filling the block it is placed in, on the theme's `chrome`:

- **Header row** (41px tall, 16px side padding): "Projects" (11.5px, medium,
  `dim`) and "· N agents" (11px, `dim`), where N counts tabs that have an
  agent. On the right, a folder-plus icon (14px).
- **One group per project folder**, in space order:
  - **Project header** (32px, 8px radius, 4px top margin): an 18px tile with
    the name's first letter, bold 10.5px, in a theme color picked by a hash
    of the folder (`ansi4 ansi2 ansi5 ansi6 ansi3 ansi12 ansi10 ansi13
    ansi14` from `theme()`, never red; `accent` if none), tile background the same color at `2e` alpha; the project
    name (13.5px, medium, `foreground`); the tab count (11px, `accent`); a
    chevron (down when open, right when folded). The project holding the
    shown space has a `selected` background.
  - **Tab rows** (28px, 16px left padding): a tree connector (1.5px `input`
    lines, the corner rounded 6px; every row but the last continues the line
    down), the agent's program icon (14px; a terminal glyph for a tab with no
    agent), the title (12.8px) and a status mark on the right.
- The list scrolls when it is taller than the block.

## How it behaves

- **Sub-agents:** terminals whose `parent` is a tab's terminal (started with
  `hc run` from inside it) hang under that tab one level deeper on tree
  lines, and theirs under them; only live ones. Their status counts toward
  the tab: a blocked sub-agent makes the project say "Needs you". Click one
  with a tab to focus it; one without opens `terminal.peek`. They come from
  `terminals()` and count in the agent total.
- **Status marks:** working is the spinning ring (`spinner.svg`, 900ms per
  turn, `working`); blocked is a 14px `!` chip in `blocked` on a 26-alpha
  `blocked` fill; done is a 7px `done` dot; idle is a 7px ring in `idle`.
  An idle row that isn't focused shows its title in `muted`.
- **Needs you:** a project with a blocked agent shows a "Needs you" pill on
  its header. A folded project with no blocked agent shows its most urgent
  other status (not idle) instead.
- **Click a tab row:** focus that agent's pane (`pane.focus`); a tab without
  an agent is shown with `space.select` + `tab.select`. The focused row has a
  `raised` background.
- **Click a project header:** fold or unfold it. Folded projects are kept in
  the copy's `localStorage` (`folded`).
- **Hover a project header:** a `+` appears; clicking it starts Claude Code
  in a new tab of that project's first space, in its folder
  (`tab.new {space, folder, argv: ["claude"]}`).
- **Folder-plus icon:** the system folder picker; the chosen folder becomes
  a new space running Claude (`space.new {folder, argv: ["claude"]}`).
- `agent.next` / `agent.prev` follow the order shown (`setAgentOrder`).

## Built from

- One mod, `mods/project-tree/` (`main.js`, `mod.json` with
  `"place": "none"`). It is meant to replace the `spaces` and `agents`
  blocks of a sidebar: in a cloned layout, put
  `{ "id": "projects", "type": "block", "content": { "mod": "project-tree" }, "size": { "weight": 1 }, "min": 120 }`
  where those two were.
- `herdr` functions: `spaces()`, `agents()`, `theme()`, `home()`, `run()`,
  `pickFolder()`, `setAgentOrder()`.
- Commands: `pane.focus`, `space.select`, `tab.select`, `tab.new`,
  `space.new`.
- Icons from the shipped `workspace-chrome` mod: `spinner`, `plus`,
  `chevron-down`, `chevron-right`, `terminal`, `folder-plus`.

## Watch out

- Grouping key: the space's `folder`, trailing slashes dropped and lower-cased
  (Windows paths differ in case), prefixed with `machine:` for spaces on
  another machine. An empty folder counts as home. The home folder's group is
  called "home"; a named space's name wins over the folder's basename.
- A tab's agent is the most urgent agent among the agents with that `tab` id.
- Titles drop the leading status glyph agents put in terminal titles
  (`✳ `, spinners, Codex's `[ ! ] `); a tab someone named keeps its name.
- Herdr has no command to move a running terminal into another space, so the
  mod merges spaces on screen only; it never closes or moves anything.
- The `+` and the folder picker start `claude`; change `argv` for another
  agent.
- No narrow-rail mode: below 160px it just truncates.

## Done when

- Two spaces made with the same folder show as one project with both tabs
  under it.
- A blocked agent makes its project header say "Needs you" and its row show
  `!`.
- Clicking a row focuses that agent; clicking a header folds it, and it stays
  folded after a reload.
- Hovering a header and clicking `+` opens a new Claude tab in that folder,
  and it appears under the same header.
- A planner that started a developer and a qa shows both under its tab.
- `herdr-app check mods/project-tree` passes.
