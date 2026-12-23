# HoverVerse Monthly Price Calculator

An internal HoverVerse tool for turning hardware and monthly service costs into a customer-ready quote and a printable order document.

## What's in this folder

```
hoververse-price-calculator/
├── index.html                 # The calculator + order document app (single page, two views)
├── license-agreement.html     # Hover OS™ Software License Agreement (linked from the order document)
├── purchase-agreement.html    # HoverVerse Purchase Agreement (linked from the order document)
├── robots.txt                 # Blocks search engine indexing (this is an internal tool)
├── .htaccess                  # Apache config for GoDaddy hosting (HTTPS redirect, caching)
└── assets/
    ├── hoververse-logo-light.svg   # White wordmark, used on dark backgrounds (navbar, letterhead)
    ├── hoververse-logo-dark.svg    # Black wordmark, for light backgrounds if you need it elsewhere
    └── favicon.svg                 # Browser tab icon
```

There is no build step — it's plain HTML/CSS/JS. Tailwind CSS and Google Fonts load from their public CDNs at runtime, so the pages need an internet connection to look right (they will on any real web host).

## How it works

1. **Calculator screen** — enter HoverVerse's internal cost for each hardware item and each monthly service, with a vendor SKU and description for each. Set your margin percentage. By default, margin is only applied to hardware; check "Also apply the margin above to monthly fees" if you want margin applied to recurring fees too.
2. Fill in the customer and quote details (name, quote #, dates, notes).
3. Click **Generate Order Document** to switch to the second screen, a formatted order document with HoverVerse's letterhead, line items, totals for the selected term, and signature blocks for both parties.
4. The order document links to the **Purchase Agreement** and **License Agreement**. The customer (or whoever is preparing the order) must check the acceptance box before the **Print / Save as PDF** button is enabled — this records an on-screen acceptance timestamp on the printed document. Re-generating the order (e.g. after editing numbers) resets that acceptance, so it can't be carried over silently to a changed quote.
5. **Print / Save as PDF** opens the browser print dialog; choosing "Save as PDF" produces a clean, letterhead-only printout (navigation and buttons are hidden automatically).

### Connecting to the Financial Model (OneDrive Sync)

The calculator can directly update the **HoverOS Financial Model** (`Project Calculator` input sheet and `Committed Quote Log`) whenever a quote is produced and committed to the archive:

1. **Connect Workbook**: Click the **"Connect Excel (.xlsx)"** button in the top status bar. Select your workbook (`HoverOS_Financial_Model_SANDBOX.xlsx` or the production model from your synced `OneDrive - Hoververse` folder).
2. **Auto-Sync on Archive**: When you click **Save Quote to Archive** (or **Commit & Sync to Excel Now**), the calculator updates:
   - Staging cells in `Project Calculator` (`Project ID`, `Client`, `Date`, `Status = "Quoted"`, Hardware BOM, and Margin) so downstream pro forma forecasts (Assumptions, Revenue Forecast, Dashboard) immediately recalculate.
   - Appends or updates the quote row in the **Committed Quote Log** (row 70+).
3. **OneDrive Sync**: Because the file is written directly in your local OneDrive synced folder, the OneDrive sync client immediately detects the change and pushes it to SharePoint / cloud co-authors within seconds.
4. **Excel Desktop Lock Protection**: If someone has the workbook open in Excel Desktop with an exclusive write lock, the calculator displays a clear warning prompt allowing you to retry or download an updated `.xlsx` copy. (Note: Viewing in Excel Online never locks the file).
5. **Switching between Sandbox and Production**: Click **"Switch File"** in the top bar anytime to toggle between the Sandbox and Production workbooks.

### Updating the agreements

`license-agreement.html` and `purchase-agreement.html` were generated from the Word documents you provided (dated 2026-07-13). If either agreement is revised, regenerate the HTML page from the updated Word doc (or edit the HTML directly) — the calculator itself doesn't need to change since it just links to these pages.

### Filling in the remaining letterhead detail

The order document's "From" block already has HoverVerse's legal name, address, and email (pulled from the License Agreement). The phone number is still a placeholder — open `index.html`, search for `docFromPhone`, and replace `[Add phone number]` with your number.

## Publishing

This is a static site — no server-side code, no database, no build process. Upload the whole folder as-is.

### Option A — GoDaddy (cPanel / shared hosting)

1. Log in to your GoDaddy hosting account and open **cPanel** (or the **Hosting** tab → **Manage**).
2. Open **File Manager**, navigate to `public_html` (or a subfolder if you want the tool at a sub-path, e.g. `public_html/pricing`).
3. Upload every file and folder from `hoververse-price-calculator/` into that directory (drag-and-drop, or upload a zip and use "Extract").
4. Make sure `index.html` ends up directly inside the folder you chose (not nested one level deeper inside an extra folder).
5. The included `.htaccess` will redirect visitors to HTTPS automatically — GoDaddy issues a free SSL certificate for your domain by default; if HTTPS isn't active yet, turn it on under **Security → SSL** first.
6. Visit your domain (or subdomain/subfolder) to confirm it loads.

You can also upload via FTP/SFTP with a client like FileZilla using the credentials from your GoDaddy hosting dashboard.

### Option B — Kinsta (static site hosting)

1. In **MyKinsta**, go to **Static Sites** → **Add site**.
2. Choose to deploy from a Git repository (Kinsta connects to GitHub/GitLab/Bitbucket) or use their manual upload option if available on your plan. The simplest path:
   - Push this folder to a new Git repository.
   - In MyKinsta, connect that repository, leave the build command empty (there's nothing to build), and set the **publish directory** to the repository root (where `index.html` lives).
3. Kinsta will deploy and give you a `*.kinsta.app` URL immediately; add your own domain under the site's **Domains** tab once you're ready.
4. Kinsta serves everything over HTTPS automatically.

### Recommended: restrict access

Because this tool shows HoverVerse's internal costs, consider putting it behind a login before sharing the link outside the sales team:

- **GoDaddy/cPanel:** use **Directory Privacy** (cPanel → Security) to password-protect the folder.
- **Kinsta:** static sites support IP allowlisting from the site's dashboard, or you can front the site with a simple HTTP auth via a Kinsta edge/CDN rule.

Neither is set up in this scaffold — add one before publishing if the link won't be fully private.
