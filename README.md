# AI Studio Playground

A small, browser-based code editor for pasting HTML, CSS, or JavaScript, viewing a live preview, and optionally asking Gemini to edit the code. The app is a static site: there is no project build step or application server.

## Features

- Paste or type source code in the editor; the preview updates automatically.
- Preview HTML, CSS sample output, and standalone JavaScript in a sandboxed iframe.
- Upload a local text/code file, download the current editor contents, or share/copy them.
- Optional Gemini AI Agent for code changes. You provide your own Gemini API key.
- Save the editor contents in this browser using `localStorage`.
- Responsive layout and installable PWA support with a web app manifest and service worker.

> This is a front-end playground, not a full development environment. Python, Java, backend/server code, databases, and packages requiring a build tool are not executed by the browser preview.

## Repository contents

| File | Purpose |
| --- | --- |
| `index.html` | Main editor, preview, styles, and client-side application logic. |
| `manifest.json` | PWA name, display settings, theme, and icon metadata. |
| `sw.js` | Service worker for caching the app shell and supporting offline page loading. |
| `icon.svg` | Scalable app/favicon artwork currently referenced by the page and manifest. |
| `studio-v2.html` | Standalone alternate Studio interface. |
| `code-view.html` | Standalone code-view interface. |
| `ai_studio_cross_platform_guide.html` | Standalone cross-platform guide page. |
| `LICENSE.md` | Proprietary-use and redistribution terms. |

## Run locally

### Option 1: Open the page directly

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Paste HTML, CSS, or JavaScript into the editor.
4. View the output in **LIVE PREVIEW**.

Core editing and preview work without an API key. Browser restrictions may prevent PWA installation or service-worker features when the page is opened as a `file://` URL.

### Option 2: Start a local static web server

From the repository directory, run one of these commands:

```bash
# Python 3
python -m http.server 8000
```

Then open <http://localhost:8000>.

Alternatively, use any static-file server or editor extension that serves the folder over `http://localhost`.

## Publish with GitHub Pages

1. Open the repository on GitHub and go to **Settings → Pages**.
2. Choose **Deploy from a branch** as the source.
3. Select the publishing branch and the repository root (`/`).
4. Save the settings and wait for GitHub Pages to publish the site.
5. Open the published HTTPS URL and test editor, preview, upload/download, and install behavior.

The manifest and service worker use relative paths, so the app is intended to work from a project-site subpath as well as a domain root. PWA installation/service workers require a secure context—HTTPS or localhost.

## Use the editor

1. Paste your HTML into **CODE EDITOR**. The box starts empty; use **Upload** to load an existing file.
2. Edit the source. The preview refreshes automatically.
3. Use **Download** to save the current editor contents. The extension is selected from the detected code type; unrecognized text is saved as `.txt`.
4. Use **Share** to open the browser's share sheet where supported, or copy the text as a fallback.
5. Your source is stored in this browser's local storage for recovery on that browser/device. It is not automatically synchronized to other devices.

### Preview support

- **HTML:** a full HTML document is shown directly; an HTML fragment is placed inside a basic document.
- **CSS:** CSS is applied to a small sample page so you can inspect styling.
- **JavaScript:** standalone JavaScript runs in the sandboxed preview and can write output using `console.log`.
- **Other text/code:** displayed as source text; it is not executed.

The preview iframe has a sandbox. Features requiring broader browser permissions or remote services may not work there. Do not paste code you do not trust.

## Optional Gemini AI Agent setup

1. Create or select a Gemini API key through [Google AI Studio](https://aistudio.google.com/app/apikey).
2. In the app, expand **Gemini API key** and paste your key.
3. Enter a specific instruction in the **AI Agent** box, such as `Make the heading blue and keep the rest unchanged`.
4. Press **Send** and review the returned code in the editor and preview.
5. Clear the key from the field when finished, especially on a shared device.

The key is entered by the user and is held in the page while it is open; this app does not intentionally save it to local storage. When you use the agent, the current source and instruction are sent from your browser to Google's Gemini API using that key. Google controls API availability, quotas, pricing, and applicable data handling. Do not include passwords, private credentials, or confidential code in prompts. A key used in a public client-side website can be inspected by someone with access to that page/device; use appropriate API restrictions and monitor the key in Google AI Studio.

## App icon and high-resolution PNG assets

The repository currently includes **`icon.svg`**, a scalable vector icon, and the PWA manifest points to that SVG. There is no PNG app icon in the repository at present. SVG remains crisp at different sizes; if you need PNG exports for stores, social previews, or platforms that do not accept SVG, export the artwork from `icon.svg` as transparent PNGs at the target dimensions (for example 192×192, 512×512, or a 1200×630 social image). Check each platform's current image-size requirements before publishing. Do not rename an SVG file to `.png`; it must be genuinely exported/converted to PNG.

## Data, privacy, and security notes

- The code editor contents are saved in this browser using `localStorage`; clearing site data removes that saved copy.
- The editor's local browser storage is not a cloud backup. Download important work separately.
- The Gemini key is not stored by the app, but it is present in page memory while entered and is sent to Google's API when the agent runs.
- HTML/CSS/JavaScript previews execute in a sandboxed iframe. A sandbox is a useful boundary, not a guarantee that arbitrary code is safe; only run trusted source.
- The service worker caches the app shell for repeat/offline page loading. AI requests still need network access.
- Never put secrets into source code, prompts, or a public repository.

## Troubleshooting

- **Preview is blank or unexpected:** confirm the pasted content is browser HTML/CSS/JavaScript and check for syntax errors. Try a complete HTML document.
- **AI agent does nothing:** check that a Gemini key is entered, the prompt is not empty, and the browser has network access; then review any status message and your Google API quota/key settings.
- **Install option is missing:** use HTTPS or localhost and a compatible browser. Installation prompts vary by browser and operating system; some require using the browser's menu.
- **Old version still appears:** refresh the page. The service worker may have a cached copy; close and reopen the tab or clear this site's cached data if needed.
- **Work disappeared:** check the same browser and device. Local storage does not sync and may be removed when browser site data is cleared.

## License

See [`LICENSE.md`](LICENSE.md). The repository states that the software is proprietary and restricts copying, redistribution, and third-party deployment without written permission. This README does not grant additional rights.
