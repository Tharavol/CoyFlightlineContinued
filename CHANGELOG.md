# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
versions follow [Semantic Versioning](https://semver.org/). This continuation
starts a fresh version line at 1.0.0; the original author's
`<expansion major>.<minor>.<build>` scheme is kept only for the 10.0.001 entry
below, which records his release. The supported client version is declared by
`## Interface` in the TOC and is no longer duplicated in the version number.

Addon summary (formerly the TOC's `## X-ReleaseNotes`): Draws a line from your character in the direction you are facing so you can see where a flight will actually take you, on three surfaces: the minimap, the zone map (Shift+M), and the world map (M). Each surface has its own toggle. By default the line is drawn while flying, while skyriding, and while travelling on a flight path, and each of those three triggers can be turned off independently; it is never drawn inside instances, because the game does not report your facing there. Line colour (white, yellow, cyan, magenta, green, or a custom RGB triple), thickness (1-6 px) and opacity (10-100%) are all configurable. Configure under Options > AddOns > CoyFlightline or with /cfl on its own; /cfl status prints current settings, /cfl help lists every command, and /cfl reset restores defaults. Source, issues and release notes: https://github.com/Tharavol/CoyFlightlineContinued

## [1.2.3] - 2026-12-01

### Changed
- Supports World of Warcraft 12.1.7: the TOC Interface is now 120107.

## [1.2.2] - 2026-11-21

### Changed
- Retail only: the TOC declares `AllowLoadGameType: standard`, so World of Warcraft: Forever lists the addon as unavailable for that game type instead of out of date (#36). Forever has no flying.

### Internal

- Removed guards around retail APIs that always exist (`C_PlayerInfo.GetGlidingInfo`, `C_CVar.GetCVarBool`, map-canvas accessors, `EventUtil`, Settings dropdown/header helpers) and the `pcall` around the options panel build, so a broken panel now surfaces as a Lua error (#34)
- Merged the saved-variable copy helpers into one recursive `ns.Merge`, used for defaults, saved-variable loading and `/cfl reset`; moved the TOC's `X-ReleaseNotes` text into this file; trimmed narrative comments (#35)

## [1.2.1] - 2026-08-23

### Fixed

- The flightline could render beneath other map layers (e.g. event overlay pins) in specific zones such as Silvermoon City; the line frame now uses a higher frame strata instead of relying on a frame-level offset (#32)

### Changed

- CI now fails loudly instead of silently skipping the CurseForge upload when `CF_API_KEY` is set but `CoyFlightline.toc` has no `X-Curse-Project-ID` (#33)

## [1.2.0] - 2026-08-11

Adopts the cross-addon slash command standard (#30).

### Changed

- Bare `/cfl` now opens the options panel instead of printing status and the command list; that combination moves to `/cfl status` and `/cfl help` separately
- `minimap`, `zonemap` and `worldmap` now accept an explicit `on`/`off` argument in addition to their existing bare toggle, matching `debug` below
- An unrecognised command now says which word wasn't understood before falling back to help
- `options`/`config`/`gui` no longer also print the panel-unavailable fallback text twice-per-call now that they share one handler; `colour` is a silent alias of `color`
- `PrintHelp` and `PrintStatus` now route every line through `ns.Print`, not just the first
- Only the command word is lowercased for matching; a colour name is lowercased where it's compared, not the whole input up front

### Added

- `debug [on|off]` and `version`
- `config` and `gui` as additional aliases for `options`

## [1.1.4] - 2026-08-11

### Changed

- Add repository link to X-ReleaseNotes now that the repo is public and renamed to CoyFlightlineContinued

## [1.1.3] - 2026-08-11

### Changed

- Bump TOC Interface to 120100 for WoW 12.1.0
- Exclude CHANGELOG.md from the packaged zip
- Add X-ReleaseNotes with the addon summary (repository link held back until v1.1.4)

## [1.1.2] - 2026-08-07

### Changed

- `/cfl status` now shows the actual RGB values when the line colour is
  `custom`, instead of just the word "custom". Previously the only way to see
  what a custom colour actually was was to remember the numbers you set it
  with.

## [1.1.1] - 2026-08-06

No functional changes for players — this release exists to checkpoint the
housekeeping below, not to ship anything new.

### Changed

- **Added an automated test suite for the addon's pure logic** — the ray/circle
  clipping math, facing-to-vector conversion, scale-compensated thickness, the
  saved-variable type filter, and slash-argument parsing. Runs on stock Lua 5.1
  via `busted`, gated in CI alongside luacheck and the TOC validator. The
  in-game checklist in HANDOFF.md is still mandatory — the suite covers pure
  logic only, deliberately excluding the WoW frame API surface (`CreateFrame`,
  `C_Map`, and the surface `Update()` methods stay unmocked).
- Saved-variable loading and slash-argument parsing (`LoadSavedVariables`,
  `HandleNumber`, `HandleColor`) moved out of `Config.lua` into a new
  `Settings.lua`, purely so the test suite above could reach them — they used
  to be locals, unreachable from outside the file. `Config.lua` now calls
  `ns.Settings.*`.
- The version-label derivation in `Core.lua` is now a pure, testable
  `ns.DeriveVersionLabel(raw)` rather than file-scope code, targeting the same
  class of bug as the `vv1.0.1` fix in 1.1.0.

## [1.1.0] - 2026-08-05

### Fixed

- **The minimap line is drawn at the right width when the minimap is rescaled.**
  Thickness is measured in the parent frame's coordinate space, so it has to be
  divided by that frame's effective scale. The map surfaces re-derived this every
  frame because the canvas rescales with zoom, but the minimap set it once at
  style time and then went stale — anyone running a minimap addon that rescales
  the minimap got a line at the wrong width until some unrelated setting change
  forced a restyle. All three surfaces now share one implementation.
- **`/cfl status` reports a usable version on source installs.** `## Version` is
  a packager token that is only substituted when a release is built, so a git
  clone or source zip printed the raw token and a bug report pasted from one
  carried no version at all. It now falls back to `dev`.
- **A release build would have printed its version as `vv1.0.1`.** Releases are
  tagged `v1.0.1` and the packager substitutes the tag verbatim, so the version
  already carries a `v` that the status line was prefixing again. Only ever
  visible in a packaged build, which is why it survived this long.
- Chat messages are prefixed with the display name, "CoyFlightline Continued",
  rather than the addon folder name. Every other user-visible string already
  came from `ns.title`; this one call site had the folder name hardcoded.

### Changed

- **`/cfl` on its own now prints your current settings followed by the command
  list, and the options panel moved to `/cfl options`.** Typing the bare command
  to see what the addon is doing is the more common case; opening a panel is
  worth one extra word. `/cfl status` and `/cfl help` still print their halves
  individually.
- Surfaces now share an `ns.Surface` base metatable holding `IsAvailable`,
  `HideLine`, `ApplyStyle` and `RefreshThickness`. Each adapter previously
  carried its own copies, and the copies had drifted — the minimap thickness bug
  above is exactly that drift. Adapters override only `Update`, so adding a
  fourth surface is now genuinely one adapter plus a registration call.
- The minimap shape and the in-instance check are resolved on
  `PLAYER_ENTERING_WORLD` (and `ZONE_CHANGED_NEW_AREA` for the latter) instead
  of on every frame. This is a consistency change rather than a performance one:
  the rotation CVar next to them was already cached, and the saving is a few
  nanoseconds per frame that nobody will measure. The `OnUpdate` driver itself is
  deliberately unchanged — `IsFlying()` has no event to hang off.
- CI validates the TOC: every listed file must exist, `Core.lua` must load first,
  and `## Interface` must be six digits. Luacheck cannot see the TOC, so none of
  those failures were caught before, and each of them ships an addon that does
  not load.

## [1.0.1] - 2026-08-02

### Fixed

- **The line no longer breaks up into dots on the zone map.** `SetThickness` is
  measured in the parent frame's coordinate space, and the map canvases are
  scaled — the zone map fits a whole zone into a small window, so its canvas
  scale sits well below 1.0 and a nominally 1px line landed on less than one
  physical pixel, which the renderer sampled into a dotted trail. Thickness is
  now divided by the line frame's effective scale (`ns.ScaledThickness`), so the
  drawn width stays constant on screen. Because the canvas is rescaled as the
  map zooms, the map surfaces re-derive it each frame rather than once in
  `ApplyStyle`. The minimap is unscaled, so nothing changes there.

## [1.0.0] - 2026-08-01

First release for WoW Midnight. Effectively a rewrite; the behaviour of the
original is preserved and extended.

### Added

- Flight line on the **minimap**, clipped to the minimap circle and aware of the
  `rotateMinimap` CVar (the line locks to straight-up when the minimap rotates).
  Square-minimap addons are honoured through the community `GetMinimapShape()`
  convention.
- Flight line on the **zone map** (`BattlefieldMapFrame`, Shift+M).
- Options panel under ESC → Options → AddOns → CoyFlightline, built on the
  current Settings API.
- `/cfl` slash commands for every setting, plus `/cfl status` and `/cfl reset`.
- Saved settings in `CoyFlightline_GlobalData` — the TOC declared this variable
  in 10.0.001 but nothing ever wrote to it. Includes a `dbVersion` field for
  future migrations.
- The line is now also drawn while skyriding (`C_PlayerInfo.GetGlidingInfo()`)
  and while travelling on a flight path (`UnitOnTaxi("player")`), both toggleable.

### Fixed

- **The line no longer drifts when the world map is zoomed or panned.** 10.0.001
  parented the line to `WorldMapFrame.ScrollContainer` — the fixed viewport —
  and multiplied normalized map coordinates by the viewport's size, which is
  only correct at default zoom with no panning. The line frame now attaches to
  `mapFrame:GetCanvas()` (`ScrollContainer.Child`), which is the frame that
  actually scales and pans, and is what Blizzard's own map pins use.
- The world map is no longer touched at file scope. Both map surfaces attach via
  `EventUtil.ContinueOnAddOnLoaded`, which is required for the zone map because
  `Blizzard_BattlefieldMap` is load-on-demand.

### Changed

- Updated `## Interface` from `100002` to `120007`.
- Lines are clipped to their container mathematically (ray/rectangle and
  ray/circle intersection in `Core.lua`) instead of being drawn deliberately
  over-long and cropped by `SetClipsChildren`. This removes the
  `5 * (width + height) / 7` hypotenuse approximation and makes the endpoint
  exact on every surface.
- Map lookups use the `MapCanvasMixin` accessors `:GetCanvas()` and `:GetMapID()`
  rather than reaching into `.ScrollContainer` and `.mapID` directly.
- `CoyFlightline.lua` was split into `Core.lua`, `WorldMap.lua`, `Minimap.lua`
  and `Config.lua`. One `OnUpdate` driver now services every surface, with an
  early-out so a grounded player costs almost nothing.
- TOC gained `Version`, `IconTexture`, `Category-enUS` and `X-License` metadata,
  and credits all three contributors.
- Added a `LICENSE` file carrying the MIT license the original was published
  under, with copyright lines for both Coywolf and Tharavol.
- Renamed the displayed title to **CoyFlightline Continued** to make it clear
  this is an unaffiliated community continuation. The addon folder is
  deliberately still `CoyFlightline`, so this installs over the original and
  existing saved settings carry across.

### Notes

- Patch 12.0.0's new "secret values" restrictions target combat information;
  nothing this addon calls is affected. None of the 138 globals removed in 12.0.0
  were used here either.
- `GetPlayerFacing()` remains `#noinstance` and returns `nil` in dungeons, raids,
  battlegrounds and arenas, so the line is simply absent there.

## [10.0.001] - 2023-01-06

Original release by **Coywolf** for WoW 10.0.2, published on
[CurseForge](https://www.curseforge.com/wow/addons/coyflightline).

- Draws a white 1px direction line on the world map while flying, using
  `GetPlayerFacing()` and `C_Map.GetPlayerMapPosition()`.
