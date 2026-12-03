# Item packs

An item pack combines existing effects into a mystery-box reward or a mode-granted item. Start from a built-in item with `extends` or build one from scratch. You can also add a custom `.glb` model and pickup sound.

## Make an item pack

1. Open **Workshop > Create** and click **New Pack**.
2. Set **Pack Type** to **Item**, pick a **Base item**, click **Edit Name**, then click **Create Item Pack**.
3. On the pack drawer, click **Open folder** and open `manifest.json` in your text editor.
4. Edit `effects` or other fields using schema autocomplete and hover help, then save.
5. Start a local host lobby. Saved edits reload automatically while in the lobby.
6. If the pack shows **Needs fixes** on the **Create** tab, open it and click the status line to read the error, then fix and save.
7. Open the host lobby **Items** pool, tick your item, and apply (or grant it from a game mode's `trigger-effects`).

## How `extends` works for items

With `extends`, omitted fields inherit from the built-in item, so `{ "extends": "syringe", "durationSeconds": 12, ... }` is a longer syringe. Arrays such as `effects` replace the entire inherited list. Setting a field to `null` removes the inherited choice, such as `durationSeconds`, `visual`, `model` or `pickupSound`.

## How long an item lasts

All of an item's `effects` start together and stop together:

1. Set `durationSeconds` to end the item after that many seconds. Leave it out and the item lasts until the goat is knocked out, or until every effect has finished by itself.
2. Set `"untilHit": true` to end the item at the goat's next successful hit, like Golden Horns.
3. Set `visual` to show built-in art on the goat while the item lasts.
4. Set `"waitForGrounded": true` to hold the item until the goat lands.

Set `weight` to make the item more or less common in the mystery box.

## Custom art and pickup sound

Add a `model` block in the same `.glb` format as [hat packs](hats.md) to wear custom art while the item is active. Add `pickupSound` with an `.ogg` or `.wav` beside `manifest.json` to replace the pickup sound. The game evens out its volume to match the built-in pickup sounds. Both work independently of `presentation`.

## Example

See [examples/Items/turbo_syringe/](../examples/Items/turbo_syringe/) for an item that extends `syringe` with a longer speed and charge-rate boost. Full manifests for every built-in item are also written to `Mods/Items/_examples/` when you open **Workshop > Create** or a lobby.

## Playing with others

Ticked items and items required by ticked modes share their rules with every player in the lobby. Custom item models and pickup sounds are shared only through Steam Workshop; until downloaded, players see and hear the item's `presentation` fallback. See [Publishing](publishing.md).

## Field reference and limits

All item fields, effects, built-in content names, audio/model rules and session caps are in [MOD_REFERENCE.md](../reference/MOD_REFERENCE.md#item) and [item.schema.json](../reference/item.schema.json).
