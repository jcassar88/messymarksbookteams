# Messy Markbook — Teams App Deployment Guide

## What's in this package

```
messy-markbook-teams/
├── manifest.json        ← Teams app manifest (edit before packaging)
├── config.html          ← Tab configuration page
├── messy-markbook.html  ← The main app (copy from your download)
├── icon-color.png       ← 192×192 full-colour icon
├── icon-outline.png     ← 32×32 white outline icon
└── README.md            ← This file
```

---

## Step 1 — Host your files

You need a publicly accessible HTTPS URL for all `.html` files.

### Option A: SharePoint / SPO (easiest for schools)
1. Go to a SharePoint site your school uses
2. Upload `messy-markbook.html` and `config.html` to a document library
3. Copy the direct file URLs (they'll look like `https://yourschool.sharepoint.com/sites/...`)

### Option B: GitHub Pages (free, quick)
1. Create a free GitHub account and a new repository
2. Upload `messy-markbook.html` and `config.html`
3. Go to **Settings → Pages → Deploy from branch: main**
4. Your URL will be `https://yourusername.github.io/yourrepo/`

### Option C: Azure Static Web Apps (recommended for IT teams)
1. Use the Azure Portal to create a Static Web App (free tier)
2. Deploy via GitHub Actions or the Azure CLI
3. Your URL will be `https://yourapp.azurestaticapps.net`

---

## Step 2 — Edit manifest.json

Open `manifest.json` and replace every instance of placeholder text:

| Placeholder | Replace with |
|---|---|
| `REPLACE_WITH_YOUR_HOSTED_URL` | Your full base URL, e.g. `https://yourname.github.io/markbook` |
| `REPLACE_WITH_YOUR_DOMAIN` | Just the domain, e.g. `yourname.github.io` |
| `REPLACE_WITH_AZURE_AD_APP_ID` | Your Azure AD app ID (optional — only needed for SSO; delete the `webApplicationInfo` block if not using SSO) |

Also edit `config.html` — replace `REPLACE_WITH_YOUR_HOSTED_URL` on line ~67.

---

## Step 3 — Package the app

The Teams app package is a `.zip` file containing exactly:
- `manifest.json`
- `icon-color.png`
- `icon-outline.png`

> ⚠️ Do NOT include `messy-markbook.html` or `config.html` in the zip —
> those are served from your web host, not bundled.

**On Mac/Linux:**
```bash
cd messy-markbook-teams
zip messy-markbook.zip manifest.json icon-color.png icon-outline.png
```

**On Windows:**
Select the three files in Explorer → Right-click → Send to → Compressed (zip) folder

---

## Step 4 — Upload to Teams

### For personal/testing use (sideload):
1. Open Microsoft Teams
2. Click **Apps** in the left sidebar
3. Click **Manage your apps** → **Upload an app**
4. Choose **Upload a custom app**
5. Select your `messy-markbook.zip`
6. Click **Add**

### For your whole school (IT admin):
1. Go to the **Teams Admin Centre** → `admin.teams.microsoft.com`
2. Navigate to **Teams apps → Manage apps**
3. Click **Upload new app**
4. Upload the `.zip`
5. Set **Permission policies** to allow staff access

---

## Step 5 — Add to a Team or Channel

1. Open a Team or channel
2. Click **+** next to the tab bar
3. Search for **Messy Markbook**
4. Configure the tab name and default layout
5. Click **Save**

---

## Tips for classroom use

- **One tab per class** — add the app multiple times across different channels (one per class group)
- **Data persists in the browser** via `localStorage` — it stays between sessions on the same device
- **Export to CSV** after each lesson and paste into Excel for your markbook records
- **Keyboard shortcuts:** Press `1–5` to switch mark type, `E` to erase last mark — great for quick one-handed tapping on a tablet while circulating

---

## Data & Privacy

All data is stored locally in the teacher's browser (`localStorage`). Nothing is sent to any server. If you need shared/cloud-synced data across devices, the app would need a backend — contact your IT team about connecting it to a SharePoint list or Azure Cosmos DB.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| "App not loading" in Teams | Check your URL is HTTPS and the domain is listed in `validDomains` in `manifest.json` |
| Config page doesn't show Save button | Make sure `microsoftTeams.pages.config.setValidityState(true)` is called |
| Icons look wrong | Icons must be exactly 192×192 and 32×32 pixels, PNG format |
| Data lost after clearing browser | Use the Export → Download CSV regularly as backup |
