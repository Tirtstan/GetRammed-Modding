# Publishing to Steam Workshop

One local pack folder publishes as one Steam Workshop item. Test your pack locally first, then upload it from the in-game **Workshop** menu.

## Publish a pack

1. Make sure Steam is running and your pack works locally.
2. Replace `preview.png` in your pack folder with your own PNG icon (required by Steam). New packs and the examples start with the game icon.
3. If your game mode grants any `local:` custom items, publish those item packs first. The mode's upload names them by their Workshop IDs, so your file can keep `local:` for testing.
4. Open **Workshop > Create** and click your pack card.
5. Check the status line. If it says **Needs fixes before publishing**, click it to read the error, fix the file, and save.
6. Use **Edit Title**, **Edit Description** and the visibility picker (**Public**, **Friends only**, **Unlisted** or **Private**). Any `credits` in `manifest.json` are added to the default description; players also see your Steam account as the author.
7. Click **Publish** and confirm. Accept the Steam Workshop legal agreement if prompted.

Once published, the game writes a local `workshop.json` receipt into your pack folder and adds the pack's kind tag.

## Updating a published pack

1. Edit and test your local pack folder as usual.
2. Open the pack card on **Workshop > Create**.
3. Click **Add change notes (optional)** if you want to leave a note, then click **Update**.

Only `manifest.json`, `preview.png` and files referenced by your manifest are uploaded. Local files such as `workshop.json` and notes stay on your machine. If you lose `workshop.json`, click the link button on the pack drawer to re-link the folder to your published Steam item.

## Screenshots and videos

To add more screenshots or videos, open your item's page on Steam Workshop and use **Add/edit images & videos**. Updating from the game keeps them, and only replaces the main image if you changed `preview.png`.

You can change the title, description and visibility in the game or on Steam. The pack drawer shows what is currently on Steam, and **Update** only changes the ones you edited in the game.

## What other players see

- Your own hats and voices always show for you; once published, other players receive your Workshop version while you keep testing from your local folder.
- Other players' Workshop hats, voices, item art/sounds and mode icons follow **Options > Other > Workshop Content** (**Show all**, **Subscribed only**, or **Built-in only**). Gameplay rules for ticked modes and items always apply.
- Any player can hide one machine's Workshop cosmetics from the session menu's **Players** tab with **Hide Workshop Content**.

## Limits and rules

Preview image rules, upload size limits and model/audio checks are in [MOD_REFERENCE.md](../reference/MOD_REFERENCE.md).
