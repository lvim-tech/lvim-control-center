# LVIM CONTROL CENTER

**`Lvim Control Center`** is an elegant and easy-to-configure settings management panel for Neovim. It provides a centralized user interface for quickly changing frequently used options, which are persisted across sessions.

[![License: BSD-3-Clause](https://img.shields.io/badge/License-BSD--3--Clause-blue.svg)](https://github.com/lvim-tech/lvim-control-center/blob/main/LICENSE)

## Features

- **Intuitive UI:** An easy-to-navigate panel with tabs (groups).
- **Jump-to-anywhere:** Instantly open the panel to a specific tab or even a specific setting by name or by row number.
- **Persistence:** Settings are automatically saved to an SQLite database and loaded on startup.
- **Easy Configuration:** Define your own settings and groups using simple Lua tables.
- **Extensibility:** Complete freedom to define complex `set` functions to manage any aspect of Neovim.
- **Multi-instance:** Spawn as many independent panels as you like — each with its own command, its own set of groups, and its **own SQLite database**. There is no global singleton (see [Multiple instances](#multiple-instances)).
- **Type Support:** Supports boolean (`bool`/`boolean`), integer (`int`/`integer`), float/number (`float`/`number`), text (`string`/`text`) and selection (`select`) options, plus `action` rows (run a callback) and `spacer` rows (visual dividers).
- **Customization:** Themed automatically from the shared lvim-utils palette; the panel size follows the shared lvim-ui geometry (`config.ui.size.float`), and highlights can be overridden per instance.

## Requirements

- Neovim >= 0.12
- [lvim-tech/lvim-ui](https://github.com/lvim-tech/lvim-ui) - The UI panel.
- [lvim-tech/lvim-utils](https://github.com/lvim-tech/lvim-utils) - The config-merge, palette and dock layer.
- [kkharji/sqlite.lua](https://github.com/kkharji/sqlite.lua) - For settings persistence.

## Installation

Requires Neovim >= 0.12, [lvim-ui](https://github.com/lvim-tech/lvim-ui), [lvim-utils](https://github.com/lvim-tech/lvim-utils) and [sqlite.lua](https://github.com/kkharji/sqlite.lua).

### lvim-installer (recommended)

Install and manage it from the LVIM package manager — open the **Plugins** tab and install / update / pin it:

```vim
:LvimInstaller plugins
```

lvim-installer installs plugins through Neovim's built-in `vim.pack`, so no external plugin manager is needed.

### Native (vim.pack)

```lua
vim.pack.add({
    { src = "https://github.com/lvim-tech/lvim-utils" },
    { src = "https://github.com/lvim-tech/lvim-ui" },
    { src = "https://github.com/kkharji/sqlite.lua" },
    { src = "https://github.com/lvim-tech/lvim-control-center" },
})

-- Instance-based: create an instance with a UNIQUE command (see Configuration).
require("lvim-control-center").new({
    command = "LvimControlCenter",
    groups = {}, -- you define these (see below)
})
```

lvim-pack installs the required plugins by itself (from `lua/lvim-control-center/pack.lua`); with any other manager list them as above.

## Usage

### Open the panel

```vim
:LvimControlCenter
```

By default the panel opens as a centred **float**. Pass a layout token to dock it elsewhere (order-independent with the tab / setting arguments):

```vim
:LvimControlCenter float             " centred float (default)
:LvimControlCenter area              " docked in the msgarea / cmdline (editor + statusline stay above)
:LvimControlCenter bottom            " docked as a bottom float
:LvimControlCenter bottom appearance " a layout token can be combined with a tab / setting
```

The panel size follows the **shared dock geometry** (`lvim-utils.config.dock.geometry.<layout>`, resolved via `lvim-utils.dock.slot`) — the same geometry every docked lvim-tech surface reads, so resizing it once (from your own config, or a settings group you register that writes `dock.geometry`) resizes this panel too. To override the geometry for **this instance only** (without touching the global that every other surface shares), populate `force.<layout>` — a per-open anchored override deep-merged over the global (see [Default Configuration](#default-configuration)).

### The dock stack

With `dock.dock_stack = true` (the default) the panel is a full consumer of the shared **dock stack** (`lvim-utils.dock`). The dock keys every entry by **(id, layout)**: the instance's identity is its command, but the SAME instance opened in a **different layout is a separate entry** in that layout's stack. So one panel can be docked in **float, bottom AND area at the same time** — three independent live panels, one entry in each stack — while re-opening the **same** layout just **re-shows** the one entry there (never a duplicate in that stack). The dock enforces **one visible consumer per layout**, so opening the panel automatically **parks** any other consumer (a picker, a terminal, another panel) that is visible in the same layout — the panel can never visually overlap one. Set `dock.dock_stack = false` to opt out: the panel then opens **standalone** — its geometry is still central (`dock.slot(layout, dock.force[layout])`, so `dock.force` still applies), it simply does not join the managed stack (no cycling, no one-visible-per-layout).

While the panel is focused, the dock's keys apply on top of the panel's own navigation:

```vim
<Leader>n / <Leader>p   " cycle to the next / previous consumer in this layout
<Leader>x               " kill the panel's dock entry (its command still reopens it)
<Leader>m               " the dock menu — pick any live consumer to bring forward
:LvimDock float|area|bottom [menu]
```

The panel's own keys (`j`/`k` move, `h`/`l` switch tab, `<CR>` edit, `<Space>`, `q`/`<Esc>` close) are unchanged. Closing with `q`/`<Esc>` **parks** that layout's entry (it stays cyclable and in the menu); `<Leader>x` drops it from the stack. Re-running the command **with the same layout** re-shows that entry (no duplicate); running it **with a different layout token** opens a second, independent entry in that other layout's stack — so `:LvimControlCenter float` then `:LvimControlCenter bottom` leaves a live panel in each.

### Jump directly to a tab or setting!

- Open directly to a tab by name/label:
    ```vim
    :LvimControlCenter general -- name
    :LvimControlCenter General -- label
    ```
- Open directly to a setting by name (second param is setting's `name`):
    ```vim
    :LvimControlCenter lsp codelens
    ```
- Open directly to a setting by its row (as shown in the UI):

    ```vim
    :LvimControlCenter lsp 2
    ```

- You can also open from Lua (look the instance up by its command name):

    ```lua
    local cc = require("lvim-control-center")
    cc.get("LvimControlCenter"):open("lsp", "codelens") -- by name
    cc.get("LvimControlCenter"):open("lsp", 2) -- by row (number)
    ```

### Manage settings

```vim
:LvimControlCenter search                  " fuzzy-search every setting across all tabs, jump to the choice
:LvimControlCenter export [path]           " export persisted settings to JSON
:LvimControlCenter import [path]           " import settings from JSON and re-apply
:LvimControlCenter reset [setting]         " reset one setting (or all) to its default
:LvimControlCenter preset save <name>      " snapshot the current settings as a named profile
:LvimControlCenter preset load <name>      " apply a saved profile
:LvimControlCenter preset list             " list saved profiles
:LvimControlCenter preset delete <name>    " delete a profile
```

A bare setting name (`:LvimControlCenter codelens`) jumps straight to it. Command-line completion offers the verbs, every group and every setting name — a quick search across the whole config. Presets are stored inside the instance's own database.

### List / open instances

```vim
:LvimControlCenterList   " pick a live instance to open (cross-instance registry)
```

### Navigation

- `j` / `k`: Move up/down between settings.
- `h` / `l`: Switch between tabs (groups).
- `<CR>` (Enter): Toggle / cycle / edit / execute the focused setting.
- `<Tab>` / `<BS>`: Cycle a `select` option forward / backward.
- `<Esc>`, `q`: Close the panel.

## Configuration

Create an instance with `new(opts)` (or the loader-facing `setup(opts)` — see [Multiple instances](#multiple-instances)). Every instance **requires** a unique `command` and defines its own `groups`.

### Default Configuration

These are the defaults. `command` is the only required field; pass any subset of the rest to override:

```lua
-- These are the defaults; `command` is required, everything else is optional.
require("lvim-control-center").new({
    command = "LvimControlCenter", -- REQUIRED, unique — the user command that opens this instance
    title = "LVIM CONTROL CENTER",
    title_icon = "󰒓", -- Nerd Font glyph shown before the title
    title_pos = "center", -- title alignment: "center" (default) | "left" | "right"
    -- Database directory. Omit and it is derived per command:
    -- stdpath("data")/lvim-control-center/<command> — so each instance gets its own store.
    save = "~/.local/share/nvim/lvim-control-center",
    groups = {}, -- you define these (see below)

    -- Register the `:<command>` user command (default true). false → no command is created; a host
    -- that drives the panel from its OWN command opens it via cc.get(command):open().
    register_command = true,

    -- Extra host subcommands on this command (name → fn), checked BEFORE the built-in verbs. Lets a
    -- host plugin add e.g. quick toggles to `:<command> <name>` instead of registering a 2nd command.
    subcommands = {}, -- { ["toggle-x"] = function() ... end }

    -- Optional central hook: called after ANY value edited in the panel is applied.
    -- One place for telemetry / reload / side effects — signature (name, value, instance).
    on_change = nil, -- function(name, value, instance) end

    -- Dock-stack integration, namespaced under `dock` (matches lvim-dependencies).
    dock = {
        -- true = full dock-STACK consumer (managed: cyclable <Leader>n/p/x/m, :LvimDock,
        -- one-visible-per-layout, no overlap); false = geometry-only (central dock.slot size/
        -- backdrop, opens standalone, NOT in the stack).
        dock_stack = true,

        -- Per-plugin per-layout ANCHORED geometry overrides, deep-merged per field OVER the global
        -- `lvim-utils.config.dock.geometry.<layout>`; empty {} = inherit the global unchanged. Each
        -- layout may carry: height, height_auto, backdrop = { enabled, mode, dim = { amount },
        -- darken = { amount } }, auto_hide, keep_focus. FLOAT ALSO: width, width_auto. area/bottom
        -- are ALWAYS full-width — NO width/width_auto (ignored if set). This is control-center's OWN
        -- override — SEPARATE from the global dock.geometry the built-in "Utils" panel edits.
        force = { float = {}, area = {}, bottom = {} },
    },

    -- The panel SIZE is NOT set here — it follows the shared lvim-ui geometry
    -- (config.ui.size.float), so the panel resizes with that shared geometry
    -- rather than a per-plugin width/height.
    --
    -- popup_global carries the instance defaults (icons, key labels, highlight overrides).
    -- Override highlights here (see "Customizing the Appearance").
    popup_global = {
        highlights = {},
    },
})
```

`new(opts)` returns the instance. Its methods:

| Method | Description |
| :----- | :---------- |
| `:open(tab?, row?, layout?)` | Open the panel (optionally focused / docked). |
| `:search()` | Fuzzy-search every setting across all tabs; the choice opens the panel focused on it. |
| `:reset(name?)` | Reset one setting (or all) to its default. |
| `:export(path?)` / `:import(path?)` | Export / import this instance's settings as JSON. |
| `:preset_save(name)` / `:preset_load(name)` / `:preset_list()` / `:preset_delete(name)` | Named profiles, stored in this instance's own database. |
| `:close()` | Drop the command, close the database, remove from the registry. |

Module-level (registry) helpers on `require("lvim-control-center")`:

| Function | Description |
| :------- | :---------- |
| `get(command)` | Look up a live instance by its command. |
| `list()` | List every live instance (command, save, group/setting counts, open-state). |
| `close_all()` | Close every instance. |
| `export_all(path?)` / `import_all(path?)` | Whole-profile snapshot across **all** instances, keyed by command, in one JSON file. |

### Multiple instances

There is no global state — each `new()` is fully self-contained (own command, own database, own open-state), so you can run several side by side:

```lua
local cc = require("lvim-control-center")

-- Programmatic — the real API:
local main = cc.new({ command = "LvimControlCenter", groups = { general, appearance } })
local prefs = cc.new({ command = "MyPrefs", groups = { foo, bar } }) -- its own DB, derived from the command
main:open()

-- Declarative — the loader-facing forwarder over new(). Accepts a SINGLE instance…
require("lvim-control-center").setup({ command = "LvimControlCenter", groups = { general } })
-- …or a LIST of instances:
require("lvim-control-center").setup({
    { command = "LvimControlCenter", groups = { general, appearance } },
    { command = "MyPrefs", groups = { foo, bar } },
})
```

`setup()` holds no state of its own — it just forwards to `new()`. Called with no `command` (or an empty table) it is a quiet no-op, so a present-but-unconfigured plugin loads cleanly. `new({})` with no command raises an error.

---

### Full Configuration Example (with groups)

This is an example of how to set up two groups: "General" and "Appearance".

```lua
-- Define each settings group (one tab per group).
local general = {
    name = "general", -- internal key (used by jump-to)
    label = "General", -- tab text
    settings = {
        {
            name = "relativenumber",
            label = "Relative line numbers",
            type = "bool",
            default = false,
            get = function()
                return vim.o.relativenumber
            end,
            -- set(value, is_load, ctx): is_load is true while persisted values are applied on startup
            set = function(value)
                vim.o.relativenumber = value
            end,
        },
    },
}

local appearance = {
    name = "appearance",
    label = "Appearance",
    settings = {
        {
            name = "colorscheme",
            label = "Colorscheme",
            type = "select",
            options = { "lvim-dark", "lvim-darker", "lvim-everforest-dark", "lvim-gruvbox-dark" },
            default = "lvim-dark",
            break_load = true, -- don't re-apply on startup
            get = function()
                return vim.g.colors_name
            end,
            set = function(value)
                vim.cmd("colorscheme " .. value)
            end,
        },
        {
            name = "reload",
            label = "Reload config",
            type = "action",
            run = function(bufnr)
                vim.notify("Reloaded for buffer " .. bufnr)
            end,
        },
    },
}

require("lvim-control-center").new({
    command = "LvimControlCenter",
    groups = { general, appearance },
})
```

Each group table accepts:

| Field      | Type      | Description                                                                                                             |
| :--------- | :-------- | :-------------------------------------------------------------------------------------------------------------------- |
| `name`     | `string`  | **Required.** Unique group identifier (used by jump-to and completion).                                               |
| `label`    | `string`  | Tab text (falls back to `name`).                                                                                       |
| `icon`     | `string`  | Tab icon (trailing whitespace is stripped automatically).                                                             |
| `settings` | `table[]` | The rows in this tab (see below).                                                                                     |
| `menu`     | `boolean` | Force MENU vs FORM layout. When omitted it is auto-detected: a group whose rows are all `action`/`spacer` renders as a navigable menu; a group with value rows renders as a form. |

### Setting Definition

Each setting is a table with the following fields:

| Field     | Type                     | Description                                                                                                                                             |
| :-------- | :----------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `name`    | `string`                 | **Required.** A unique internal identifier. Often matches the option name in `vim.opt`.                                                                 |
| `label`   | `string` or `fun(): string` | **Required.** The name displayed in the user interface. A **function** is re-evaluated on every render — use it when a row's wording depends on state it can itself change (an action that creates a file vs one that overwrites it). |
| `type`    | `string`                 | **Required.** The type of row: `bool`, `int`, `float`, `string`, `select`, `action`, `spacer` (aliases `boolean`/`integer`/`number`/`text` also work).  |
| `default` | `any`                    | The default value used when nothing is persisted.                                                                                                       |
| `icon`    | `string`                 | (Optional) A per-row icon.                                                                                                                              |
| `options` | `any[]` or `fun(): any[]` | (For `type="select"`) The list of possible values. A **function** is evaluated when the panel opens — use it when the list comes from another plugin that may not be loaded while your group module is required. |
| `get`     | `function(ctx): any`     | (Optional) Returns the current live value (shown in the UI). Resolution: `get(ctx)` → persisted value → `default`.                                       |
| `set`     | `function(value, is_load, ctx)` | Called when the value changes (`is_load=false`) and once per persisted value on startup (`is_load=true`). Persist yourself with `ctx.data:save(name, value)` if the value is not derived from live editor state — it writes to THIS instance's database. |
| `run`     | `function(bufnr)`        | (For `type="action"`) Callback run when the row is activated; receives the buffer that was current when the panel opened.                                |
| `break_load` | `boolean`             | (Optional) Skip applying this setting on startup.                                                                                                       |
| `enabled` | `function(): boolean`    | (Optional) Hide the row when it returns `false` (evaluated on open) — for settings that don't apply in the current context.                             |
| `disabled` | `boolean` \| `function(row): boolean` | (Optional) Render the row dimmed + struck through (its value is unchanged). Evaluated live at render time, so it can track a parent toggle. The predicate receives the **row** — read `row.value` for the current value. |
| `validate` | `function(value): boolean` | (Optional) Reject a changed value when it returns `false`; it is neither applied nor persisted.                                                       |
| `desc`    | `string`                 | (Optional) A short description of the setting, forwarded to the row. Used as the label fallback when no `label` is given.                                |

#### The set function

`set` receives three arguments:

1. `value` — the new value.
2. `is_load` — `true` while a persisted value is being applied on startup, `false` on a user change. Use it to skip side effects (notifications, file writes) during restore.
3. `ctx` — the owning instance's context:
   - `ctx.data` — the DEFAULT store, bound to THIS instance's database.
   - `ctx.file(path)` — a JSON-**file** store with the SAME interface (`:save` / `:load` / `:export_all` / `:import_all` / `:clear`), for the exceptions that belong in a file instead of the database — e.g. a **project-local, git-committable override**.
   - `ctx.bufnr` — the buffer current when the panel opened.
   - `ctx.instance` — the instance itself.

   Because persistence comes from `ctx`, a group is instance-agnostic — the same group works in any instance and saves to that instance's store.

If the value is derived from live editor state (e.g. `vim.o.*`), `get`/`set` are enough — no manual persistence is needed. To persist a value across sessions, save it through `ctx.data` (database, the default):

```lua
set = function(value, is_load, ctx)
    vim.o.relativenumber = value
    if not is_load and ctx and ctx.data then
        ctx.data:save("relativenumber", value)
    end
end
```

To persist a specific value to a **file** instead (e.g. a project-local override, kept per directory and committable to git), use `ctx.file(path)` — same interface as `ctx.data`:

```lua
set = function(value, is_load, ctx)
    apply_live(value)
    if not is_load and ctx then
        ctx.file(vim.fn.getcwd() .. "/.myplugin.json"):save("option", value)
    end
end
```

## Customizing the Appearance

The panel is rendered by [lvim-utils](https://github.com/lvim-tech/lvim-utils), so it is themed by the shared `LvimUi*` highlight groups. These self-theme from the lvim-utils palette and follow the active lvim-colorscheme automatically — normally you don't need to set anything, the panel matches the rest of the lvim-tech UI.

To override the panel's look, pass highlight overrides to the lvim-utils UI instance via `popup_global.highlights` in `new()`:

```lua
require("lvim-control-center").new({
    command = "LvimControlCenter",
    popup_global = {
        highlights = {
            -- map a panel element to an inline def or another group
            LvimUiTitle = { fg = "#89b4fa", bold = true },
            LvimUiTabActive = { bg = "#313244", fg = "#cdd6f4" },
        },
    },
})
```

| Group                                   | Description                    |
| :-------------------------------------- | :----------------------------- |
| `LvimUiNormal`                          | Panel background / normal text |
| `LvimUiBorder`                          | Panel border                   |
| `LvimUiSeparator`                       | The line under the tab bar     |
| `LvimUiTitle`                           | Panel title                    |
| `LvimUiTabActive` / `LvimUiTabInactive` | Active / inactive tab          |
| `LvimUiCursorLine`                      | The selected (active) row      |
| `LvimUiRowText*` / `LvimUiRowIcon*`     | Setting row text / icon        |
| `LvimUiFooter*`                         | The key-hint bar               |

See the [lvim-utils highlight groups](https://github.com/lvim-tech/lvim-utils#highlight-groups) for the full list.

## Tips

- You can combine jump-to-tab and jump-to-setting in your mappings, autocommands, or even via Lua for quick profile scripts!
- Both tab and setting selection are case-sensitive and work for both `name` and `label` (for tabs), and for setting `name` or row (number).

## License

This project is licensed under the BSD License. See the [LICENSE](LICENSE) file for more details.
