# Game mode packs

A game mode pack remixes the game's existing rules, effects and triggers. Start from a built-in mode with `extends` and write only what changes.

## Make a game mode

1. Open **Workshop > Create** and click **New Pack**.
2. Set **Pack Type** to **Game Mode**, pick a **Base game mode**, click **Edit Name**, then click **Create Game Mode**.
3. On the pack drawer, click **Open folder** and open `manifest.json` in your text editor.
4. Add or tweak rules under `rules` using autocomplete and hover help from `$schema`, then save.
5. Start a local host lobby. Saved edits reload automatically while in the lobby.
6. If the pack shows **Needs fixes** on the **Create** tab, open it and click the status line to read the error, then fix and save.
7. Open the lobby **Modes** list, tick your mode, and apply.

Changes saved during a match apply when you return to the lobby.

## Write only what's different

With `extends`, omitted base settings inherit from the built-in mode:

- Rule settings merge field by field.
- Setting a rule to `null` removes that rule from the base mode.
- `player-effects` targets merge one by one, and each target's effect list replaces the base list. Set a target to `null` to remove it.
- Arrays (`onKnockout`, `onRamHit`, `every`, `onRoundStart`, `effects`) replace the entire base array.

## Examples

- Single tweak: [examples/GameModes/low_gravity/](../examples/GameModes/low_gravity/) adds low gravity for everyone onto Deathmatch.
- Remixing rules: [examples/GameModes/knockout_hill/](../examples/GameModes/knockout_hill/) widens the hill in King of the Hill and adds knockout points.
- Granting a custom item: [examples/GameModes/turbo_delivery/](../examples/GameModes/turbo_delivery/) gives everyone a custom item on a timer.
- Built-in modes: full manifests for every built-in mode are written to `Mods/GameModes/_examples/` when you open **Workshop > Create** or a lobby.

## Granting custom items

Triggers can also give every goat something when the round begins (`onRoundStart`), or when they respawn (`onKnockout` with `"who": "victim"`). Trigger effects include hazards, summoned goats and sticky bombs, so a mode can drop them without making an item.

A `trigger-effects` entry's `item` can be a built-in item name, a local item (`local:<folder>`), a Workshop item (`workshop:<id>`), or `random` for a normal mystery-box spin. Ticking the mode shares its custom items automatically. Publish each local item before the mode; the mode's upload then names it by its Workshop ID while your file keeps `local:`. See [Publishing](publishing.md).

## Playing with others

Only the host needs a local game mode installed. Ticking the mode sends its complete rules to every player in the lobby.

## Field reference and limits

All base settings, rules, targets, effects, built-in names, defaults and limits are in [MOD_REFERENCE.md](../reference/MOD_REFERENCE.md#game-mode) and [game-mode.schema.json](../reference/game-mode.schema.json).
