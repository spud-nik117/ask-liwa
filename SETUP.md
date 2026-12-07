# Ask Liwa · Linking the directory to the website

About 20 minutes. You need the Google Sheet with your directory, a Google account, and the `ask-liwa` GitHub repo.

```
Website (index.html) → Apps Script backend → reads the "Directory" tab
                                           → asks the AI (optional)
                                           → logs to "Questions" and "Clicks" tabs
```

## Step 1: Prepare the sheet

1. Import `data/ask-liwa-directory.csv` into your Google Sheet (**File → Import → Upload**, untick *Convert text to numbers, dates and formulas*).
2. Rename that tab to exactly **Directory** (right-click the tab → Rename).
3. Keep the first row as the column names. Don't rename the columns; the backend reads them by name.

## Step 2: Add the backend

1. In the same sheet: **Extensions → Apps Script**.
2. Delete the sample code, paste everything from `backend/Code.gs`, click **Save**.
3. In the function menu, choose **setup** → **Run**. Approve the permissions (*Advanced → Go to project*).
4. Your sheet now has **Questions** and **Clicks** tabs.
5. Optional test: choose **testQuestion** → **Run**, then open **Execution log**. You should see an answer with business IDs.

## Step 3: Add the AI key (recommended)

Without a key, Ask Liwa still works using keyword search of your directory. With a key, it understands normal questions in Arabic and English.

1. Go to **aistudio.google.com**, sign in, and click **Get API key → Create API key**. Check the current pricing and free-tier limits there.
2. In Apps Script: **Project Settings (gear) → Script properties → Add**:

| Property | Value |
| --- | --- |
| `GEMINI_API_KEY` | your key |
| `GEMINI_MODEL` | a current model name shown in AI Studio, e.g. `gemini-2.5-flash` |
| `MAX_AI_CALLS_PER_DAY` | `500` (a safety limit; after this it switches to keyword search) |

⚠️ **Never paste the key into Code.gs, index.html or GitHub.** Your repo is public.

## Step 4: Deploy

1. **Deploy → New deployment → Select type: Web app.**
2. Execute as: **Me**. Who has access: **Anyone**.
3. Click **Deploy**, and copy the **Web app URL** (ends in `/exec`).
4. Check it works: open the URL in your browser. You should see `{"ok":true,"service":"Ask Liwa API"}`.

When you change Code.gs later: **Deploy → Manage deployments → Edit (pencil) → Version: New version → Deploy.** The URL stays the same.

## Step 5: Connect the website

1. Open `index.html` and find this line near the bottom:
   ```js
   const API_URL = "";
   ```
2. Paste your URL between the quotes:
   ```js
   const API_URL = "https://script.google.com/macros/s/XXXXX/exec";
   ```
3. Commit to GitHub. With GitHub Pages turned on (**Settings → Pages → main → / (root)**), the live site updates in a minute.
4. The badge on the chat changes from **Demo** to **Live**.

## Step 6: Test it

1. Ask "Where can I stay in Liwa?" → it should suggest your hotels.
2. Ask something you don't list, e.g. "camel milk ice cream" → it should say it has no listing.
3. Tap a Call or Directions button.
4. Check the sheet: **Questions** has both questions (one with `answered = FALSE`), and **Clicks** has your tap.

## Updating the directory

Just edit the **Directory** tab. Changes apply to the next question instantly, with no redeploy needed.

- Add a business: new row with a unique `id` (e.g. R07).
- Hide a business: set `listing_status` to `retired`.
- Mark it confirmed: set `verified` to `yes` and fill in `last_verified`.

## Where your proof comes from

| Tab | Shows |
| --- | --- |
| Questions | Every question, whether it was answered, and its category |
| Clicks | Every call, WhatsApp, directions and website tap, per business |
| `?action=board` on your URL | The top unanswered requests: your Opportunity Board data |

No personal data is collected: only the question text, time and taps.
