# Pehli: installable app

These files are the whole app. Put them online once (free), then anyone can install Pehli from the link.

## Put it online (about 5 minutes, no coding)

1. Go to github.com, sign in, and click **New repository**. Name it `pehli`, choose **Public**, and click **Create repository**.
2. On the new repository page, click **uploading an existing file**. Drag in all the files from this folder (the files themselves, not the folder), then click **Commit changes**.
3. Open **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, Branch to **main** and **/ (root)**, then click **Save**.
4. Wait a minute. Your app's address will be `https://YOUR-USERNAME.github.io/pehli/`.

Only the app's code goes to GitHub. Nobody's salary or budget is ever uploaded: each person's numbers stay on their own device.

## Install it

- **Android (Chrome):** open the link, then tap **Install** on the Pehli card, or use menu ⋮ → **Install app**.
- **iPhone (Safari):** open the link, tap the Share button, then **Add to Home Screen**.
- **Laptop (Chrome or Edge):** open the link and click the install icon in the address bar.

Pehli then opens from its own icon, full-screen, and works offline.

## Moving your data

Data is saved on each device. To move it: Payday tab → **Copy backup** on the old device, then **Restore from backup** on the new one. This also moves your plan from the Claude version into the app.

## Updating the app later

Upload the changed files to the same repository, and change `pehli-v1` in `sw.js` to `pehli-v2` (then v3, and so on). Installed apps pick up the update the next time they open.
