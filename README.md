# CueNote

A portrait-first, offline-capable presentation cue card app for tablets and phones. No server, database, external font, account, or dependency is required.

## Local use

Open `index.html` directly to use the editor and reader. For PWA and offline-cache testing, serve this directory via a local HTTP server (for example `npx http-server .` if installed). Service workers require HTTPS or localhost.

## GitHub Pages

1. Create a GitHub repository and upload all files in this directory to its root.
2. Go to Settings → Pages → Build and deployment → Deploy from a branch.
3. Choose the main branch and `/ (root)`, then Save.
4. Open the resulting Pages URL while online once and wait for the “Offline ready” status.
5. On iPad, Safari → Share → Add to Home Screen. On supported Android browsers, use the browser's Install app / Add to Home screen option.

The cached app can then open offline. Notes are stored in the current browser/device and are not synced with GitHub. Use Notes → Export backup to save them and Import backup to add them on another device. Clearing browser data may remove local notes and the offline cache.

## Usage

- Type directly into the reading card or its section label; edits save automatically. Previous / Next advances one paragraph, and Next on the last card creates a blank card. Focus mode locks the text and prevents accidental extra cards.
- Sections opens a vertical jump menu. Each cue has a customizable label.
- The custom note picker switches between notes and creates a new note. Notes manages multiple notes. Edit lets you reorder, add and remove cues, or paste a whole script split by blank lines. Lines starting with `#` set section labels.
- A− / A+ adjusts reading text; the sun/moon button switches contrast; Focus removes the top controls.
- Keyboard: Left / Right, Page Up / Page Down, or Space (next). Escape exits the section menu or focus mode.

The two included notes are short editable demonstration scripts, not the user's actual presentations.

