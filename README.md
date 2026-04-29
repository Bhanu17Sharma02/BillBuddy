# BillBuddy | Vibe Code

**Reimbursement, simplified.** An internal tool by Tarento Technologies.

A 100% browser-based tool to process Uber and Rapido PDF bills and generate
a filled travel reimbursement Excel sheet matching the company template.

**Nothing is sent to any server.** All PDF parsing and Excel generation
happens inside your browser using `pdf.js` and `ExcelJS`.

## Files

```
travel_app_static/
├── index.html            # The whole app (HTML + CSS + JavaScript)
├── template.xlsx         # Company reimbursement template (bundled)
├── tarento-logo.svg      # Optional — auto-loaded if present
├── netlify.toml          # Deployment config (only needed for Netlify)
└── README.md
```

## Adding the Tarento logo

Drop a file named **`tarento-logo.svg`** (or `.png`/`.jpg`) into the same
folder as `index.html`. The app auto-detects and displays it in the top bar.
If no file is present, a fallback "T" mark renders instead.

Accepted filenames (first match wins): `tarento-logo.svg`, `tarento-logo.png`,
`tarento-logo.jpg`, `logo.svg`, `logo.png`.

For the navy-on-dark top bar background, a **white or transparent-background
logo** works best.

## Run locally

Just open `index.html` in your browser. That's it.

> **Note:** Some browsers block `fetch('template.xlsx')` when opening
> the file directly via `file://`. If it fails, either:
> - Use the **"Use custom template"** button to upload `template.xlsx` manually, or
> - Run a tiny local server:
>   ```bash
>   # In the travel_app_static folder:
>   python3 -m http.server 8000
>   # Then open http://localhost:8000
>   ```

## Deploy to Netlify (the easy way)

1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag the entire `travel_app_static` folder onto the page
3. Done — Netlify gives you a live URL like `your-app-xxxx.netlify.app`

## Deploy to Netlify (via Git)

1. Push the folder to a GitHub repository
2. On Netlify, click **"Add new site" → "Import an existing project"**
3. Select your repo, leave build command empty, set publish directory to `.`
4. Deploy

The included `netlify.toml` ensures the `.xlsx` file is served with
the correct MIME type.

## Other hosting options

This is just static files, so it works anywhere:

- **GitHub Pages**: push to a repo, enable Pages in settings
- **Vercel**: drag-and-drop deploy at vercel.com
- **Cloudflare Pages**: connect repo or upload folder
- **Any web host**: just upload the files via FTP

## Updating the template

Replace `template.xlsx` in the folder with your new template. The app
will use whatever you put there. (Or use the "Use custom template" button
in the UI to upload one ad-hoc.)

If your template uses different cells, edit these constants in
`index.html` inside the `buildExcel()` function:

| Cell | Field |
|------|-------|
| `B11` | Employee Name |
| `B13` | Date Submitted |
| `B15` | Manager Name |
| `A19:C34` | Date / Amount / Description rows |
| `B35` | `=SUM(...)` total |

## How the parsing works

| Provider | What it extracts | From |
|----------|------------------|------|
| Rapido | Date | "Mar 30th 2026, 10:01 AM" header |
| Rapido | Amount | "Selected Price ₹ 279" |
| Uber   | Date | "Mar 10, 2026" top-right header |
| Uber   | Amount | "Total ₹221.02" (the final paid amount) |

If a bill format changes, edit the regex patterns in `parseRapido()` /
`parseUber()` inside `index.html`.

## Adding more providers

Add a new parser function in `index.html`:

```js
function parseOla(text) {
  const result = { provider: 'Ola', date: null, amount: null, ride_id: null };
  // ... your regexes here
  return result;
}
```

Then add Ola detection in `detectProvider()` and a label in
`getReceiptLabel()`.
