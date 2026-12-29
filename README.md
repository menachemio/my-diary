# My Diary
A static, install-first, local-first diary. No build step, dependencies, OAuth client or paid server. Google Apps Script is an optional private-data backend; the frontend is generic.

## 1. Publish the frontend
Create a dedicated public GitHub repository (e.g. my-diary). Upload the **contents** of this directory to its root, not the directory itself. In Settings → Pages choose Deploy from a branch, main, / (root), and Save. Open the HTTPS Pages URL after deployment. Never upload real setup text, keys or diary exports. The backend source is safe to publish; it contains no secrets.

## 2. Set up the sheet
Create a dedicated Google Sheet under your account. Extensions → Apps Script. Replace Code.gs with backend/Code.gs and save. Select initializeDiary and Run; authorize access. Reload the spreadsheet to see Diary Admin. The script creates an Entries tab with ID, Timestamp, Type, Value, Food. Do not rename it or change headers. Apps Script needs spreadsheet access to open the designated sheet by ID; the code fixes that ID in Script Properties. It is not a Google-enforced per-file API permission. Do not add other script editors or share the sheet as Editor unless they are trusted administrators (bound script editors can modify the backend).

Deploy → New deployment → Web app. Execute as Me; Who has access: Anyone (including anonymous, not just Google-account users). Copy the /exec URL. If your account policy does not offer anonymous access, this design cannot work as-is. After code changes, edit deployment and select a new version.

Generate a secret with a password manager or run `openssl rand -hex 32` on your computer. In the sheet choose Diary Admin → Create setup text / rotate key. Paste the /exec URL and then the secret. Copy the JSON shown in the dialog. One shared key per deployment in this MVP; rotating it invalidates previous keys. No actual secret is committed to GitHub. Send the setup text privately, preferably separately from the public URL. Anyone holding it can read, modify and delete the diary. Revoke from Diary Admin if needed.

## 3. On the iPhone
Open the Pages URL in Safari → Share → Add to Home Screen → Open as Web App (if shown) → Add. Exit Safari, open the new My Diary icon. The app detects standalone launch and shows setup instead of install instructions. Paste the entire JSON setup text and tap Connect diary. No Google login. The app also supports browser/local-only use. It cannot detect installation from the original Safari tab reliably. Install first because Safari and home-screen app storage can be separate.

## 4. Test before relying on it
- Add a test calorie entry and a weight. Confirm rows in the sheet and the saved-to-Google status.
- Close and reopen the installed app online once, then turn on airplane mode. Open it again, add/edit/delete entries. Check local persistence. Restore internet while the app is open; verify the sheet updates and no duplicate IDs appear.
- Revoke the key and verify sync fails without losing local entries; rotate key and reconnect with fresh setup text.
- If connection fails, check anonymous access, /exec URL, and authorization. A simple text/plain POST avoids preflight, but Apps Script redirects/CORS must be verified in the actual Safari deployment. Do not use no-cors: it cannot read acknowledgments.

## Design/limitations
The app stores an IndexedDB snapshot containing entries, pending operations and connection settings, and caches static files with a service worker. Entries save locally before network sync. Sync on launch, foreground, reconnect, every minute while visible, and after changes; not guaranteed while closed. Upserts/deletes are idempotent by ID; last applied edit wins across devices (not a conflict-resolution system). The backend serializes sync via a script lock and rewrites the dedicated data tab for small personal diaries. Do not simultaneously edit it manually during sync. Direct sheet edits need valid IDs, timestamps and values. The app displays Hebrew calendar dates using the civil date (not sunset-aware). Historical entries are not imported; past dates can be entered manually. Charts use first daily weigh-in and recorded calorie days; incomplete days may be included. No external analytics/tracking. JSON export excludes the key. Local storage may be cleared by the OS; sync is the durable copy. Revocation does not erase previously cached data. Public endpoint requests consume Apps Script quotas; this is not a hardened multi-tenant service. Client-side bearer key is not secure hardware storage. Do not add third-party scripts to the PWA. Frontend and backend JavaScript syntax checked, but no live Google deployment or physical iPhone test was performed.
