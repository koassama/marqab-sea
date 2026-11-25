# مرقب – sea design (a separate app with its own sheet)

This app is fully separate from your first Marqab app: its own Google Sheet, its own link, its own secret code.

Sheet: "Marqab Sea budget"
Secret code: see APP_KEY at the top of Api.gs

## 1. Apps Script (in the NEW sheet)
1. Open the "Marqab Sea budget" sheet → Extensions → Apps Script.
   (It already contains a copy of the old script. Replace it.)
2. Replace everything in Code.gs with this folder's `Code.gs`.
3. Replace everything in Api (or create a script file called `Api`) with this folder's `Api.gs`.
4. If there is an `Index.html` file in the script, you can delete it.
5. Save, then Deploy → **New deployment** → Web app. Execute as: **Me**. Who has access: **Anyone**.
6. Copy the new link that ends in `/exec`. It is different from your first app's link.

## 2. GitHub Pages (a NEW repository)
1. Create a new public repository, e.g. `marqab-sea`.
2. Upload `index.html`, `manifest.json`, `sw.js`, the `icons` folder and the `fonts` folder (not the .gs files).
3. Settings → Pages → Deploy from a branch → `main` / root → Save.

## 3. Phone
Open the new GitHub link → Add to Home Screen. Open the app, paste the NEW `/exec` link and this app's secret code.

## Using it
- الخطة: type how much you have, then split it across your pots. Tap **تعديل البنود** to rename, add or remove pots and change their icons.
- المتابعة: type an amount and tap a pot to deduct it.
- **الشهر القادم** starts a new month when your salary arrives. The sheet starts on December 2026.

## Updating later
- Design or screens: replace `index.html` on GitHub.
- Sheet logic: replace `Code.gs` / `Api.gs`, then Deploy → Manage deployments → pencil → New version.
