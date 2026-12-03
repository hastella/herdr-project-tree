# herdr-project-tree

A [Herdr](https://herdr.dev) sidebar mod: agents grouped by project folder, each tab hanging off its project as a tree, the sub-agents a tab started (planner → developer → qa) nested under it, with live status and a "Needs you" flag.

It has no colors of its own: text, lines and status use your Herdr theme's colors, and each project's letter tile takes one of the theme's ANSI colors (blue, green, magenta, cyan, yellow; never red, which means "needs you"), so it fits any theme, light or dark.

![Project Tree](preview.png)

## Install

1. Copy `mods/project-tree/` into `~/.config/herdr-app/mods/`.
2. Clone a layout (`herdr-app do layout.clone '{"name":"main","as":"my-layout"}'`) and, in `layouts/my-layout.json`, replace the sidebar's `spaces` and `agents` blocks with:

   ```json
   { "id": "projects", "type": "block", "content": { "mod": "project-tree" }, "size": { "weight": 1 }, "min": 120 }
   ```

3. `herdr-app check ~/.config/herdr-app/mods/project-tree`

## Use

- Click a row to jump to that agent; click a project to fold it.
- Click a sub-agent to show its tab, or peek at it when it has none.
- Hover a project and press `+` for a new Claude in that folder.
- The folder icon at the top adds a project.

See [RECIPE.md](RECIPE.md) for the full brief.
