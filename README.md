# Microsoft Dynamics 365 Finance and Operations: Invoice Import Form Prototype

A clickable prototype of the vendor invoice import form in Microsoft Dynamics 365 Finance and Operations (D365 F&O). It copies the screens accounts payable clerks use to code incoming supplier invoices, so the full coding flow can be walked through without a live D365 F&O environment.

**Live:** https://himalayajhala.github.io/d365-fo-invoice-prototype/

The whole application is one static HTML file. There's no build step, no backend and no external dependency. Fonts, icons, invoice images and PDFs are all embedded.

## What it covers

- Home dashboard, navigation pane and module flyout
- Import form list with header and line grids, plus an invoice viewer
- Invoice page with header tabs, lines, Dimensions, Sales tax and Approvers
- Take, Edit, Save, Post, Delete and record navigation
- Ledger account segment lookup: MainAccount first, then BusinessArea, Department, Device, ICPartner, Site, RegNr, Stelnummer and Vognkort once a main account is set
- Editable default financial dimensions once an invoice is taken
- Import from file for multi-line invoices
- Pre-accounting, validation, simulated voucher and sales tax details
- Draggable splitters between the header, lines and Dimensions panes, and between the form and the invoice viewer
- Posting checks: every line needs a valid main account and an amount, and the lines must add up to the net amount

## Running it locally

Open `index.html` in a current version of Chrome, Edge, Safari or Firefox.

If your browser restricts local files, serve the folder instead:

```
python3 -m http.server 8000
```

Then go to http://localhost:8000.

## Resetting the demo

Triple-click **Finance and Operations** in the top bar. Every invoice goes back to its imported state, anything posted is unposted, all coding is cleared and you land on the home dashboard.

Double-clicking the **Prototype** badge does the same thing after asking for confirmation.

Progress is kept in the browser's local storage, so reloading the page doesn't lose your work until you reset.

## Test invoices

| Invoice | Lines | Coding rule |
|---|---|---|
| 1913203768 | 1 | RegNr from the invoice |
| 6000616019 | 1 | RegNr and Stelnummer from the additional information block |
| 0812046 | 20 | All lines above 0, created with Import from file |
| 5529121075 | 67 | All lines above 0, order reference in Transaction text, department FRH |
| 20961 | 21 | All lines above 0, vehicle number in Vognkort, department FRH |

## Walkthrough: invoice 1913203768

1. Open the navigation pane, go to Modules and open **Import form All** under Invoices > Import forms.
2. Select invoice 1913203768, then click **Edit** and **Take**.
3. On the Dimensions tab, open **Ledger account** and enter main account `4420`. The remaining segments appear and ICPartner fills in as `Non ICP`.
4. In the same lookup, click **RegNr** and enter `EL39730`. Leave Department empty, then press Esc to close the lookup.
5. Check that the ledger account reads `4420----Non ICP--EL39730`.
6. Click **Save**, then **Post**. The invoice leaves the import form and goes to the first approver.

## Walkthrough: invoice 6000616019

1. Open invoice 6000616019, then click **Edit** and **Take**.
2. Run **Manage > Pre-accounting** to set main account `4410`.
3. Open **Ledger account** and enter RegNr `EN41481` and Stelnummer `WVWZZZE13TP024212`, then press Esc.
4. Check that the ledger account reads `4410----Non ICP--EN41481-WVWZZZE13TP024212`.
5. Click **Save**, then **Post**.

## Known limitations

- Main accounts and departments are placeholders until the real account mapping is confirmed.
- The UI is in English.
- Import from file creates lines with amounts only. Order references and vehicle numbers are entered per line.
- Nothing is sent anywhere. The prototype isn't connected to any D365 F&O environment.

## Project layout

```
index.html    the application
README.md     this file
render.yaml   Render static site definition
.nojekyll     tells GitHub Pages to serve files as they are
```

## Deployment

The site is deployed in two places, both from the root of the `main` branch:

- **GitHub Pages**, configured in the repository settings.
- **Render**, as a static site defined in `render.yaml`. To recreate it, choose New > Blueprint in Render and point it at this repository.

A push to `main` updates both, usually within a minute or two.
