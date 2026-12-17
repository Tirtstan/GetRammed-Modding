# Modding GET RAMMED

Build custom hats, goat voices, game modes and items for [GET RAMMED on Steam](https://store.steampowered.com/app/4612760/) with plain files and JSON. No SDK or custom scripts required. Modding needs the full game; the Demo is not supported.

## What you can mod

- **Hats** ([guide](guides/hats.md), [example](examples/Hats/tilted_crown/)): a 3D `.glb` model placed on the goat's head.
- **Voices** ([guide](guides/voices.md), [example](examples/Voices/grunts_only/)): `.ogg` or `.wav` clips for grunts, wails, falls and deaths.
- **Game modes** ([guide](guides/game-modes.md), [examples](examples/GameModes/)): remix existing rules, effects and triggers.
- **Items** ([guide](guides/items.md), [example](examples/Items/turbo_syringe/)): mystery-box items built from existing effects, with optional custom art and pickup sound.

For example, a complete low-gravity Deathmatch mode ([`examples/GameModes/low_gravity/manifest.json`](examples/GameModes/low_gravity/manifest.json)) is just:

```json
{
  "$schema": "../../_reference/game-mode.schema.json",
  "formatVersion": 1,
  "type": "game-mode",
  "displayName": "Low Gravity Deathmatch",
  "description": "Deathmatch with floaty moon gravity for everyone.",
  "extends": "deathmatch",
  "rules": {
    "player-effects": {
      "everyone": [{ "type": "gravity", "multiplier": 0.4 }]
    }
  }
}
```

## Find your Mods folder

Open **Main Menu > Workshop > Create** (also in the **Pause** menu) and click **Mods Folder**.

Local packs are in:

- **Windows:** `%USERPROFILE%/AppData/LocalLow/Hyrax Studios/GET RAMMED/Mods`
- **macOS:** `~/Library/Application Support/Hyrax Studios/GET RAMMED/Mods`

The Mods folder is split into `Hats/`, `Voices/`, `GameModes/` and `Items/`. Each pack is one folder with a `manifest.json`. The folder name identifies the pack locally.

## Workflow

1. Open **Workshop > Create** and click **New Pack**.
2. Pick a **Pack Type**, choose a template, click **Edit Name** and click **Create**.
3. On the pack drawer that opens, click **Open folder** and open `manifest.json` in your text editor (we recommend an IDE like VS Code, Cursor, Zed, etc.).
4. Edit using schema autocomplete (IDE only) and hover help, then save.
5. Saved edits, including model and sound files, reload automatically on the **Create** tab and in a lobby.
6. If a pack card says **Needs fixes**, open it and click the status line to read the error (line, column, JSON path, expected vs actual), then fix and save.

For a full list of pack errors or a mode or item's expanded **Resolved definition**, press **F8** and open the **Mods** debug tab.

## Guides, examples and reference

- Guides: [Hats](guides/hats.md), [Voices](guides/voices.md), [Game modes](guides/game-modes.md), [Items](guides/items.md), [Publishing](guides/publishing.md)
- Examples: [examples/](examples/). Copy an example folder into the matching folder in your Mods folder (for example `examples/Items/turbo_syringe` into `Mods/Items/`) and change it from there.
- Built-in manifests: opening **Workshop > Create** or a lobby writes full manifests for every built-in mode and item to `Mods/GameModes/_examples/` and `Mods/Items/_examples/` for reference.
- Field reference and limits: [MOD_REFERENCE.md](reference/MOD_REFERENCE.md). The game also writes this reference as `mods.md`, with the schemas, to `Mods/_reference/`. Pack errors point to that copy.
- Schemas: [hat](reference/hat.schema.json), [voice](reference/voice.schema.json), [game-mode](reference/game-mode.schema.json), [item](reference/item.schema.json)
