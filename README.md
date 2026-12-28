# Budget builder

A single page budgeting tool that runs entirely in the browser. There is no server, no build step and no account.

## What it does

- Reads bank statements as CSV or OFX files and sorts the transactions into categories
- Builds a suggested monthly budget from your average income and spending
- Lets you build a personal budget, a business budget or a zero base budget from editable lines
- Shows amounts per month or per year
- Tracks a zero buy challenge
- Saves budgets in the browser and exports them to Excel

## Files

- `index.html`: the whole app, including the styles and the script
- `netlify.toml`: tells Netlify to serve this folder and adds basic security headers
- `.gitignore`: files that Git should skip

## Run it on your computer

Open `index.html` in a browser. To serve it from a local address, run `npx serve .` in this folder.

## Put it on GitHub

1. Create an empty repository on github.com. Do not add a README or licence there.
2. In a terminal inside this folder, run these commands. Replace `YOUR-USERNAME` with your GitHub username.

```
git init -b main
git add .
git commit -m "Budget builder first version"
git remote add origin https://github.com/YOUR-USERNAME/budget-builder.git
git push -u origin main
```

## Deploy on Netlify

Option A: from GitHub. Every push then updates the live site.

1. In Netlify, choose to add a new site by importing an existing project.
2. Connect GitHub and pick the repository.
3. Leave the build command empty. The publish directory is `.` and `netlify.toml` already sets it.
4. Deploy.

Option B: drag and drop. Drop this folder onto the Netlify deploy page at app.netlify.com/drop.

Netlify may rename its menu items over time. If a step looks different, follow the current guide at docs.netlify.com.

## How data is handled

- Statements are read in the browser and are not sent anywhere.
- Saved budgets are kept in the browser storage of the device in use. They do not sync between devices. Clearing browser data removes them.
- The Excel file is created in the browser and downloaded.
- The page loads two outside resources: the SheetJS library (version 0.18.5) from cdnjs.cloudflare.com and the Nunito and Caveat fonts from Google Fonts. If the library fails to load, the Excel export buttons stay hidden. The fonts fall back to the standard font.

## Known limits

- The statement reader was checked only with sample CSV and OFX files written for testing. It has not been tried on real bank files. Layouts differ between banks, so send a sample header row if a file fails.
- Categories come from keyword matching, so some will need correcting.
- A partial first or last month lowers the monthly averages.
- Saved budgets and the zero buy log live in one browser on one device.
