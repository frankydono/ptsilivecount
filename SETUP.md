# Dashboard Setup Instructions

## Google Sheet Structure

Your sheet needs two columns (headers must match exactly):

| branch | count |
|--------|-------|
| Quezon Institute Compound | 142 |
| Albay Chest Clinic and Dispensary | 87 |
| ... | ... |

---

## Option A — Sheety API (Recommended, easiest)

1. Go to https://sheety.co and sign in with Google.
2. Paste your Google Sheet URL → Sheety generates an API endpoint.
3. Enable **GET** requests for your sheet.
4. Copy the endpoint URL (looks like `https://api.sheety.co/abc123/yoursheet/sheet1`).
5. In `dashboard.html`, find the `CONFIG` block and set:
   ```js
   SHEETY_URL: "https://api.sheety.co/YOUR_PROJECT_ID/YOUR_SHEET_NAME/sheet1",
   USE_CSV: false,
   ```

---

## Option B — Google Sheets CSV Export (No account needed)

1. Open your Google Sheet.
2. File → Share → **Publish to web**.
3. Choose the sheet tab → **Comma-separated values (.csv)** → Publish.
4. Copy the published URL.
5. In `dashboard.html`, find the `CONFIG` block and set:
   ```js
   // CSV_URL: "https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID/export?format=csv&gid=0",
   USE_CSV: true,
   ```
   Uncomment the `CSV_URL` line and paste your URL.

---

## Option C — Google Sheets API v4 (Advanced)

1. Go to https://console.cloud.google.com → Enable **Google Sheets API**.
2. Create an API key (restrict to Sheets API).
3. Make your sheet **publicly readable** (Share → Anyone with link → Viewer).
4. Replace the `fetchSheety()` function in the script with:
   ```js
   async function fetchSheety() {
     const SHEET_ID = "YOUR_SHEET_ID";
     const API_KEY  = "YOUR_API_KEY";
     const RANGE    = "Sheet1!A:B";
     const url = `https://sheets.googleapis.com/v4/spreadsheets/${SHEET_ID}/values/${RANGE}?key=${API_KEY}`;
     const res = await fetch(url);
     const json = await res.json();
     const [headers, ...rows] = json.values;
     const mapped = rows.map(r => ({
       [CONFIG.BRANCH_COLUMN]: r[0],
       [CONFIG.COUNT_COLUMN]:  r[1],
     }));
     return mapRows(mapped);
   }
   ```

---

## Column Name Customization

If your sheet uses different column headers, update these in `CONFIG`:
```js
BRANCH_COLUMN: "branch",  // your actual column header
COUNT_COLUMN:  "count",   // your actual column header
```

## Auto-Refresh

Change `AUTO_REFRESH_MS` to control how often data refreshes:
- `60000` = every 60 seconds
- `0` = disabled (manual refresh only)
