# Changelog

Versioning follows [Semantic Versioning](https://semver.org/): **MAJOR** for breaking command/config changes, **MINOR** for new backward-compatible features, **PATCH** for fixes with no new user-facing behavior.

## 1.6.0 — 2026-09-20

### Added
- Per-player cooldowns and use limits: `/sign command cooldown <seconds>`, `/sign command limit player|total <uses>` and `/sign command limit reset`. Usable-once and once-a-day signs, or "first N players" signs. Counters are persisted, and cleared when the sign is broken.
- Command delays: `/sign command delay <ticks>` pauses the command list, so one sign can run a countdown or a timed sequence.
- Command order: `/sign command order sequential|random|cycle` - run every command in order (default), one random command per trigger, or the next command per trigger round-robin.
- Live placeholders in animated frames: `{online}`, `{max}`, `{time}`, `{date}`, `{daytime}` and `{day}` refresh automatically.
- `/sign inspect` and an inspect wand (`/sign wand inspect`) showing everything a sign does: commands, triggers, limits, usage, animation, menu and Discord.
- Trigger log: player-caused triggers (click, menu, proximity) are written to `config/omnisign/triggers.log` and shown by `/sign log [count]`. Controlled by the new `logTriggers` config option (default on).
- `/sign command list` now marks signs with a non-default order or limits, and shows delays as "wait N ticks".

### Changed
- Refused clicks (cooldown, limit) have no side effects: Discord notifications and commands only fire once a click is allowed.
- Animated signs now redraw whenever their rendered text changes, not only when the frame index does, which is what makes live placeholders work.

## 1.5.0 — 2026-09-20

### Fixed
- Clients without the mod no longer receive OmniSign data: sign data used to ride along in every chunk/sign packet, causing `unknown or non-serializable data attachment omnisign:...` log spam and extra packet weight.
- "Hidden" commands are now genuinely hidden from client-side inspection.

### Changed
- Sign data is stored in a per-dimension world data file instead of on the sign block entities. Existing worlds migrate automatically the first time each chunk loads.

## 1.4.0 — 2026-09-14

### Fixed
- Sign chains used raw world coordinates (`@chain x y z`), which turned out to be too easy to mistype with zero feedback when wrong. Chain resolution failures are now logged instead of failing silently.

### Added
- Chain targets are now identified by a small permanent ID instead of coordinates: `/sign command id` shows a sign's ID, and `/sign command chain <id>` links to it.
- `/sign wand`: a chain wand — right-click two hidden-command signs to link them without typing anything.
- `/sign command list` now shows a sign's chain ID and describes chain entries as "chains to sign #N".

## 1.3.0 — 2026-09-14

### Added
- Scheduled signs: `/sign command schedule <ticks>` / `off` fires a sign's hidden commands on its own timer.
- Sign chains: a sign can trigger another sign's hidden commands, cascading up to 8 hops deep. Cycle-safe. Works from every trigger path.
- `/sign command list` now shows a `every <n>t` tag for scheduled signs and highlights chain entries.

### Changed
- All command execution now routes through a single shared executor so chains behave identically regardless of what triggered them.

## 1.2.0 — 2026-09-14

### Added
- Proximity-triggered signs: `/sign command proximity <radius>` fires automatically for any player who walks within range, once per approach.
- `/sign command list` now shows a `proximity <radius>` tag.

## 1.1.0 — 2026-09-14

### Added
- Redstone-triggered signs: `/sign command redstone on|off` fires automatically when powered, with no click needed.
- `/sign command list` now shows a `redstone` tag.

## 1.0.1 — 2026-09-14

Initial release.

### Added
- Hidden commands attached to a sign, run on right-click, with no length limit and never shown to players.
- Classic inline `[cmd]`/`[pcmd]` marker shorthand for quick commands with no setup.
- Dry-run testing to preview a sign's behavior without a second account.
- Clickable, paginated chest-style menus with named, lored, item-icon buttons.
- Animated sign text with full `&`-color-code support.
- Discord webhook notifications, sent synchronously.
- Reusable templates capturing a sign's full setup.
- Undo reverting up to 20 steps back per player.
- Export/import to back up and restore every OmniSign sign's data.
- Permission nodes (`omnisign.edit`, `omnisign.trigger`).
- Automatic visual cues: hidden-command signs glow magenta, inline marker signs glow cyan.
- Styled, color-coded chat feedback for every `/sign` command.
