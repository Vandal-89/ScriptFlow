# ScriptFlow

An index-card scene board for screenwriters, built for iPhone. Open it to see your projects, add or open one, then add acts and scene cards inside it. Everything is saved on the phone and works offline. No account, no server.

## Put it on your iPhone

1. Open the site in Safari: `https://<your-github-username>.github.io/<repo-name>/`
2. Tap Share, then **Add to Home Screen**.
3. Open it from the Home Screen icon. It runs full screen like an app.

## Using it

- **Projects:** the first screen. Tap **New project**, or tap a project to open it. The `...` on a row renames, duplicates, exports or deletes it.
- **Acts:** inside a project, tap **Add act**. The `...` beside an act renames, reorders or deletes it.
- **Cards:** tap **Add scene** in an act. Each card has a scene heading, a short paragraph, a Turn line, characters and a status. Swipe the lane sideways to move through an act, or switch to **List** to scan every scene.
- **Editing:** tap a card. Use the arrows at the top to flip to the previous or next scene, and Move earlier or Move later to reorder.
- **Outline:** project `...` menu, then **Show outline** to copy or share the whole project as text.

## Backups (important)

Scenes live in this phone's browser storage. iOS can clear that storage if the app goes unused for a long time or you clear Safari data. Use project `...` then **Export backup file** now and then, and **Import backup file** on the first screen to restore it.

## Publishing on GitHub Pages

Settings, Pages, Source: **Deploy from a branch**, branch `main`, folder `/ (root)`. The site is plain HTML, so there is nothing to build.

When you change any file, bump `CACHE` in `sw.js` so phones pick up the update.

## Export to Google Docs

Open a project, tap the `...` menu, then **Export script to Google Docs (.docx)**.
The file has a centered title page, scene headings in bold caps, and each scene's description in blue
under its heading (Courier 12pt, US Letter, 1.5" left margin, page numbers top right).
On iPhone, choose **Save to Files** or open it in Google Docs from the share sheet.
On a computer, upload it to Google Drive and open it with Google Docs.
