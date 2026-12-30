# finexforex.com

Website for Finex Forex Services Ltd.

- `index.html`: the whole site (one page).
- `rates.json`: today's rates shown on the rate board. Update this file to change the rates; the page reads it on every visit.
  Each currency has `buy` (what we pay the customer, CAD per 1 unit) and `sell` (what the customer pays). Use `null` to show "Call".
- `.nojekyll`: tells GitHub Pages to serve the files as they are.

The site contains no customer data.
