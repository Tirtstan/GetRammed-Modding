# Voice packs

A voice pack replaces any combination of goat sounds: `grunts` (impacts and dashes), `wails` (airborne launches), `falls` (fast falls) and `deaths` (knockouts). Any category you leave empty uses the built-in goat sounds.

## Make a voice pack

1. Open **Workshop > Create** and click **New Pack**.
2. Set **Pack Type** to **Voice**, pick a built-in voice for example clips, click **Edit Name**, then click **Create Voice Pack**.
3. On the pack drawer, click **Open folder**.
4. Replace the starter `.wav` files with your own `.ogg` or `.wav` clips in the same folder. Exporting mono `.ogg` keeps pack sizes small; stereo clips are mixed to mono when loaded.
5. Open `manifest.json` in your text editor and update `grunts`, `wails`, `falls` and `deaths` to list your files. Omit or empty any category you want to keep built-in, then save.
6. Saved edits reload automatically on the **Create** tab. If the card says **Needs fixes**, click it and click the status line to read the error, then fix and save.
7. Open **Customisation**, select your voice on your goat, and test it in play.

## Recording tips

- Trim silence from the start and tail so hits feel snappy.
- Record at any comfortable level: the game evens out each clip's volume to match the built-in goat. It can't fix clipping, distortion or background noise, so keep recordings clean.
- Want a whisper goat or a louder meme goat? Set `volumeDb` in `manifest.json` to make every clip quieter or a bit louder than the built-in goat.
- Make wails and falls sound distinct, since a fall can interrupt a wail.
- Publish only recordings you have permission to share, and credit sources in `credits`.

## Example

See [examples/Voices/grunts_only/](../examples/Voices/grunts_only/) for a minimal pack that replaces only `grunts` and leaves the other categories built-in.

## Playing with others

Other players hear a local voice only if they have a pack with the same folder name. Publish the pack so everyone hears it through Steam Workshop; see [Publishing](publishing.md).

## Field reference and limits

Clip counts, duration caps, sample rates, file sizes and `preview.png` requirements are in [MOD_REFERENCE.md](../reference/MOD_REFERENCE.md#voice) and [voice.schema.json](../reference/voice.schema.json).
