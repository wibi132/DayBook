# Daybook desktop app

Daybook is a web app you install like a normal desktop app. It opens in its own window, works offline and keeps your data on your computer.

## 1. Put it online (free, one time, about 10 minutes)

1. Sign in at github.com (create a free account if needed).
2. Click **New repository**, name it `daybook`, choose **Public**, then **Create repository**.
3. Click **uploading an existing file** and drag in every file from this folder: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`. Click **Commit changes**.
4. Open **Settings** then **Pages**. Under **Branch**, pick `main` and `/ (root)`, then **Save**.
5. After a minute, your app is live at `https://YOUR-USERNAME.github.io/daybook/`.

Only the app code is public. Your notes and tasks never leave your computer.

## 2. Install it on your computer

- **Chrome or Edge (Mac or Windows):** open your app link, then click the install icon at the right end of the address bar (or menu, then **Install Daybook**). It gets its own window, a Dock or taskbar icon, and appears in Launchpad or the Start menu.
- **Safari on Mac:** open the link, then **File** then **Add to Dock**.

## 3. Use it safely

- Data is stored inside the browser profile on that computer. Your MacBook and Windows laptop each keep their own separate data until sync is added in Release 0.3.
- At the bottom of the Today screen, click **Back up now** once a week. The backup lands in your Downloads folder as a `.json` file.
- **Restore from a backup** brings data back, or moves it to the other laptop.
- Clearing your browser's site data for this app erases your entries. Keep backups.

## 4. Updating the app later

1. Replace `index.html` in your GitHub repository with the new version.
2. In `sw.js`, change `daybook-v1` to `daybook-v2` (and so on) and upload it too.
3. Reopen the app twice. The second launch shows the new version.

## Shortcuts

- `/` jumps to the capture box.
- `Esc` closes an open note or task.
- `Tab` in a note indents a line, which turns an action item into a subtask.
