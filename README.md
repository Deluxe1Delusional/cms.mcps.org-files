# cms.mcps.org-files

This repo is **not a website.**  
It’s the storage bucket for all the files (games, assets, scripts, CSS) used by [cms.mcps.ct.ws](https://cms.mcps.ct.ws).

The site fetches files straight from here using GitHub’s raw file links.  
If `cms.mcps.ct.ws` gets blocked, I can copy this repo to another host and point the site there instead.

---

## How it works

- Files in this repo live under normal folders like `games/`, `assets/`, `scripts/`, etc.
- The actual website never serves them directly — it **fetches them** from the raw GitHub link:

```
https://raw.githubusercontent.com/Deluxe1Delusional/cms.mcps.org-files/main/<path-to-file>
```

Examples:
```
https://raw.githubusercontent.com/Deluxe1Delusional/cms.mcps.org-files/main/games/snake/index.html
https://raw.githubusercontent.com/Deluxe1Delusional/cms.mcps.org-files/main/assets/style.css
```

- The site then loads those files (e.g. into an `<iframe>` or via `<script>`/`<link>` tags) and runs them in the browser.

---

## Repo layout

```
cms.mcps.org-files/
├─ games/          # Each game lives in its own folder
│  └─ snake/
│     └─ index.html
├─ assets/         # Shared images, styles, audio, etc.
├─ scripts/        # Shared JS
├─ styles/         # Shared CSS
└─ README.md
```

---

## Loader usage (example)

On the site side, you only need to build URLs like this:

```js
function getFileUrl(path) {
  return `https://raw.githubusercontent.com/Deluxe1Delusional/cms.mcps.org-files/main/${path}`;
}

// Example: load a game in an iframe
const gameFrame = document.createElement("iframe");
gameFrame.src = getFileUrl("games/snake/index.html");
document.body.appendChild(gameFrame);
```

Now all you reference is `getFileUrl("...")` instead of hardcoding raw URLs.

---

## Mirroring / fallback

If GitHub itself gets blocked:

1. Clone this repo:
   ```bash
   git clone https://github.com/Deluxe1Delusional/cms.mcps.org-files.git
   ```
2. Push it somewhere else (GitHub Pages, Netlify, private server, whatever).
3. Change your `getFileUrl()` base URL to point to that new host.

Example:
```js
const BASE = "https://cdn.example.com/cms-files/";
function getFileUrl(path) {
  return `${BASE}${path}`;
}
```

---

## Notes

- **No PHP.** GitHub won’t run server-side code. This repo is **static files only.**
- Keep paths **relative inside each game** so they don’t break when moved.
- If you mirror to another host, make sure it serves correct MIME types for `.js`, `.css`, etc.
- This repo is meant as a **file bucket / CDN**, not a full standalone site.

---

## License

MIT License. Do whatever you want, just don’t be stupid about it.
