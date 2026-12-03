# Hat packs

A hat pack adds a 3D model to the goat's head. Keep your working mesh in your modeling tool and export a self-contained glTF 2.0 `.glb` with embedded textures.

## Make a hat pack

1. Open **Workshop > Create** and click **New Pack**.
2. Set **Pack Type** to **Hat**, pick a built-in hat to copy starting placement from, click **Edit Name**, then click **Create Hat Starter**.
3. On the pack drawer, click **Open folder**.
4. Export your hat as `model.glb` into that folder beside `manifest.json`.
5. Open `manifest.json` in your text editor. Hover over `model` fields for editor help, adjust `offset`, `rotation` or `scale` if needed, set `"hidesHorns": true` if your hat replaces the horns, and save.
6. Saved edits reload automatically on the **Create** tab. If the card says **Needs fixes**, click it and click the status line to read the error, then fix and save.
7. Open **Customisation** and select your hat on your goat to check how it sits.

If you edit the `.glb` while wearing the hat, switch to another hat and back to reload the model.

## Example

See [examples/Hats/tilted_crown/](../examples/Hats/tilted_crown/) for a working hat pack that uses `offset`, `rotation` and `scale` to tilt and resize a crown.

## Playing with others

Other players see a local hat only if they have a pack with the same folder name. Publish the pack so everyone gets it through Steam Workshop; see [Publishing](publishing.md).

## Field reference and limits

File format rules, texture and triangle budgets, placement ranges, and `preview.png` requirements are in [MOD_REFERENCE.md](../reference/MOD_REFERENCE.md#hat) and [hat.schema.json](../reference/hat.schema.json).
