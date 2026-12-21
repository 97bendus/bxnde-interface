<div align="center">

# bxnde-interface

**The bxnde UI — notifications, progress bar, menus, dialogs, radial menu, skill check and key hints in one clean look.**

![version](https://img.shields.io/badge/version-0.7.0-3b82f6?style=for-the-badge) ![FiveM](https://img.shields.io/badge/FiveM-resource-f97316?style=for-the-badge) ![frameworks](https://img.shields.io/badge/frameworks-QBCore%20%2F%20Qbox%20%2F%20ESX-22c55e?style=for-the-badge) ![languages](https://img.shields.io/badge/languages-15-a855f7?style=for-the-badge) ![config](https://img.shields.io/badge/config-in%20game-0ea5e9?style=for-the-badge)

</div>

> [!NOTE]
> This repository is the public documentation of the resource. The resource itself is distributed through the Cfx.re asset escrow; its source code is not public.

The bxnde UI for FiveM: notifications, progress bar, text UI, 3D interaction points, context menu, alert, input dialog, radial menu, skill check, key hints and placement preview, all in the bxnde look. No config file: everything is set in game and stored in the database. bxnde scripts use it through bxnde-bridge (`Bridge.Notify`, `Bridge.ShowContext`, ...): when it runs, the bridge picks it automatically. Other resources can call its exports directly.

## Features

- **Notifications**: success / error / warning / info, optional title, time line, 6 positions; GTA colour codes are removed
- **Progress bar**: bar or circle, label, icon, time left, `X` to cancel when allowed, animation and prop, controls disabled while it runs
- **Text UI**: a pill with a pulsing key, left / right / bottom
- **Interaction points**: a ring over every point in range and a `[E] label` card over the nearest one
- **Context menu**: submenus, icons, images, descriptions, metadata, progress, badges, disabled / read-only rows, mouse and keyboard
- **Alert**: confirmation dialog with info / success / warning / danger tone
- **Input dialog**: text, number, textarea, select, checkbox, slider, colour (bxnde colour picker) and date rows
- **Radial menu**: a wheel with submenus; also the global radial menu (`F4` or `/radialmenu` by default, players can rebind the key)
  - Ready-made items in categories (character, clothing, interface, properties, garages, vehicle doors / windows / seats, organisation, entertainment, jobs, admin), edited in the settings panel with a live preview
  - Every item: name, icon, action (command, client / server event, export or a built-in action), keep open, needed resource, jobs, vehicle only, staff only
  - Built-in actions: doors, windows, seats, engine, flip vehicle, seatbelt, taking clothes off and on, player settings, HUD editor
  - Items of resources that do not run are hidden, so the list works on every server; scripts add their own items with `AddRadialItem`
- **Skill check**: rounds of a moving needle over a target zone, one or more keys
- **Key hints**: the keys of a placing or aiming mode at the bottom of the screen
- **Placement preview**: a floating card with a ring on the ground and a facing arrow, instead of GTA markers
- **HUD**: status, speedometer, compass, minimap frame, info panel and weapon panel, every element movable and scalable
  - 28 status styles, 14 speedometers, 7 compasses, 10 minimap frames, 6 info panels, 5 weapon panels, 12 one-click presets
  - Status: health, armor, hunger, thirst, stress, stamina, oxygen (under water), voice range / talking / radio; low values blink
  - Vehicle: speed, RPM, gear, fuel, engine health, lights / high beam, indicators, doors, lock, handbrake, seatbelt, cruise control; altitude, heading and landing gear in aircraft
  - Seatbelt (key, beep, cannot leave while buckled, thrown through the windscreen in a hard crash) and cruise control
  - Info: server logo, ID, job and grade, cash and bank with a +/- change animation, player count, real or game time, radio channel
  - Square or round minimap, map only in vehicles, cinematic mode (black bars), opacity, animations, own colours for every stat
  - In-game editor (`/hud`, `F7`): drag the elements, live previews of every style, design codes to share a look; saved per player; can be turned off for players
  - Hides itself while another HUD resource runs (qs-interface, 17mov_Hud, jg-hud, codem, ps-hud, ...)
  - Status from esx_status, qb-core / qbx needs and stress, qs-interface stress, pma-voice, SaltyChat, or `SetHudStatus`
- **Chat**: a built-in chat that works with every script using the standard chat events
  - 8 looks (Pro, Classic, Bubbles, Minimal, Cyber, Compact, Glass, Terminal), colour codes, HTML templates of other scripts
  - Command suggestions with parameters, message history (arrow keys), chat modes, mentions with a soft sound, a "new messages" button
  - Roleplay commands `/me`, `/do`, `/ooc`, `/looc` with their own range and colour (names taken by another resource are skipped)
  - Character or FiveM names, server ID next to the name, proximity range, join / leave messages, word filter, spam guard, console log
  - Turns itself off while another chat resource runs (chat, qs-chat, ...)
- **Player settings** (`/settings`): every player picks their own HUD look, chat look, place and size, and the place of notifications, key prompts and the progress bar, with live previews; saved on the player's PC
- Players can walk while a menu is open; interaction points stay quiet while a mode runs
- Settings panel (`/interface_config`): positions, progress style, radial key, appearance, with a live preview and a test button for every element
- Uses the player's own bxnde theme and the bridge's sound settings
- 15 languages

## Requirements
- [oxmysql](https://github.com/overextended/oxmysql)
- bxnde-bridge 0.21.0 or newer
- A framework: QBCore, Qbox, ESX or qs-core

## Installation

1. **Download** `bxnde-interface` from the [Cfx.re portal](https://portal.cfx.re/assets/granted-assets) (Granted assets) and unzip it.
2. **Put the folder** in your resources, for example `resources/[bxnde]/bxnde-interface`. Keep the folder name `bxnde-interface`: exports and events use it.
3. **Install bxnde-bridge** 0.21.0 or newer (free, it connects the script to your framework, inventory, notify...) and [oxmysql](https://github.com/overextended/oxmysql) if you have not yet.
4. **server.cfg**: start it after oxmysql, your framework, your inventory and bxnde-bridge:
   ```cfg
   ensure oxmysql
   ensure qb-core              # your framework: qb-core / qbx_core / es_extended / qs-core
   ensure ox_inventory         # your inventory (any supported one)
   ensure bxnde-bridge
   ensure bxnde-interface      # right after the bridge
   ```
   Start it right after bxnde-bridge, then pick it in `/bridgeconfig` (notify, progress, text UI, menus... → bxnde-interface) where you want the bxnde look.
5. **Permissions**: the settings panel opens for players with the `command` ACE (usually admins); the `bxnde-interface.admin` ACE always has full access:
   ```cfg
   add_ace group.admin command allow
   add_principal identifier.fivem:1234567 group.admin   # you
   ```
   Who can do what is then set in game. Locked out? Server console: `bxnde-interface:resetperms`.
6. **Start the server.** No SQL import: the `bxnde_interface_*` tables are created automatically. The console shows `[bxnde-interface] started (v0.5.5)`.
7. **Set it up in game**:
   - `/interface_config`: HUD, chat, notifications, radial menu, keys.
   - Players: `/hud` (F7) for the HUD editor, `/settings` for their own settings.

**Updating**: download the new version, replace the `bxnde-interface` folder and restart it. Settings and data stay in the database (older data is converted on the first start). The server console tells you when an update is out.

## Commands

| Command | Description |
|---|---|
| `/interface_config` | Settings panel (name configurable) |
| `/hud` (`F7`) | HUD editor (name and key configurable, can be turned off) |
| `F4`, `/radialmenu` | Global radial menu (key and command name configurable, players can rebind the key) |
| `B` / `Y` | Seatbelt / cruise control (players can rebind them) |
| `T` | Open the chat (players can rebind it) |
| `/settings [hud\|chat\|elements\|keys]` | Player settings panel (name and optional key configurable) |
| `/me`, `/do`, `/ooc`, `/looc` | Roleplay chat commands (names, range and colour configurable) |
| `bxnde-interface:resetperms` | Server console: resets the panel permission |

## Permissions

Every action has its own rule on the **Permissions** page of the panel: ACE permissions, framework groups and jobs (`police` = every grade, `police:2` = grade 2 and up). A player matching any part of a rule may do the action. By default every rule allows the `command` ACE (older single rules are copied to every action on the first start).

| Action | What it allows |
|---|---|
| `config` | Open and save the settings window. |
| `staff` | Show the staff entries in the radial menu. |

The `bxnde-interface.admin` ACE and the server console may always do everything. `bxnde-interface:resetperms` (server console) restores the defaults.

```
add_ace group.admin bxnde-interface.admin allow
```

## Security

Every request from a client is checked by the server before it runs (settings on the **Security** page):

- session token per player on every callback and server event
- rate limit per player and smallest gap per request type (spam)
- payload checks: types, size, nesting, numbers
- unknown requests, wrong tokens and actions without any permission are violations
- violations are logged to the console, fire `bxnde-interface:server:violation` (src, kind, detail, count) and the `OnSecurityViolation` hook, and kick the player after a number of them (default 5 in 10 minutes)

## Customisation

`client/custom.lua` and `server/custom.lua` are not escrowed. Returning `false` from a `Can*` hook cancels the action.

- `Custom.OnSecurityViolation(src, kind, detail, count)` (server): after a security violation (kind: `token`, `rate`, `payload`, `unknown`, `permission`).

## Server exports

```lua
exports['bxnde-interface']:GetSettings()          -- current settings
exports['bxnde-interface']:OpenSettings(source)   -- opens the panel (permission checked)
exports['bxnde-interface']:AddChatMessage(target, msg)  -- target: player id or -1; msg: text or { args = { 'Name', 'text' }, color = { r, g, b } }
exports['bxnde-interface']:ClearChat(target)       -- clears the chat of a player or everyone (-1)
exports['bxnde-interface']:IsChatActive()          -- the built-in chat runs
```

The chat also accepts the standard events (`chat:addMessage`, `chatMessage`, `chat:addSuggestion(s)`, `chat:removeSuggestion`, `chat:addTemplate`, `chat:clear`, `chat:addMode`, `chat:removeMode`). Extra optional fields of a message: `tag` (small label before the text), `tagColor` (`#rrggbb`).

## Client exports

bxnde scripts call these through bxnde-bridge (same names on `Bridge`). Every element of a resource
disappears when that resource stops. The optional last `holder` argument of `AddPoint`, `ShowKeyHints`,
`HideKeyHints`, `ShowPlacementPreview` and `HidePlacementPreview` names the resource the call is made for
(bxnde-bridge passes the script that called it).

```lua
local ui = exports['bxnde-interface']

ui:IsOpen()                                   -- the settings window is open
ui:Close()                                    -- closes it

-- HUD elements
ui:Notify('Saved', 'success', 5000, 'Garage') -- type: success | error | warning | info
ui:Notify({ title = 'Garage', description = 'Saved', type = 'success' })
local done = ui:Progress({ label = 'Repairing', duration = 5000, canCancel = true, style = 'circle',
    disableMovement = true, anim = { dict = 'mini@repair', clip = 'fixing_a_ped' }, prop = { model = 'prop_tool_spanner01' } })
ui:IsProgressActive()
ui:ShowTextUI('Open the garage', 'E', { icon = 'car', tone = 'accent' })
ui:HideTextUI()
local id = ui:AddPoint({ coords = vec3(x, y, z), label = 'Garage', icon = 'car', key = 'E', distance = 2.0,
    displayDistance = 8.0, onSelect = function() end, canInteract = function() return true end })
ui:RemovePoint(id)
-- optional: sub = 'second line', color = '#22c55e', style = 'text' (default, 3D text when not in reach) | 'dot'
local text = ui:AddText({ coords = vec3(x, y, z), label = 'Workshop', sub = 'Open 0-24', icon = 'wrench', displayDistance = 15.0 })
ui:RemoveText(text)                          -- passive 3D text: use it instead of GTA markers

-- Menus and dialogs
ui:ShowContext({ title = 'Garage', options = { { title = 'Take out', icon = 'key', onSelect = function(args) end, args = 1 } } })
ui:HideContext()
ui:IsContextOpen()
local answer = ui:Alert({ header = 'Sell?', content = 'This cannot be undone.', type = 'danger' })  -- 'confirm' | 'cancel'
local values = ui:Input('Invoice', { { type = 'number', label = 'Amount', required = true }, { type = 'color', label = 'Colour' } })
ui:ShowRadial({ title = 'Vehicle', items = { { label = 'Engine', icon = 'power', onSelect = function() end } } })
ui:HideRadial()
ui:IsRadialOpen()
ui:AddRadialItem({ id = 'my_item', label = 'Phone', icon = 'smartphone', event = 'my:phone' })  -- global radial menu
ui:RemoveRadialItem('my_item')
local ok = ui:SkillCheck({ 'easy', 'medium', 'hard' }, { 'e' })
ui:IsSkillCheckActive()
ui:CancelSkillCheck()
ui:CloseMenus()                               -- closes every menu and dialog

-- Mode helpers (safe to call every frame: only changes reach the screen)
ui:ShowKeyHints({ title = 'Placing', status = 'Free spot', tone = 'ok',
    keys = { { keys = { 'E' }, label = 'Place' }, { keys = { 'LEFT', 'RIGHT' }, label = 'Rotate', ['or'] = true } } })
ui:HideKeyHints()
ui:ShowPlacementPreview({ coords = vec3(x, y, z + 1.0), ground = vec3(x, y, z), heading = 90.0,
    label = 'Duty', icon = 'clipboard-check', tone = 'ok', radius = 0.5 })   -- tone 'warn' = red
ui:HidePlacementPreview()

-- HUD
ui:SetHudVisible(false)              -- hides the bxnde HUD until the same resource shows it again (or stops)
ui:SetHudStatus('stress', 35)        -- 0-100, when your script owns a status
ui:HasSeatbelt()                     -- true when buckled
ui:IsHudActive()                     -- false when turned off or another HUD runs
ui:OpenHudEditor()

-- Chat and player settings
ui:AddChatMessage('Hello')           -- or { args = { 'Name', 'text' }, color = { r, g, b }, tag = 'INFO' }
ui:IsChatActive()                    -- false when turned off or another chat runs
ui:IsChatOpen()                      -- true while the player types
ui:OpenPlayerSettings('chat')        -- page: hud, chat, elements, keys (optional)
```

Icons: lucide names (`car-front`), FontAwesome classes (`fas fa-car`) or image URLs.

## Events

Server (`AddEventHandler`):

```lua
AddEventHandler('bxnde-interface:server:settingsSaved', function(settings) end)
```

Client (`AddEventHandler`):

```lua
AddEventHandler('bxnde-interface:client:menuOpened', function(view) end)
AddEventHandler('bxnde-interface:client:menuClosed', function(view) end)
AddEventHandler('bxnde-interface:client:refresh', function() end)   -- settings synced
AddEventHandler('bxnde-interface:client:seatbelt', function(buckled) end)
AddEventHandler('bxnde-interface:client:ejected', function() end)   -- thrown out in a crash
```

## Update check

A few seconds after start the resource asks the bxnde store for its newest version and prints the answer in the server console (up to date, or the versions and changes you are missing with the download link). Only the resource name and the running version are sent. Turn it off for every bxnde resource with `set bxnde_versioncheck 0`.

---

<div align="center"><sub><b>bxnde</b> · FiveM scripts · no config files, everything in game</sub></div>
