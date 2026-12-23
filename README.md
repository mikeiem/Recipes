# Recipe Box

**Your printed recipe pages, on the iPad.** Flip through them like the stack on the counter, remember what you made recently so dinners don't repeat, and find recipes that use what's already in the fridge.

**▶ Live app: https://mikeiem.github.io/Recipes/**

It's one self-contained `index.html` file (HTML, CSS and JavaScript together), with nothing to install and no build step. It's made for the iPad (both orientations) and works on a phone or a computer too.

## Get started on the iPad

1. Open the link in **Safari**, tap **Share → Add to Home Screen**.
2. Open **Recipe Box from the Home Screen** and add pages there. (On iPhone and iPad the Home Screen app keeps its own saved data, separate from Safari, and Safari may clear website data that isn't used for a while.)
3. Tap **➕ Add → Choose scans** and pick the scanned pages. Or tap **Try sample recipes** to look around first.

## How it works

- **📖 Recipes**: every page as a card. Search for any word (*chicken*, *soup*), tap a tag, or sort by *Not made in a while*. Tap a card to open the page.
- **Reading a recipe**: a recipe with typed ingredients and steps opens as large, clean text: servings and times at the top, then ingredients (tap one to tick it off while you cook) and numbered steps. Tap **📄** (or press `V`) to see the original scanned page, and tap it again to go back. A recipe that's only a scan opens on the page. Swipe left or right to flip to the next recipe. Pinch or double-tap to zoom. The screen stays on while a recipe is open.
- **📤 Send** (in an open recipe) texts, emails or AirDrops it to someone: a typed recipe goes as words, a scanned page goes as a picture. It starts with the version you're looking at, and you can switch before sending.
- **🍳 We made this** logs the meal for today (*Other day* changes the date, and you can add a note). Anything made in the last 14 days (you can change this) is marked **Made recently**.
- **🗓️ Recently made**: what you've had over the past weeks, old favorites to bring back, and recipes you haven't tried yet.
- **🥕 Fridge**: tap what you have, and it lists the recipes that use it, fewest missing ingredients first. Pantry basics (salt, oil, butter, flour…) never count as missing.
- **✏️ Edit**: title, ♥ favorite, tags, the recipe itself (serves, prep, cook and total time, ingredients one per line, steps one per line), main ingredients for the Fridge, notes, the website it came from, and pages (turn, reorder, add or remove). In the ingredients or steps, a line ending in `:` (like `For the dressing:`) becomes a heading, and a step starting with `Note:` or `Tip:` shows as a tip.
- **🎲 Surprise me** opens a random recipe you haven't made recently.

## Scanning the recipe pages

- **Format**: PDF, with **searchable PDF / OCR turned on** if the scanner offers it. Color, **300 dpi**. JPG is fine too.
- **One recipe per file.** A two-page recipe goes in one PDF (or pick both JPGs and choose *All files are one recipe*).
- **File names**: name a file after the recipe if you can (`Chicken Tortilla Soup.pdf`) and that becomes its title. Numbered names like `Scan_0001.pdf` are fine. For searchable PDFs the app takes the title from the biggest text on the page.
- With a searchable PDF the app also reads the page's words, so search finds recipes by any ingredient. It fills in the main ingredients and the website from the page when it can.
- **Getting them onto the iPad**: put the files in one folder (for example *iCloud Drive → Recipe Scans*), or AirDrop them to the iPad, then *➕ Add → Choose scans → Browse*. You can pick many at once.

Reading PDFs uses [PDF.js](https://mozilla.github.io/pdf.js/), which the app downloads the first time a PDF is added (from cdnjs). JPG and PNG scans need no internet at all.

## Swapping recipes with Paprika users

Recipe Box reads and writes the recipe files of [Paprika Recipe Manager](https://www.paprikaapp.com/), so you can trade recipes with friends who use Paprika.

- **From Paprika:** in Paprika, share a recipe, or export several. Save the `.paprikarecipe` / `.paprikarecipes` file to Files (from AirDrop, Mail or Messages), then tap **➕ Add → 🌶️ From Paprika**. The title, categories (as tags), ingredients, directions, notes, times, servings, rating, website and photo all come across. Recipe Box lays the recipe out as a printed page with the photo, so it flips like everything else. A recipe already in the box is skipped, not added twice.
- **To Paprika:** open a recipe, then **ⓘ details → 🌶️ Send to Paprika** (share sheet: AirDrop, Messages, Mail). To send many, use **⚙︎ Settings → Send … to Paprika**, which sends all recipes, or the ones you've searched or filtered to. A scanned page goes to Paprika as the recipe's photo. Typed ingredients, steps, servings and times go across as text.

- **Recipe sent as plain words** (for example, Paprika's email or copied text): copy all the words, then tap **➕ Add → 📋 Paste a recipe** and paste. Recipe Box picks out the title, times, servings, description, ingredients, directions, nutrition and website, and lays it out as a printed page. It still works if the line breaks got lost in the email. Check the title afterwards: when everything arrives on one line, a Paprika category can end up on the end of it (for example *Caprese Skewers App*), so fix it with ✏️ Edit.

Paprika doesn't publish its file format. Recipe Box follows the format other open-source tools have worked out (each recipe is gzip-compressed JSON, and a set is a zip of those), and it was checked against a real file sent from Paprika on a Mac.

**Asking a Paprika friend for a recipe:** in Paprika on the Mac, open the recipe, click **•••**, then **Share → Email**. Paprika attaches the `.paprikarecipes` file, which brings the photo too. Copying and pasting only sends the words.

## Your data

Everything is saved **only on the device** (in the browser's IndexedDB). Nothing is uploaded anywhere.

In **⚙︎ Settings**:
- **Save full backup** saves every page, title, tag and meal into one `.json` file. Keep it in Files or iCloud Drive.
- **Send my recipes to someone** makes a file of all your recipes (or the ones you've searched or filtered to) to email, text or AirDrop. The other person opens the app from its link and taps **➕ Add → Recipes someone sent me**. Your meal log, shopping list and favorites are left out, and the pages are made a little smaller. A big collection is split into files small enough to email.
- **Send to my other iPad** opens the share sheet, so you can AirDrop the backup to a second iPad.
- **Save notes only** is a small file with titles, tags, ingredients and the meal log, for keeping two iPads that already have the same pages in step.
- **Restore or merge a backup** adds what's in a backup file. Nothing on the device is deleted, and the newest edit of each recipe wins.

## Keyboard shortcuts (with a keyboard)

| Key | Action |
|---|---|
| `←` `→` `Space` | Previous / next recipe |
| `C` | We made this (today) |
| `F` | Favorite |
| `E` | Edit details |
| `I` | Show or hide details |
| `S` | In a recipe: send it to someone |
| `V` | Typed recipe / scanned page |
| `+` `−` `0` | Zoom in / out / fit |
| `/` | Search |
| `1`–`4` | Recipes / Recently made / Fridge / Add |
| `S` | Surprise me |
| `,` | Settings and backup |
| `?` | Help |
| `Esc` | Close |

