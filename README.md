# Field Incharge — Invoice Generator (GitHub Pages + Google Sheets)

A standalone, single-file `index.html` invoice studio paired with a Google Apps Script (`code.gs`) backend so you can host on **GitHub Pages**, **Vercel**, or **Google Sites** while storing all invoices, line items, business profiles, and service presets in your own Google Sheet.

## Files Included
- `index.html` — Complete standalone frontend (no build step required).
- `code.gs` — Google Apps Script backend that auto-creates `INVOICES`, `LINE_ITEMS`, `BUSINESS_PROFILE`, and `SERVICE_CATALOG` tabs.

## 1. Set Up Google Sheets Backend (`code.gs`)
1. Create a new Google Sheet (e.g., `Field Incharge Invoices`).
2. Go to **Extensions → Apps Script**.
3. Delete any starter code, paste the entire contents of `code.gs`, and click **Save**.
4. *(Optional)* Set a custom passphrase in `CONFIG.API_SECRET` if you want token protection.
5. Select `setupSheets` from the function dropdown and click **Run** (approve permissions once). This creates and formats all 4 tabs and seeds your Field Incharge service catalog.
6. Click **Deploy → New deployment → Web app**:
   - **Execute as:** `Me`
   - **Who has access:** `Anyone`
7. Click **Deploy** and copy the Web App URL (`https://script.google.com/macros/s/.../exec`).

## 2. Connect & Deploy `index.html` on GitHub Pages
1. **Option A (Recommended for your team):** Open `index.html`, find `DEFAULT_GAS_URL` near the top of the `<script>` section, and paste your Web App URL there (and `DEFAULT_API_SECRET` if used).
2. **Option B (Runtime config):** Leave `DEFAULT_GAS_URL` blank and paste the Web App URL inside the **Saved → Google Sheets Sync** panel in the app UI (saved in browser storage).
3. Push `index.html` to your GitHub repository and enable **Settings → Pages → Deploy from a branch (`main` / root)**.

## How Sync Works
- **Connect & Sync Now** pulls your saved `BUSINESS_PROFILE`, `SERVICE_CATALOG` (editable directly in Google Sheets!), and recent `INVOICES` into the app.
- **Save** stores the invoice locally and (when connected) upserts it into `INVOICES` and `LINE_ITEMS`.
- **Save as Default Profile** syncs your company details, theme, bank/UPI info, and signature to `BUSINESS_PROFILE` so every device gets the same defaults.
- All requests use an 8-second timeout and gracefully fall back to local browser storage if offline.
