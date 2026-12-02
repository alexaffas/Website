# AFFIRE website, first round

Static site in one file: plain HTML, CSS and JS. No build step and nothing to install.
Built from the approved concept (version 82, Nov 25 2026).

**To open it:** download the zip first (a chat preview can't open a zip), then
double-click it. Inside is one folder, `affire-site`. Open `index.html` in it to
see the site in your browser.

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | The whole site. Every page lives in this one file. |
| `photos/` | Every photo, logo and drawing the site uses. |
| `favicon.png` | The browser tab icon (the AFFIRE flame). |
| `vercel.json` | Vercel settings: clean URLs. |
| `Photo-credits.md` | Where each photo came from and who took it. |

## Pages

Every page is inside `index.html`. The site switches pages with the part of the
address after `#`, so the menu, links and back button all work from one file.
There are 19 pages in all:

| Address | Page |
|---|---|
| `/` or `/#home` | Home (includes three featured closed deals and the client wall) |
| `/#services` | Services overview |
| `/#tenant-representation` | Tenant Representation |
| `/#landlord-representation` | Landlord Representation |
| `/#investment-sales` | Investment Sales |
| `/#leasing` | Leasing |
| `/#buy-sell` | Buy, Sell & Offload |
| `/#partner-network` | Partner Network |
| `/#listings` | All six current listings, with all nine closed deals below |
| `/#listings-closed` | Jumps straight to the closed deals |
| `/#listing-avion-square-industrial-chandler` | Avion Square |
| `/#listing-foothills-center-office-sublease-phoenix` | Foothills Center |
| `/#listing-lower-buckeye-road-land-buckeye` | Lower Buckeye Road land |
| `/#listing-alma-school-office-mesa` | Bldg 6, 1830 S Alma School |
| `/#listing-superstition-point-office-mesa` | Superstition Point |
| `/#listing-freestanding-office-medical-building-mesa` | Freestanding office / medical building |
| `/#property-types` | All eight property types (one section each: industrial, office, retail, flex, specialty, health care, land, multifamily) |
| `/#service-areas` | East Valley service areas, ten cities |
| `/#about` | About Alex |
| `/#contact` | Contact form |

The old `/#mesa-gilbert` link still works and opens Service Areas.

## Putting it on Vercel

1. Put everything in this folder at the root of the GitHub repo Vercel deploys from.
   Uploading the files on GitHub (Add file, Upload files) is enough.
2. In the Vercel project: Framework Preset **Other**, no build command, output
   directory left as the root.
3. Each save on GitHub publishes the site again on its own.

To preview it on your computer, double-click `index.html`. Photos use relative
paths, so it works straight from the folder.

## How to add or change a listing

1. Open `index.html` on GitHub and press the pencil to edit.
2. Search for `const LISTINGS=[`. Each listing is one `{ ... }` block.
3. Copy a block, paste it below, and give it a new `slug` (lowercase words with
   dashes). The listing's address becomes `/#listing-<slug>`.
4. Fill in the details. Anything set to `null` shows "Call for details".
5. Put its photos in `photos/` and list the file names in its block.
   For a flyer, add a `flyers/` folder, put the PDF there and put its file name
   next to `flyer`.
6. To mark it sold or leased, change `status`. To take it down, delete the block.
7. Commit the change. Vercel publishes it.

Closed deals work the same way: search for `const DEALS=[`. Each deal is one
block with its photo, city, size, outcome and story. The three with `featured`
show on the home page.

## Before it goes live

- **Contact form:** it isn't connected to anything yet. For now, pressing Send
  opens the visitor's email app with a message to alex@affire.co filled in.
  Hook it up to a real form or to the CRM and swap out the `submit` handler at
  the bottom of the script (search for `mailto:`).
- **Waiting on Alex:** Avion Square's smallest suite (the site says 9,300 SF,
  his profile card says 9,905 SF) and Foothills Center's lot size.
- **Google Business listing:** still shows the old Gilbert address
  (890 W Elliot Rd #101). The site uses the Mesa office. Update the Google
  listing to match.
- **Page addresses for SEO:** the site uses `#` addresses. Google reads them,
  but separate paths (`/listings`, `/service-areas`) rank better. That's a
  later change if Alex wants it.

## Photos

Stock photos are licensed (Unsplash License or Pexels License) and none are
AI-made. Alex's own photos and logo came from Alex, and the client logos came
from each client's own website. The property type pictures are line drawings made for the site.
`Photo-credits.md` lists every photo and photographer.
