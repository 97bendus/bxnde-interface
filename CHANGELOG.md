# Changelog

## [0.7.0] - 2026-12-21

### Added
- 3D texts without a key: new exports `AddText(data)` and `RemoveText(id)`. Scripts use them instead of GTA markers.
- Points have an optional second line (`sub`), their own colour (`color`) and a small `dot` style.

### Changed
- 3D points are much lighter: the list of nearby points is made twice a second, every frame only the positions of the visible points are sent, and the loop sleeps when nothing is shown.
- Softer press animation of the key prompt.
- Smoother click animation: it always plays to the end, also when the window or the page changes, and pressed buttons come back softly.

### Files
- `CHANGELOG.md`, `README.md`, `fxmanifest.lua`
- `client/modules/api.lua`
- `client/modules/widgets.lua`
- `web/*`

## [0.6.2] - 2026-12-20

### Fixed
- Pages can no longer stay empty when you switch between them very fast.
- Small windows without a logo do not show the same icon twice in the header.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `web/*`

## [0.6.1] - 2026-12-18

### Changed
- Requires bxnde-bridge 0.21.0 or newer.

### Fixed
- The radial menu could be opened while dead or downed; dying now closes it.
- The Integrations page of the settings shows the alert, context, dispatch, input, skill check and weather modules translated in every language.

### Files
- `CHANGELOG.md`
- `client/modules/menus.lua`
- `fxmanifest.lua`
- `locales/*.json`
- `README.md`

## [0.6.0] - 2026-12-18

### Added
- Server side security with its own settings page (Security): session token on every request, rate limit and spam protection, payload checks, unknown trigger detection, permission checks on every admin request. Violations are logged, fire `bxnde-interface:server:violation` and the `OnSecurityViolation` hook, and kick after a number of them.
- Permissions per action: every action (`config`, `staff`) has its own rule with ACE permissions, framework groups and jobs (`police` or `police:2`). The old single rule is copied to every action on the first start.

### Files
- `CHANGELOG.md`
- `README.md`
- `client/modules/nui.lua`
- `client/modules/state.lua`
- `fxmanifest.lua`
- `locales/*.json`
- `server/custom.lua`
- `server/main.lua`
- `server/modules/admin.lua`
- `server/modules/settings.lua`
- `server/permissions.lua`
- `server/security.lua`
- `shared/defaults.lua`
- `shared/utils.lua`
- `web/*`

## [0.5.5] - 2026-12-18

### Fixed
- The look (layout and accent colour) is now the same in every bxnde script. Saving it in the settings of any bxnde script changes it everywhere, so all windows open with the look you picked.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `client/modules/nui.lua`
- `server/modules/admin.lua`
- `server/modules/settings.lua`
- `web/*`

## [0.5.4] - 2026-12-16

### Added
- Update check: a few seconds after start the server console shows if a newer version is out, with the changes you are missing and the download link. Only the resource name and the running version are sent. `set bxnde_versioncheck 0` turns it off.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `README.md`
- `server/modules/version.lua` (new)
- `web/*`

## [0.5.3] - 2026-12-16

### Changed
- Hungarian texts: the last English names are translated.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `locales/*`

## [0.5.2] - 2026-12-16

### Changed
- The radial items of bxnde-animations (animation menu, stop animation) call its exports, so they keep working when its commands are renamed.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `shared/radial.lua`

## [0.5.1] - 2026-12-16

### Added
- The radial menu can also be opened with a command (`/radialmenu` by default). The command name can be changed in the panel, or left empty for no command.
- The radial key and command can be edited on the Radial menu page too.
- Default radial items for the bxnde-animations menu (open the animation menu, cancel the animation).

### Changed
- The default radial key is now `F4`. When the key is changed in the panel, players get the new key even if they already had the old one bound.
- A renamed HUD editor or player settings command works right away, without rejoining.

### Fixed
- Closing a window with `Esc` no longer makes it flash back for a moment. The window now keeps its look while it fades out.

### Files
- `CHANGELOG.md`
- `README.md`
- `client/modules/hud.lua`
- `client/modules/menus.lua`
- `client/modules/player.lua`
- `fxmanifest.lua`
- `locales/*.json`
- `server/modules/settings.lua`
- `shared/defaults.lua`
- `shared/radial.lua`
- `web/*`

## [0.5.0] - 2026-12-16

### Added
- The radial menu has ready-made items: character, clothing, interface, properties, apartment, garages, vehicle (keys, doors, windows, seats), camper, organisation, drug lab, entertainment, mechanic, ambulance and admin.
- New "Radial menu" page in the settings panel: a tree of categories and items with a live preview. Add, move, hide and delete items, or load the default items again.
- Every item can have a name, icon and action (command, client event, server event, export or a built-in action). It can also stay open after use, need a resource, be limited to jobs, show only at a vehicle, or show only to staff.
- Built-in actions: vehicle doors, windows, seats, engine, flip vehicle, seatbelt, taking clothes off and on, player settings and HUD editor.
- Items of resources that are not running are hidden. A category with nothing usable inside is hidden too.
- The HUD editor command can be turned off for players (HUD page > Controls).

### Changed
- The radial menu has a new look that matches the other bxnde menus: a glass disc, items as rounded cards with an icon box, an accent arc that glides to the item under the mouse, a hub that names the item, and key hints under the wheel.
- The whole ring reacts to the mouse, so you only have to point in the right direction. Items slide out from the middle when the menu opens.
- Small wheels (the previews in the settings panel) show icons only.
- The radial key does nothing when the menu has no items, instead of showing a notification.

### Fixed
- Closing the settings panel with `Esc` could open the pause menu and leave the panel frozen on screen without a cursor. The pause key is now ignored for a moment after a window closes, and a window that did not finish closing is removed.

### Files
- `CHANGELOG.md`
- `README.md`
- `client/modules/hud.lua`
- `client/modules/menus.lua`
- `client/modules/player.lua`
- `client/modules/radial.lua`
- `client/modules/widgets.lua`
- `fxmanifest.lua`
- `locales/*.json`
- `server/modules/admin.lua`
- `server/modules/settings.lua`
- `shared/defaults.lua`
- `shared/radial.lua`
- `types/interface.lua`
- `web/*`

## [0.4.0] - 2026-12-16

### Added
- Built-in chat (`T`). It works with every script that uses the standard chat events, and turns itself off while another chat resource runs (chat, qs-chat, ...).
- 8 chat looks: Pro, Classic, Bubbles, Minimal, Cyber, Compact, Glass and Terminal.
- Chat: command suggestions with parameters, message history with the arrow keys, chat modes, colour codes, templates of other scripts, mentions with a soft sound, and a "new messages" button when you scrolled up.
- Roleplay commands `/me`, `/do`, `/ooc` and `/looc`. Each has its own name, range and colour. A name another resource already uses is skipped.
- New Chat page in `/interface_config`: turn on / off, key, default look, character or FiveM names, server ID next to the name, range of normal messages, join and leave messages, blocked words, roleplay commands, message length, spam delay, kept messages, fade time, unknown command message and console log.
- Player settings panel (`/settings`, `/settings chat` opens a page directly). Every player picks their own HUD preset, HUD parts, colour, opacity, minimap (3D tilt, zoom), chat look, place, offset, size, font, background and visibility, and the place of notifications, key prompts and the progress bar. Everything shows live and is saved on the player's PC.
- Each page of the player panel has a "Default" button that goes back to the server default. Closing with unsaved changes asks first.
- The keys page lists every key of the resource and explains how to change one.
- New "Pro" style for every HUD part; it is the new default look.
- New server exports: `AddChatMessage`, `ClearChat`, `IsChatActive`. New client exports: `AddChatMessage`, `IsChatActive`, `IsChatOpen`, `OpenPlayerSettings`.

### Changed
- New chat messages slide in softly, the chat fades in and out smoothly, and the list glides to new messages.
- Sliders in the player panel have a filled accent track, and colours use the bxnde colour picker.

### Files
- `CHANGELOG.md`
- `README.md`
- `client/modules/api.lua`
- `client/modules/chat.lua` (new)
- `client/modules/hud.lua`
- `client/modules/player.lua` (new)
- `fxmanifest.lua`
- `locales/*.json`
- `server/modules/admin.lua`
- `server/modules/api.lua`
- `server/modules/chat.lua` (new)
- `server/modules/settings.lua`
- `shared/defaults.lua`
- `types/interface.lua`
- `web/*`

## [0.3.0] - 2026-12-15

### Added
- Full HUD: status, speedometer, compass, minimap frame, info panel and weapon panel.
- 28 status styles, 14 speedometers, 7 compasses, 10 minimap frames, 6 info panels, 5 weapon panels and 12 presets.
- HUD editor (`/hud`, `F7`): drag and scale every element, live previews, colours, square or round minimap, cinematic mode, design codes to share a look. Saved per player.
- Vehicle: RPM, gear, fuel, engine, lights, indicators, doors, lock, handbrake; altitude and heading in aircraft.
- Seatbelt (`B`) with a crash eject, and cruise control (`Y`).
- Info panel: logo, ID, job, cash and bank with a change animation, player count, clock, radio.
- New HUD page in `/interfaceconfig`: turn on / off, editor command and key, default look, units, what the info panel shows, seatbelt and cruise settings.
- The HUD hides itself while another HUD resource runs (qs-interface, 17mov_Hud, jg-hud, ...). The settings page shows which one.
- The settings panel command is now `/interface_config` (was `/interfaceconfig`).
- New client exports: `SetHudVisible`, `SetHudStatus`, `HasSeatbelt`, `IsHudActive`, `OpenHudEditor`. New events: `bxnde-interface:client:seatbelt`, `bxnde-interface:client:ejected`.

### Files
- `CHANGELOG.md`
- `README.md`
- `fxmanifest.lua`
- `client/modules/api.lua`
- `client/modules/hud.lua` (new)
- `server/modules/admin.lua`
- `server/modules/hud.lua` (new)
- `server/modules/settings.lua`
- `shared/defaults.lua`
- `types/interface.lua`
- `locales/*.json`
- `web/*`

## [0.2.2] - 2026-12-14

### Fixed
- Opening another page in a panel now always starts at the top of the page, so you do not have to scroll back up.
- Long side menus fade out at the bottom when more items are below. The fade goes away when everything fits.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `web/*`

## [0.2.1] - 2026-12-14

### Fixed
- The settings panel tutorial no longer opens when it is turned off in bxnde-bridge.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `web/*`

## [0.2.0] - 2026-12-14

### Added
- Step-by-step tutorial in the settings panel: pages, changing a setting, saving and appearance. Task steps only move on when you really did them. Restart it any time with the cap button in the toolbar.
- The tutorial follows the bxnde-bridge setting (every open, only until finished once, or never). Needs bxnde-bridge 0.15.0 for the setting; without it the tutorial shows on every open.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `locales/ar.json`
- `locales/cs.json`
- `locales/de.json`
- `locales/en.json`
- `locales/es.json`
- `locales/fr.json`
- `locales/hu.json`
- `locales/it.json`
- `locales/nl.json`
- `locales/pl.json`
- `locales/pt.json`
- `locales/ro.json`
- `locales/ru.json`
- `locales/sv.json`
- `locales/tr.json`
- `web/*`

## [0.1.0] - 2026-12-12

### Added
- First release. The bxnde UI moved here from bxnde-bridge: notifications, progress bar, text UI, interaction points, context menu, alert, input dialog, radial menu, skill check, key hints and placement preview.
- Settings panel (`/interfaceconfig`) with positions, progress style, radial key and appearance. Every element has a live preview and a test button.
- Exports for every element, so any resource can use them directly.
- 15 languages.

### Files
- `CHANGELOG.md` (new)
- `README.md` (new)
- `client/*` (new)
- `fxmanifest.lua` (new)
- `locales/*` (new)
- `server/*` (new)
- `shared/*` (new)
- `types/*` (new)
- `web/*`
