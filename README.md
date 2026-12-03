# Studio planner

A to-scale planner for my studio (séjour, about 22 m²). It runs in the browser: drag furniture, resize it, edit doors, the closet and the WC, and look at the room in 3D.

**Live site:** `https://YOUR-USERNAME.github.io/studio-planner/` (put your GitHub username in place of YOUR-USERNAME)

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole planner: page, styles and code in one file |
| `layout.json` | *(optional)* Your layout. A browser with nothing saved yet starts from it |
| `README.md` | This guide |

## How saving works

- Everything you change is **saved automatically in the browser you use**. It is still there after you close the page, and after the site is updated.
- Each browser and each computer keeps its **own** copy. To move your layout:
  1. On the old computer: **Backup & layout code → Download backup file**.
  2. On the new computer: **Backup & layout code → Open backup file**.
- To make **every** new computer start with your layout, upload that backup file to this repository and name it `layout.json` (see below).
- Saved named layouts (**Layouts → Save**) also live in the browser. Download a backup file now and then to be safe.

## Turning the website on (first time only)

1. On github.com, open this repository → **Settings** → **Pages**.
2. Under **Build and deployment**, set **Source** to *Deploy from a branch*, **Branch** to `main` and the folder to `/ (root)`, then click **Save**.
3. Wait about a minute, then refresh the Pages settings. GitHub shows the site's address at the top.

## Changing the planner

Every change you save to `main` updates the live site automatically, usually within a minute or two. Refresh the page to see it. Your saved layout is not affected.

**Option 1: edit it yourself on github.com**
- Small change: open `index.html`, click the **pencil** icon, edit, then click **Commit changes**.
- More comfortable editor: on the repository page, press the `.` key. That opens a code editor in the browser (github.dev). Edit, then use **Source Control** on the left to commit.
- Useful places in `index.html`:
  - Furniture list and default sizes and colours: search for `const CAT=`
  - Starting positions of the closet, WC and doors: search for `const defFx=`
  - Sample layouts: search for `const PRESETS=`
  - Wall colour choices: search for `const WALLS=`
- If something breaks, open the file's **History** and copy back an older version.

**Option 2: ask Claude**
- In **Claude Code** (desktop app, or on the web at claude.ai/code connected to your GitHub), open this repository and describe the change, for example *"add a dresser 120×50 to the furniture list"*. Claude edits `index.html` and pushes the change, and the site updates.
- In a plain Claude chat, paste `index.html` and ask for the change. Then replace the file's contents on GitHub with the new version Claude gives you.

## Updating `layout.json`

This repository starts with a `layout.json`. To replace it with your latest layout:

1. In the planner: **Backup & layout code → Download backup file**. You get a file such as `studio-layout-2026-12-03.json`.
2. On your computer, rename that file to `layout.json`.
3. On github.com, in this repository: **Add file → Upload files**, drop it in, and commit. It replaces the old one.

Browsers that already have a saved layout keep their own. To load `layout.json` on such a browser, use **Open backup file** with it.
