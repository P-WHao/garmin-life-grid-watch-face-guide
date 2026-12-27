# Life Grid guide

The settings guide for **Life Grid**, a Garmin watch face. It is one web page, hosted with GitHub Pages:

**https://p-whao.github.io/garmin-life-grid-watch-face-guide/**

It has a live date format tester, all the date and time codes, and help with free text, the second time zone, the outer ring, layout and colours.

The watch face itself is in a separate project: `garmin-life-grid-watch-face`.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole page: text, styles and the format tester |
| `images/` | Watch face picture, tab icon and link preview |
| `fonts/` | Heading font and its licence |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Change the page

1. Edit `index.html`.
2. Open it in a browser to check it. The headings may use a different font until the page is online.
3. Commit and push to GitHub. The live page updates after a minute or two.

When the watch face changes, update the page too:

| Change in the watch face | Update in `index.html` |
|---|---|
| Date codes (`source/DateCodes.mc`) | The code tables and `formatDate()` |
| Cities (`source/Zones.mc`) | The city list and the number of cities |
| Fields, colours or ring options | The matching section |

## Turn on GitHub Pages (once)

In the GitHub repository, open **Settings > Pages**. Under **Source** choose **Deploy from a branch**, then your main branch and **/ (root)**, and click **Save**. `index.html` must be at the top level of the repository.

## Licence and trademarks

The headings use the Saira font, under the [SIL Open Font License](fonts/OFL.txt). Keep that file with the font.

Life Grid is an independent watch face and is not made by or connected with Garmin.
