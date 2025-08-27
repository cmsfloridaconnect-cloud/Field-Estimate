# Field Estimator — Tree & Property Services

A simple **static web app** you can host on **GitHub Pages** to estimate tree work and related services.  
It calculates labor, equipment, materials/permits/travel/other, subtotal, margin-based sell price, and profit.  
Optional **AI Assist** can pre-fill sections from a natural-language job description (bring your own OpenAI API key).

## Features
- Multiple sections per estimate (e.g., "Tree removal", "Canopy lift", etc.)
- Editable **Rate Cards** (per service type): non‑skilled $/hr, skilled $/hr, default equipment $/day, default margin
- Auto calculations: Labor total, Equipment total, Subtotal, Margin %, Sell price, Profit
- Save to History (in your browser), Export CSV, Print-friendly view
- Import/Export rate cards as JSON
- **AI Assist**: describe the job → get suggested sections (crew sizes, hours, equipment, costs, margin)
- Everything runs client-side — ideal for GitHub Pages

> ⚠️ **Important:** The AI key is stored in the browser (localStorage). Do *not* publish your key in the code.  
> For teams, set up a simple proxy endpoint (Cloudflare Worker, Netlify Function, etc.) to keep your key server-side.

## Quick Start (GitHub Pages)

1. **Create the repo**
   - On GitHub, click **New repository**.
   - Name it something like **field-estimator**.
   - Keep it **Public** (required for free Pages).
   - Click **Create repository**.

2. **Upload files**
   - Drag-and-drop `index.html` (and this README) into the repo and **Commit**.

3. **Enable Pages**
   - Go to **Settings → Pages**.
   - Under **Source**, choose **Deploy from a branch**.
   - Branch: `main`, Folder: `/ (root)`.
   - Click **Save**. Wait ~1–2 minutes for the site to build.

4. **Open your site**
   - The URL will be shown on the Pages screen, like `https://YOUR-USERNAME.github.io/field-estimator/`.

## How to Use (Explain-it-like-I’m-5)

- **Settings**: click the **Settings** button. Paste your OpenAI key (if you want AI). Click **Save**.  
- **Rate Cards**: click **Rate Cards** tab. Edit your service types and default pricing/margins. Click **Reset defaults** to start over.
- **Estimate** tab:
  - Fill **Project name**, **Address**, and **Global margin** (like `0.30` for 30%).
  - Click **Add Section** for each piece of work.
  - For each section, pick a **Service type** and fill the counts/hours/costs.
  - The app computes **Labor**, **Equipment**, **Subtotal**, **Sell**, **Profit** automatically.
- **Totals** panel shows the job-wide totals.
- **Save** adds it to **History** (saved in your browser).
- **Export CSV** downloads a spreadsheet of the estimate.
- **Print** makes a clean print/PDF.

### AI Assist (optional)
1. Open **AI Assist** tab.
2. Describe the job (plain English): trees, counts, access limits, equipment, hauling, etc.
3. Click **AI Suggest**.  
   - The assistant reads your **Rate Cards** and returns a set of sections with crew sizes/hours/equipment/materials.
   - Review and tweak as needed.

If you don’t want to use a key in the browser:
- Create a tiny proxy (e.g., Cloudflare Worker) that forwards requests to OpenAI.  
- In `index.html`, change the fetch URL to your proxy and remove the `Authorization` header here.

## Add New Service Types / Pricing
- Go to **Rate Cards**.
- Click **Add Service Type**.
- Edit the row (name, rates, default margin and equipment/day).
- These updates affect the **Service type** dropdowns and calculations immediately.

## Data Model (for nerds)
- `rateCards`: `[ { serviceType, nonSkRate, skRate, equipDayRate, defaultMargin }, ... ]`
- `estimate.items` each has:
  ```
  {
    serviceType, serviceGoal,
    nonSkCount, skCount, laborHours, crewChecks,
    equipType, equipDays, equipRate,
    materials, permits, travel, other,
    margin // optional override, else global or rate-card default
  }
  ```

Everything is stored in `localStorage`:
- `estimator_ratecards`, `estimator_history`, `estimator_active`, plus `apiKey`, `modelName`.

## License
MIT — do whatever you want, just don’t hold me liable.
