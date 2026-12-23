# Release notes

## 1.9.0 - 2026-12-23

### Improved

- Newer AI models to pick from: Claude Sonnet 5.6, Claude Opus 5.6 and GPT-6.2 Sol, at the same prices. Households using the versions before them switch automatically.
- Minor fixes and updates.

### Fixed

- Security fixes in the web server Trovami runs on. Updating is recommended.

## 1.8.0 - 2026-11-13

### New

- Rotate an item's photo a quarter turn with Rotate photo on its page.

## 1.7.0 - 2026-11-13

### New

- Add a keyword to many items at once, or take one off: select them in the Inbox or on a keyword's page.
- A keyword's page can show its items as photos, like a location's.

### Improved

- Minor fixes and updates.

## 1.6.0 - 2026-11-06

### New

- Household owners can have the AI find similar keywords on the Keywords page and merge them: leave words out, pick or type the name, then merge.

### Improved

- The AI adds fewer keywords to new items, only ones that help find them, and reuses more of the household's existing keywords.

## 1.5.0 - 2026-11-06

### New

- Browse your locations in the phone's find mode: start from the top, go into a location to see the locations inside it and everything stored there.

## 1.4.0 - 2026-11-06

### New

- The phone app has a find mode: search your items, open the Inbox or a location, and rename an item or edit its keywords. Scanning a tag or label in find mode shows what's stored there.
- Delete an item from the phone.
- Move an item on the phone by scanning the tag or label of where it goes.

## 1.3.1 - 2026-11-05

### New

- Press Ctrl+C on an item's page to crop its photo.

### Fixed

- Going from a keyword back to the Inventory returns to the last location you had open.

## 1.3.0 - 2026-11-05

### New

- Crop an item's photo right on its page.
- Choose the language for the AI's names and keywords, per household: English, Dutch, French, German, Italian, Portuguese or Spanish.
- Translate a household's item names, notes and keywords into its language in one go.
- Use the Left and Right arrow keys to go to the previous or next item.

### Improved

- The phone app's camera picture is smaller and shows exactly what the photo will show, with the buttons and details beside it instead of on top.

### Fixed

- The "All keywords" link on the Inventory page now always opens the list.

## 1.2.0 - 2026-11-04

### New

- Select several items on a location's or keyword's page to move or delete them together.
- The item page has buttons to go to the previous or next item at the same location.

### Improved

- After adding a location you stay where you are, with the new location visible in the tree.
- The New location form starts with the kind you used last.
- Inventory opens the location you last picked.

### Fixed

- Bitwarden no longer fills the mail server, backup and AI key passwords.

## 1.1.0 - 2026-11-04

### New

- Typing a keyword now suggests the ones you already use, so you can reuse them.
- Keywords can have a color, which shows wherever they appear.
- Pin a keyword to keep it in the menu below the Inbox, even with no items.
- Every item you add gets the keyword "new", so you can go through what came in. It comes off by hand, or after 30 days; each household's owner can change or turn off the days.
- When the AI isn't sure what an item is, it adds the keyword "unsure", so you can find and check those items.
- The phone app's location lists have a refresh button.
- A keyword's page shows all the keywords of its items, and you can remove any of them right there.

### Improved

- New location and Edit location are now the same form, with notes, keywords and a photo in both.
- Pages use the full window width, and the location tree is wider.
- Household settings and QR labels moved into the household menu.
- Keywords save as soon as you press comma or Enter, or remove one, without pressing Save.
- The item page has a Close button that takes you back to where you came from.
- On phones, Cancel and Save stay in sight in long dialogs.

### Fixed

- Bitwarden no longer tries to fill fields that aren't logins, like AI keys and invite addresses.

## 1.0.1 - 2026-11-02

### New

- You can connect a phone by typing the code from Profile, as well as by scanning it.

### Improved

- When the phone app can't connect, the message now says why.

### Fixed

- The phone app can connect to a server on your local network on Android 17.
- Scanning a pairing code now shows the scanned server address on the sign-in form.
- Behind a reverse proxy, redirects stay on https.

## 1.0.0 - 2026-11-02

First version of Trovami.
